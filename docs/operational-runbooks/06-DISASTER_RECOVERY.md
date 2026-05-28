# Disaster Recovery Runbook

**Document Version:** 1.0  
**Last Updated:** 2026-05-28  
**Maintained By:** Operations & Platform Teams  
**Review Cycle:** Quarterly  
**Last Tested:** [To be updated after first DR test]

## 1. Purpose

Define disaster recovery procedures to restore SRSCM to operational state after major component failures, data loss, or infrastructure disasters. Ensures business continuity with defined Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO).

## 2. Recovery Objectives

| Scenario | RTO | RPO | Priority |
|----------|-----|-----|----------|
| Single service failure | 5 min | Real-time | Critical |
| Database corruption | 30 min | < 1 hour | Critical |
| Complete data center loss | 4 hours | < 1 hour | High |
| Security incident (compromised keys) | 2 hours | < 15 min | Critical |
| Partial data loss | 1 hour | < 1 hour | Medium |

## 3. Backup Infrastructure

### 3.1 Backup Strategy (3-2-1 Rule)

**Current backup configuration:**

- **3 copies:** Production + 2 backup copies
- **2 media types:** PostgreSQL backups + filesystem backups
- **1 offsite:** S3 in us-west-2 region

**Daily backup schedule:**

```
00:00 UTC - Full database backup (pg_dump)
06:00 UTC - Incremental database backup (WAL archiving)
12:00 UTC - Full filesystem backup (config, logs)
18:00 UTC - Incremental filesystem backup
→ All copies replicated to S3 within 1 hour
```

### 3.2 Backup Locations

| Type | Location | Retention | Frequency | Retention |
|------|----------|-----------|-----------|-----------|
| Database Full | `/backups/srscm-db/` | 7 full + 30 incremental | Daily | 30 days |
| Database Incremental | PostgreSQL WAL archive | Continuous | Per transaction | 30 days |
| Configuration | `/backups/srscm-config/` | Full | Daily | 1 year |
| Filesystem | `/backups/srscm-fs/` | Full | Daily | 7 days |
| S3 Archive | `s3://srscm-backups/` | All copies | Hourly sync | 1 year |

### 3.3 Backup Verification

**Automated daily verification:**

```bash
# Daily integrity check (01:00 UTC)
/scripts/verify-backups.sh

# What it checks:
# - Each backup file is readable (gunzip -t)
# - Backup metadata valid (header check)
# - Backups synced to S3 successfully
# - At least one backup < 24 hours old

# Alert if: Any backup fails verification
```

---

## 4. Service-Level Disaster Recovery

### 4.1 API Service Failure

**Symptoms:**
- API returns 503 errors
- Health check failing
- Dashboards unable to load

**Recovery (RTO: 5 minutes):**

```bash
# 1. Identify failure
docker ps | grep srscm-api
# If not running, container crashed

# 2. Check logs for error
docker logs --tail 100 srscm-api | grep -i error | head -20

# 3. Attempt restart
docker-compose restart srscm-api
sleep 10

# 4. Verify recovery
curl -f http://localhost:8080/health || echo "FAILED"

# 5. If restart fails, full redeploy
docker-compose down
docker pull srscm:latest
docker-compose up -d srscm-api

# 6. Verify services running
docker ps | grep srscm
```

**If API won't start after 10 minutes:**
- Escalate to platform team: Slack @platform-on-call
- Switch to read-only mode if database is ok
- Rollback to previous version

### 4.2 SAP Connector Failure

**Symptoms:**
- No new events from SAP
- Dashboard shows "SAP Connection: OFFLINE"
- Alerts not generating

**Recovery (RTO: 10 minutes):**

```bash
# 1. Verify SAP is accessible
ping sap-prod-01.internal

# 2. Check connector logs
docker logs --tail 50 srscm-sap-connector | grep -i error

# 3. Verify credentials still valid
docker exec srscm-vault cat /secrets/sap-creds.json

# 4. Restart connector
docker restart srscm-sap-connector

# 5. Monitor reconnection (30 seconds)
sleep 30
docker logs srscm-sap-connector | grep "Connected\|Connection"

# 6. Verify event flow resumed
curl http://localhost:9090/metrics | grep sap_events_received
```

**If connector still disconnected:**
- Check SAP RFC availability with SAP team
- Verify firewall rules for SAP host
- Consider failover to standby SAP connector (if configured)

### 4.3 Database Failure

**Symptoms:**
- API logs show "could not connect to database"
- Queries timeout
- Data not persisting

**Recovery (RTO: 30 minutes):**

```bash
# 1. Check database container status
docker ps | grep srscm-db

# 2. If not running, restart
docker-compose up -d srscm-db
sleep 60  # Wait for startup

# 3. Verify database is responsive
docker exec srscm-db pg_isready
# Output should be: "accepting connections"

# 4. Check for data corruption
docker exec srscm-db psql -c "
  SELECT datname, pg_database_size(datname) 
  FROM pg_database 
  WHERE datname = 'srscm';"

# 5. If database corrupted, restore from backup
# (See section 4.4 below)

# 6. Restart dependent services
docker-compose restart srscm-api
docker-compose restart srscm-alerts

# 7. Verify alert processing resumed
curl http://localhost:9090/metrics | grep alert_processing_lag
```

---

## 5. Full Database Restoration

### 5.1 Point-in-Time Recovery (PITR)

**Use when:** Database is corrupted or data deleted accidentally

**RTO: 1 hour | RPO: < 15 minutes (with WAL archiving)**

**Procedure:**

```bash
# 1. Stop all services that access database
docker-compose stop srscm-api srscm-alerts

# 2. Identify target recovery time
# Find backup closest to incident
ls -lh /backups/srscm-db/*.sql | tail -10
# Example: /backups/srscm-db/srscm-2026-05-28-02-00.sql

# 3. Stop database
docker-compose stop srscm-db

# 4. Backup current (corrupted) data for investigation
docker exec srscm-db tar czf /backups/corrupted-$(date +%s).tar.gz /var/lib/postgresql/
docker cp srscm-db:/backups/corrupted-*.tar.gz /backups/

# 5. Clear database directory (dangerous step)
docker exec srscm-db rm -rf /var/lib/postgresql/data/*

# 6. Restart database (will reinitialize)
docker-compose start srscm-db
sleep 30

# 7. Restore from backup
docker exec srscm-db psql -U srscm -d postgres < /backups/srscm-db/srscm-2026-05-28-02-00.sql

# 8. Verify restoration
docker exec srscm-db psql -c "SELECT COUNT(*) FROM alerts LIMIT 1;"

# 9. Restart services
docker-compose up -d

# 10. Verify alert processing
sleep 30
curl http://localhost:9090/metrics | grep alert_processing_lag
```

**Verify data integrity after restoration:**
```bash
# Check for missing recent data
docker exec srscm-db psql -c "
  SELECT MAX(created_at) as latest_alert 
  FROM alerts;"

# Should be close to the backup timestamp
```

### 5.2 Last Known Good Backup Recovery

**Use when:** Specific backup known to be good

```bash
# 1. List available backups
ls -lh /backups/srscm-db/ | head -20

# 2. Choose backup (usually most recent)
BACKUP_FILE="/backups/srscm-db/srscm-2026-05-27-02-00.sql"

# 3. Ensure database is stopped
docker-compose stop srscm-db

# 4. Restore
docker-compose start srscm-db
sleep 30
docker exec srscm-db psql srscm < $BACKUP_FILE

# 5. Full verification
docker exec srscm-db psql -c "SELECT version();"
docker exec srscm-db psql -c "SELECT COUNT(*) FROM pg_tables WHERE schemaname = 'public';"
```

---

## 6. Complete Infrastructure Failure

### 6.1 Full Data Center Loss Scenario

**Situation:** Entire SRSCM infrastructure destroyed/unavailable

**RTO: 4 hours | RPO: < 1 hour**

**Prerequisites:**
- Latest backup available in S3 (offsite)
- Secondary infrastructure available (or fresh VM/container ready)
- DNS configured for failover

**Procedure:**

```bash
# PHASE 1: Provision new infrastructure (1 hour)
# =============================================

# 1. Provision new VM/container host
# Using IaC (Terraform/CloudFormation)
terraform apply -var="env=disaster-recovery" -var="backup_date=2026-05-28"

# Wait for VM to be ready: [Manual step - 30 minutes]

# 2. SSH to new host
ssh ops@new-srscm-host

# 3. Install Docker and dependencies
apt-get update
apt-get install -y docker.io docker-compose git

# 4. Clone SRSCM repo
git clone https://github.com/bossturteam/srscm.git
cd srscm

# PHASE 2: Restore data from S3 (1 hour)
# ======================================

# 5. Download latest backup from S3
mkdir -p /backups
aws s3 cp s3://srscm-backups/srscm-db/srscm-LATEST.sql.gz /backups/
gunzip /backups/srscm-LATEST.sql.gz

# 6. Download latest config
aws s3 cp s3://srscm-backups/srscm-config/config-LATEST.tar.gz /backups/
cd /
tar xzf /backups/config-LATEST.tar.gz

# 7. Download secrets (CRITICAL - follow security procedure)
# Only authorized ops can retrieve from secret manager
# aws secretsmanager get-secret-value --secret-id srscm-prod-secrets \
#   | jq -r '.SecretString' > /root/.secrets.env
# chmod 600 /root/.secrets.env

# PHASE 3: Start services (30 minutes)
# ===================================

# 8. Start database
docker-compose up -d srscm-db
sleep 60  # Wait for startup

# 9. Restore database from backup
docker exec srscm-db psql -U srscm -d postgres < /backups/srscm-LATEST.sql

# 10. Verify database
docker exec srscm-db psql -c "SELECT COUNT(*) FROM alerts LIMIT 1;"

# 11. Start all services
docker-compose up -d

# 12. Verify all services
docker ps | wc -l  # Should be >= 5 services
docker-compose ps

# PHASE 4: Verify functionality (30 minutes)
# ==========================================

# 13. Health check
curl http://localhost:8080/health

# 14. Verify data
curl http://localhost:8080/api/alerts?limit=1

# 15. Check SAP connection
docker logs srscm-sap-connector | grep "Connected"

# 16. Verify SIEM integration
curl http://localhost:9090/metrics | grep siem_events_sent

# PHASE 5: DNS cutover (5 minutes)
# ==============================

# 17. Update DNS to point to new infrastructure
# (Typically performed by infrastructure/network team)
# Set DNS A record for srscm.internal → new-ip-address

# 18. Verify DNS resolution
nslookup srscm.internal
# Should resolve to new IP

# PHASE 6: Post-recovery validation (30 minutes)
# ============================================

# 19. Run end-to-end test
# - Generate test alert in SAP
# - Verify appears in SRSCM dashboard
# - Verify appears in Splunk within 30 seconds

# 20. Notify stakeholders
# Post to #srscm-critical: "Disaster recovery complete. System operational."

# 21. Document recovery metrics
# Time to restore: X minutes
# Data loss window: X minutes
# Business impact: X minutes of downtime
```

### 6.2 Partial Infrastructure Failure

**Scenario:** Some components available, others failed

**Example: Database OK, API crashed**

```bash
# 1. Identify what's working
docker ps
docker logs --since 10m $(docker ps -a -q) | grep -i error

# 2. Restore only failed components
docker-compose up -d srscm-api

# 3. If partial recovery not possible, proceed with full recovery above
```

---

## 7. Security Incident Response (Compromised Credentials)

### 7.1 Potential SAP Credentials Compromise

**Symptoms:**
- Unauthorized SAP RFC calls detected
- Security team alerts of credential exposure
- Suspicious activity in SAP audit logs

**Recovery (RTO: 2 hours):**

```bash
# IMMEDIATE (0-15 minutes)
# =========================

# 1. Isolate SAP connector
# Prevent further damage
docker stop srscm-sap-connector

# 2. Rotate SAP credentials in SAP system
# (Request SAP team to reset RFC user password)

# 3. Revoke compromised API tokens
docker exec srscm-vault python revoke-all-api-tokens.py

# WITHIN 1 HOUR
# =============

# 4. Update stored credentials
docker exec srscm-vault python manage.py \
  update-secret \
  --secret sap-creds \
  --value-from /tmp/new-sap-creds.json

# 5. Audit recent SAP API calls
# Check if unauthorized commands executed
docker exec srscm-db psql -c "
  SELECT * FROM sap_api_calls 
  WHERE created_at > NOW() - INTERVAL '24 hours'
  ORDER BY created_at DESC LIMIT 20;"

# 6. Restart connector with new credentials
docker-compose up -d srscm-sap-connector

# WITHIN 2 HOURS
# ==============

# 7. Run forensic audit
# Document what was accessed/modified
# Engage security team for investigation

# 8. Restore any modified data
# If SAP data was corrupted, restore from backups
# See section 5 (Database Restoration)

# 9. Update monitoring
# Add alerts for unauthorized API usage patterns
```

### 7.2 API Key / Token Compromise

**Recovery (RTO: 30 minutes):**

```bash
# 1. Immediately revoke compromised token
docker exec srscm-vault python revoke-token.py --token $COMPROMISED_TOKEN

# 2. Audit token usage in logs
docker logs srscm-api | grep $COMPROMISED_TOKEN

# 3. Check for unauthorized API calls
curl "http://localhost:8080/api/audit?token=$COMPROMISED_TOKEN&limit=1000"

# 4. Revert any unauthorized changes
# Restore alerts/config if modified

# 5. Issue new API tokens to affected users
# Send revoke notice + new tokens to users

# 6. Implement additional monitoring
# Alert on token usage patterns
```

---

## 8. Backup Testing & Validation

### 8.1 Monthly DR Test (1st Wednesday)

**Procedure:**

```bash
# 1. Notify stakeholders (24 hours advance notice)
slack-send "DR Test scheduled Wed 09:00 UTC. Expected 1 hour."

# 2. Take production backup snapshot
docker exec srscm-db pg_dump srscm > /tmp/test-backup.sql

# 3. Provision test infrastructure (separate from production)
terraform apply -var="env=dr-test"

# 4. Restore to test infrastructure
docker cp /tmp/test-backup.sql test-srscm:/tmp/
docker exec -i test-srscm-db psql srscm < /tmp/test-backup.sql

# 5. Verify test infrastructure
curl http://test-srscm.internal/health

# 6. Run test suite
pytest tests/integration/ -v --env test

# 7. Document results
# - Recovery time achieved: X minutes
# - Data integrity verified: Y/N
# - Issues discovered: [List]

# 8. Cleanup test infrastructure
terraform destroy -var="env=dr-test"
```

### 8.2 Quarterly Full Failover Test

**Procedure:** Same as Monthly test but with greater scope

```bash
# 1. Notify ALL stakeholders 1 week in advance
# 2. Schedule 2-hour window
# 3. Follow full disaster recovery procedure (section 6.1)
# 4. Perform complete end-to-end validation
# 5. Document lessons learned
# 6. Update runbook with findings
```

---

## 9. Communication Plan

### 9.1 During Disaster/Recovery

**Immediately (Within 5 minutes):**
```
To: #srscm-critical
Subject: INCIDENT - SRSCM Service Disruption

Incident: [Brief description]
Severity: [CRITICAL/HIGH/MEDIUM]
Status: INVESTIGATING
ETA to resolution: [Estimated time]

Actions being taken:
- [Action 1]
- [Action 2]
```

**Updates (Every 15 minutes):**
```
Status update: [What we've learned/done]
Current ETA: [Updated time]
Next update: In 15 minutes at HH:MM UTC
```

**Resolution:**
```
INCIDENT RESOLVED

Root cause: [Summary]
Impact: [What was affected, how long]
Actions taken: [Steps to recover]
Follow-up: [RCA/improvement ticket created]
```

### 9.2 Post-Incident (Within 24 hours)

1. Create RCA ticket: "Incident: [Date] - [Issue]"
2. Schedule RCA meeting (within 48 hours)
3. Post findings to #srscm-critical
4. Update runbook based on lessons learned

---

## 10. Contact Information

**On-call escalation chain:**

1. Platform Lead: [Slack @platform-on-call]
2. CTO: [Slack @cto]
3. DBA on-call: [Pagerduty alert]
4. SAP Team: [Slack @sap-team or phone]

**Emergency contacts:**
```
Infrastructure Emergency: +1-555-INFRA-911
SAP System Admin: +1-555-SAP-ADMIN
Network/Security: [Contact method]
```

---

## 11. Disaster Recovery Checklist

**Before phase 5 hypercare (by 2026-05-31):**

- [ ] All backups tested and verified
- [ ] DR test completed and documented
- [ ] Team trained on disaster recovery procedures
- [ ] RTO/RPO validated for each scenario
- [ ] Secondary infrastructure configured
- [ ] DNS failover tested
- [ ] Communication plan documented
- [ ] Runbook reviewed by ops lead + platform lead
- [ ] Incident commander designated
- [ ] Escalation procedures communicated to team

---

## 12. Change History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-05-28 | Initial runbook | Operations |
