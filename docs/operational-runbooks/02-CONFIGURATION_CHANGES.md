# Configuration Changes Runbook

**Document Version:** 1.0  
**Last Updated:** 2026-05-28  
**Maintained By:** Operations & Platform Teams  
**Review Cycle:** Quarterly or after changes

## 1. Purpose

This runbook standardizes procedures for making configuration changes to SRSCM systems, ensuring safe rollback paths, testing protocols, and minimal risk of service disruption.

## 2. Change Request & Approval Process

### 2.1 Pre-Change Requirements

Before ANY configuration change:

1. **Create a change ticket in Jira:**
   - Project: SRSCM-OPS
   - Title: Describe change clearly (e.g., "Update alert threshold for SoD violations")
   - Description: Include justification, affected components, and rollback plan
   - Assign to: Platform lead for approval

2. **Complete Change Impact Assessment:**
   - Will this affect live alert processing? (Yes/No)
   - Expected downtime: ___ seconds
   - Estimated recovery time (RTO): ___ minutes
   - Rollback complexity: (Simple / Moderate / Complex)

3. **Get approvals:**
   - Platform lead sign-off
   - If SAP-related: SAP architect sign-off
   - If security-related: Security lead sign-off

### 2.2 Approved Change Window

- **Preferred window:** Tuesday-Thursday, 09:00-11:00 UTC
- **Blackout dates:** None during Phase 5 Hypercare (Week 11-12)
- **Emergency changes:** Only with SecOps lead approval, any time

## 3. Configuration Change Categories

### 3.1 Low-Risk Changes (No downtime required)

**Examples:** Alert threshold adjustment, log retention period, notification email list

**Procedure:**
1. Edit configuration file in Git repo: `config/production.yaml`
2. Run syntax validation: `python scripts/validate-config.py config/production.yaml`
3. Create PR with change ticket link in description
4. Require 1 approval, merge to main
5. Deploy: `docker pull srscm:latest && docker-compose up -d`
6. Verify: Run health check (see Daily Operations section 2.1)
7. No rollback needed if validation passed

### 3.2 Medium-Risk Changes (Brief downtime, < 5 minutes)

**Examples:** SAP connector settings, SIEM connection parameters, database retention policies

**Procedure:**

1. **Pre-change backups:**
   ```bash
   docker exec srscm-db pg_dump srscm > /backups/srscm-$(date +%Y%m%d-%H%M%S).sql
   docker exec srscm-api tar czf /backups/srscm-config-$(date +%Y%m%d-%H%M%S).tar.gz /app/config/
   ```

2. **Notify stakeholders:**
   - Post to #srscm-maintenance: "Configuration change starting at HH:MM UTC. Expected downtime: X minutes."
   - Post message 5 minutes before start time

3. **Stop non-critical services:**
   ```bash
   docker-compose stop srscm-web-ui
   docker-compose stop srscm-analytics
   ```

4. **Make configuration change:**
   ```bash
   # Edit the configuration file
   nano config/production.yaml
   # Restart services
   docker-compose restart srscm-api srscm-sap-connector
   ```

5. **Verify services:**
   - Wait 30 seconds for services to stabilize
   - Run: `docker ps` (check no restarts)
   - Check logs: `tail -50f /var/log/srscm/api.log`
   - Verify SAP connection: `tail -20f /var/log/srscm/sap-connector.log`

6. **Restart stopped services:**
   ```bash
   docker-compose start srscm-web-ui
   docker-compose start srscm-analytics
   ```

7. **Post-change verification (wait 5 minutes):**
   - Alert metrics normal? `curl http://localhost:9090/metrics | grep srscm_alerts_total`
   - No error spikes in logs? `grep ERROR /var/log/srscm/*.log | tail -5`

8. **Post success update:**
   - Slack: "Configuration change complete, all systems nominal."

### 3.3 High-Risk Changes (Potential extended downtime)

**Examples:** Database schema migration, SAP RFC connection changes, SIEM stream restructure

**Procedure:**

1. **Schedule maintenance window:**
   - Notify all stakeholders 48 hours in advance
   - Slack message to: #srscm-critical, #ops-all, #management
   - Update status page: https://status.srscm.internal

2. **Pre-change checklist:**
   - [ ] Full database backup completed
   - [ ] Configuration backup completed
   - [ ] Rollback procedure tested on staging
   - [ ] Approval from 2+ technical leads
   - [ ] On-call engineer present during change
   - [ ] Incident commander assigned

3. **Execute change on staging first:**
   - Deploy to `srscm-staging` environment
   - Run 30-minute smoke tests
   - If issues: Fix, test again, get additional approval before prod

4. **Execute change on production:**
   - Post to #srscm-critical: "High-risk change starting now"
   - Change leader takes control of communication
   - Execute change steps from approval ticket
   - Monitor metrics continuously (don't leave console)
   - Every 30 seconds: Post status in #srscm-critical channel

5. **Rollback criteria (execute immediately if ANY met):**
   - Alert processing stops for > 2 minutes
   - Error rate > 1% for > 2 minutes
   - SAP connector fails to reconnect for > 5 minutes
   - Database becomes unresponsive
   - Splunk stream stops for > 1 minute

6. **Execute rollback:**
   ```bash
   # Stop current version
   docker-compose stop
   # Restore from backup
   docker exec srscm-db psql srscm < /backups/srscm-ROLLBACK.sql
   # Restore configuration
   tar xzf /backups/srscm-config-ROLLBACK.tar.gz -C /
   # Start services
   docker-compose up -d
   # Verify restoration
   curl http://localhost:9090/metrics
   ```

## 4. Database Configuration Changes

### 4.1 Adding New Monitoring Rules

1. In `config/sap-monitoring-rules.yaml`:
   ```yaml
   - rule_id: SOD_RULE_001
     description: "Detect user with both Vendor Create and Vendor Payment"
     tables: ["USR02", "USR03"]
     triggers:
       - role: "VENDOR_CREATE"
       - role: "VENDOR_PAY"
   ```

2. Validate syntax: `python scripts/validate-rules.py config/sap-monitoring-rules.yaml`

3. Load rules: `docker exec srscm-api python manage.py load-rules config/sap-monitoring-rules.yaml`

4. Verify in dashboard: https://grafana.internal/d/srscm-rules

### 4.2 Updating Alert Thresholds

1. Edit `config/alert-thresholds.yaml`
2. Threshold precedence: Production > Staging > Development
3. Restart alert processor: `docker-compose restart srscm-alerts`
4. Monitor alert volume for 1 hour (should stabilize within 5 minutes)

## 5. Rollback Procedures

### 5.1 Quick Rollback (Configuration only)

```bash
# Restore previous configuration
git checkout HEAD~1 config/production.yaml
# Deploy restored config
docker-compose up -d
# Verify
docker ps
tail -20f /var/log/srscm/api.log
```

Time: < 2 minutes

### 5.2 Database Rollback

```bash
# List available backups
ls -lh /backups/srscm-*.sql

# Restore from backup
docker exec srscm-db psql -U srscm -d srscm < /backups/srscm-TIMESTAMP.sql

# Verify data integrity
docker exec srscm-db psql -c "SELECT COUNT(*) FROM alerts WHERE created_date > NOW() - INTERVAL '1 hour';"

# Restart services
docker-compose restart srscm-api
```

Time: 5-15 minutes (depends on database size)

## 6. Testing Configuration Changes

### 6.1 Staging Environment Testing

```bash
# Deploy to staging
docker-compose -f docker-compose.staging.yml up -d

# Run regression tests
python scripts/test-suite.py --env staging --config config/production.yaml

# Monitor for 30 minutes
watch -n 5 'curl http://localhost:9090/metrics | grep -E "errors|latency"'

# If all tests pass, promote to production
```

### 6.2 Production Canary Deployment

For large configuration changes:
1. Deploy to 10% of traffic first
2. Monitor error rate for 5 minutes
3. If error rate < 0.1%, deploy to 50%
4. Monitor for 10 minutes
5. If still healthy, deploy to 100%

## 7. Post-Change Validation

After ANY configuration change:

1. **Immediate (0-5 minutes):**
   - Services healthy: `docker ps`
   - No crash loops: `docker logs --tail 50 srscm-api | grep -i error`
   - Basic connectivity: `curl http://localhost:8080/health`

2. **Short-term (5-30 minutes):**
   - Alert processing rate normal
   - No new error patterns in logs
   - Splunk ingestion rate unchanged

3. **Long-term (30 min - 4 hours):**
   - System performance within baseline
   - No anomalies in metrics
   - Stakeholder sign-off obtained

## 8. Documentation Requirements

For each configuration change, update:
1. **Ticket:** Document exact changes made
2. **Runbook:** If change affects procedures
3. **Comments:** Post summary in #ops-daily-standup

## 9. Change History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-05-28 | Initial runbook | Operations |
