# Troubleshooting Guide

**Document Version:** 1.0  
**Last Updated:** 2026-05-28  
**Maintained By:** Operations & Platform Teams  
**Review Cycle:** Monthly (add new issues as encountered)

## 1. Purpose

Quick reference for diagnosing and remediating common SRSCM issues.

## 2. Alert Processing Issues

### 2.1 Alerts Not Being Generated

**Symptoms:**
- Alert queue empty for > 10 minutes
- Dashboard shows "0 alerts in last hour"
- No activity in #srscm-critical channel

**Diagnosis Steps:**

1. **Check alert processor status:**
   ```bash
   docker ps | grep srscm-alerts
   # Should see: srscm-alerts-processor (running)
   ```

2. **Check for crash loops:**
   ```bash
   docker logs --tail 50 srscm-alerts | grep -i error
   ```

3. **Verify data ingestion:**
   ```bash
   curl http://localhost:9090/metrics | grep siem_events_received_total
   # Should show increasing count
   ```

4. **Check alert processing lag:**
   ```bash
   curl http://localhost:9090/metrics | grep alert_processing_lag_seconds
   # If > 300 seconds, check CPU/memory
   ```

**Remediation:**

| If | Then |
|----|------|
| Service is down | `docker-compose up -d srscm-alerts` |
| High lag with low CPU | Increase alert queue size in config |
| CPU 100% | Restart service: `docker restart srscm-alerts` |
| Persistent errors in logs | Check for connectivity to database (see section 4) |

**Prevention:**
- Monitor alert processor uptime on Grafana dashboard
- Alert threshold: processor lag > 60 seconds

---

### 2.2 Alert False Positive Rate Too High

**Symptoms:**
- Alert volume doubled without change in SAP activity
- Repeated alerts for same condition
- Ops team reports legitimate alerts being buried in noise

**Diagnosis:**

1. **Identify false positive pattern:**
   ```bash
   # Get recent alerts
   curl "http://localhost:8080/api/alerts?limit=100&sort=recent" > recent_alerts.json
   # Check for repeated values
   jq '.[] | .alert_type' recent_alerts.json | sort | uniq -c | sort -rn
   ```

2. **Check rule that's triggering:**
   - Locate rule in `config/sap-monitoring-rules.yaml`
   - Verify rule logic matches business requirement
   - Check if rule threshold is misconfigured

3. **Review recent SAP changes:**
   - Any new roles assigned to users?
   - Any system configuration changes in SAP?
   - Might be legitimate alerts, not false positives

**Remediation:**

1. **Temporary (increase threshold):**
   ```bash
   # Edit config/alert-thresholds.yaml
   # Increase suppression_window_minutes for problematic alert type
   # Restart: docker-compose restart srscm-alerts
   ```

2. **Permanent (fix the rule):**
   - Adjust rule logic in `config/sap-monitoring-rules.yaml`
   - Add exemption list if certain combinations are acceptable
   - Test on staging first (see Configuration Changes runbook section 6.1)
   - Deploy to production

**Prevention:**
- Track false positive rate metric: `srscm_false_positive_ratio`
- Alert if ratio > 0.05 (5%)
- Monthly review of top 10 alert types

---

### 2.3 Alert Delivery Latency Too High

**Symptoms:**
- Alerts arriving in Splunk/SIEM with > 5 second delay
- User reports: "I saw the issue before the alert came"
- Dashboard shows: alert_processing_latency_p95 > 5s

**Diagnosis:**

```bash
# 1. Check system resources
docker stats srscm-alerts --no-stream
# Look for high CPU (> 80%) or memory pressure

# 2. Check database connection pool
docker logs srscm-api | grep "connection pool" | tail -5

# 3. Check alert queue depth
curl http://localhost:9090/metrics | grep alert_queue_depth
# High depth = processing slower than events arriving

# 4. Check SIEM stream latency
curl http://localhost:9090/metrics | grep siem_stream_latency
# Separate from alert generation latency
```

**Remediation:**

| Issue | Solution | Downtime |
|-------|----------|----------|
| CPU > 90% | Increase container CPU limit (see config) | 1 min |
| Memory pressure | Increase heap size: `-Xmx2g` in docker-compose | 2 min |
| DB connection pool exhausted | Increase pool size in config: `db.pool_size: 50` | 2 min |
| Queue depth growing | Restart processor: `docker restart srscm-alerts` | < 30 sec |
| SIEM stream slow | Check network connectivity to Splunk | N/A |

**Prevention:**
- Set alert latency alert threshold: 5 seconds
- Capacity plan: 1 CPU per 1000 alerts/second

---

## 3. SAP Connector Issues

### 3.1 SAP Connection Lost

**Symptoms:**
- Connector logs show: "Connection lost to SAP system"
- No new events in data stream for > 5 minutes
- Grafana dashboard: "SAP connection status: DISCONNECTED"

**Diagnosis:**

```bash
# 1. Check connector status
docker logs srscm-sap-connector | tail -100 | grep -i "connection\|error\|failed"

# 2. Verify SAP system is accessible
ping sap-prod-01.internal
# If ping fails, network issue

# 3. Check SAP RFC configuration
docker exec srscm-sap-connector cat /app/config/sap-connection.yaml | head -20
# Verify: host, port, client, user are correct

# 4. Verify SAP credentials are valid
docker logs srscm-sap-connector | grep -i "authentication\|credential"
```

**Remediation:**

**Option 1: Restart connector (90% success rate)**
```bash
docker-compose restart srscm-sap-connector
# Wait 30 seconds for connection attempt
docker logs srscm-sap-connector | grep "Connected"
```

**Option 2: Verify SAP connectivity**
```bash
# If restart doesn't work, check if SAP is accessible
docker exec srscm-sap-connector python test-sap-connection.py
# If fails, escalate to SAP team
```

**Option 3: Check credentials (if auth failure)**
```bash
# Verify stored credentials are correct
docker exec srscm-vault cat /secrets/sap-creds.json | grep -v password
# If incorrect, update: docker exec srscm-vault update-secret sap-creds
```

**Escalation if unresolved after 5 minutes:**
- Post to #srscm-critical: "SAP connection down for X minutes"
- Ping SAP-team channel: "@sap-team SAP connectivity issue, please check system status"

**Prevention:**
- Monitor SAP connection uptime: `srscm_sap_connection_uptime_minutes`
- Alert if downtime > 30 seconds
- Monthly SAP connectivity test

---

### 3.2 SAP Events Not Flowing (Connection OK but no data)

**Symptoms:**
- SAP connector says "Connected"
- But event count flat for > 15 minutes
- No data in SIEM

**Diagnosis:**

```bash
# 1. Check if RFC is being called
docker logs srscm-sap-connector | grep -c "RFC call"
# Should see entries every few seconds

# 2. Check for extraction errors
docker logs srscm-sap-connector | grep "extraction error\|parse error" | head -10

# 3. Verify configured RFC functions exist in SAP
# Check /app/config/sap-rfc-functions.yaml
docker exec srscm-sap-connector cat /app/config/sap-rfc-functions.yaml

# 4. Check event queue depth
curl http://localhost:9090/metrics | grep sap_event_queue_depth
```

**Remediation:**

| Symptom | Action |
|---------|--------|
| RFC calls stopped | Check RFC function names match SAP system (may have changed) |
| Extraction errors | Review error logs, may indicate SAP schema change |
| Queue overflowing | Increase queue size in config, restart connector |
| No data from certain table | Verify user has table authorization in SAP |

**Escalation (if no flow for 30 minutes):**
- Engage SAP team to verify RFC functions are working
- Check if any SAP maintenance windows active

---

## 4. Database Issues

### 4.1 Database Connection Failures

**Symptoms:**
- API logs show: "could not connect to database"
- Alert processor stops
- Web UI shows error page

**Diagnosis:**

```bash
# 1. Check if database is running
docker ps | grep srscm-db

# 2. Check database connectivity
docker exec srscm-api psql -h srscm-db -U srscm -c "SELECT 1"
# If fails, connection issue

# 3. Check database logs
docker logs srscm-db | tail -50 | grep -i error

# 4. Check network connectivity
docker exec srscm-api ping srscm-db
```

**Remediation:**

```bash
# If container not running
docker-compose up -d srscm-db
sleep 10  # Wait for startup

# If connection timeout
# Check docker network: docker network ls | grep srscm

# If database crashed
docker exec srscm-db pg_ctl status
# If not running: docker restart srscm-db

# If disk full (common issue)
docker exec srscm-db df -h /var/lib/postgresql
# If > 95%, run data cleanup (see Data Retention & Cleanup runbook)
```

**Prevention:**
- Monitor database disk usage: alert if > 80%
- Set up automatic backups
- Regular VACUUM: `docker exec srscm-db vacuumdb srscm` (weekly)

---

### 4.2 Slow Queries / High Database Load

**Symptoms:**
- API response times slow (> 500ms)
- Database CPU at 80-100%
- Dashboard queries timeout

**Diagnosis:**

```bash
# 1. Identify slow queries
docker exec srscm-db psql -c "SELECT query, mean_exec_time FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;"

# 2. Check for table bloat
docker exec srscm-db psql -c "SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) FROM pg_tables WHERE schemaname='public' ORDER BY pg_total_relation_size DESC LIMIT 5;"

# 3. Check index effectiveness
docker exec srscm-db psql -c "SELECT schemaname, tablename, indexname FROM pg_indexes WHERE schemaname='public' LIMIT 20;"
```

**Remediation:**

| Issue | Solution | Impact |
|-------|----------|--------|
| Missing index on frequently queried column | Create index (runs in background) | None |
| Table bloat | Run VACUUM FULL (locks table, 10-30 min) | Brief locks |
| Too many connections | Increase connection pool size (needs restart) | 1 min |
| Unused indexes | Drop old indexes (safe if verified unused) | Minimal |

**Example: Add missing index**
```bash
docker exec srscm-db psql -c "CREATE INDEX CONCURRENTLY idx_alerts_created ON alerts(created_at);"
# CONCURRENTLY allows other queries to run
```

---

## 5. SIEM Integration Issues

### 5.1 Splunk Stream Lag

**Symptoms:**
- Events visible in SRSCM but not in Splunk for > 30 seconds
- Dashboard shows: "siem_stream_lag: 45 seconds"
- Business team reports missing events in incident response

**Diagnosis:**

```bash
# 1. Check stream processor status
docker logs srscm-siem-stream | tail -50

# 2. Verify Splunk endpoint reachable
curl -k https://splunk-prod.internal:8088/services/collector/ack \
  -H "Authorization: Splunk $(cat /secrets/splunk-token)"

# 3. Check queue depth
curl http://localhost:9090/metrics | grep siem_queue_depth

# 4. Check for Splunk token expiration
docker logs srscm-siem-stream | grep "401\|unauthorized"
```

**Remediation:**

| Symptom | Action |
|---------|--------|
| Service down | Restart: `docker restart srscm-siem-stream` |
| Network unreachable | Verify Splunk hostname/IP, check firewall rules |
| Authentication failed | Rotate Splunk token, update secret |
| Queue backing up | Increase retry logic, check Splunk ingestion rate |

---

### 5.2 Missing Events in Splunk

**Symptoms:**
- Alert was generated in SRSCM
- Not appearing in Splunk searches
- But other events are flowing normally

**Diagnosis:**

```bash
# 1. Verify event was sent
docker logs srscm-siem-stream | grep "<alert-id>"

# 2. Check if Splunk received it
# In Splunk UI: index=srscm alert_id=<alert-id>
# If 0 results, event wasn't received

# 3. Check event format
docker exec srscm-api python -c "
import json
alert = db.alerts.find_one({'_id': '<alert-id>'})
print(json.dumps(alert, indent=2))
"
```

**Prevention:**
- Test end-to-end flow weekly: generate test alert, verify in Splunk
- Set up Splunk alert: "No events from SRSCM in 60 minutes"

---

## 6. Common Issues Quick Reference

| Issue | First Check | Quick Fix | Escalation |
|-------|------------|----------|-----------|
| No alerts | Docker ps | docker-compose up -d | Platform team |
| SAP disconnected | Logs | docker restart connector | SAP team |
| Database error | Disk space | docker restart db | DBA |
| High latency | CPU/Memory | Restart service | Platform team |
| Missing events in SIEM | Splunk connectivity | Check network | Network team |

---

## 7. Health Check Script

Run this every shift to validate system health:

```bash
#!/bin/bash
# health-check.sh

echo "=== SRSCM Health Check ==="
echo "1. Services: $(docker ps | grep -c srscm)/5 running"
docker ps | grep srscm

echo ""
echo "2. SAP Connection: $(docker logs srscm-sap-connector | grep -c 'Connected')"

echo ""
echo "3. Alerts (last hour):"
curl -s http://localhost:9090/metrics | grep srscm_alerts_total

echo ""
echo "4. Processing Latency (p95):"
curl -s http://localhost:9090/metrics | grep alert_processing_latency_p95

echo ""
echo "5. Database Size:"
docker exec srscm-db du -sh /var/lib/postgresql/data/

echo ""
echo "6. Errors (last hour):"
docker logs --since 1h srscm-api | grep -i error | wc -l
```

---

## 8. Change History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-05-28 | Initial runbook | Operations |
