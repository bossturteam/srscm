# Daily Operations Runbook

**Document Version:** 1.0  
**Last Updated:** 2026-05-28  
**Maintained By:** Operations Team  
**Review Cycle:** Monthly

## 1. Purpose

This runbook defines daily operational tasks, monitoring procedures, and alerting workflows for the SAP Real-time Security Compliance Monitoring (SRSCM) system.

## 2. Daily Startup Checklist (08:00 UTC)

### 2.1 System Health Verification

1. **Check SRSCM Service Status**
   - SSH to production server: `ssh ops@srscm-prod-01`
   - Run health check: `docker ps | grep srscm`
   - Expected: All containers running (no restarts in last hour)
   - Action if unhealthy: See Troubleshooting Guide section 3.1

2. **Verify SAP Connection**
   - Check SAP connector logs: `tail -100f /var/log/srscm/sap-connector.log`
   - Look for connection errors or timeouts
   - Expected: "Connected to SAP system" message within last 5 minutes
   - Action if disconnected: Restart connector: `docker restart srscm-sap-connector`

3. **Check SIEM Stream**
   - Verify events flowing to Splunk: `curl -s http://localhost:9090/metrics | grep siem_events_sent`
   - Expected: Events sent in last 5 minutes (count > 0)
   - Action if stalled: Check network connectivity to Splunk: `ping splunk-prod.internal`

4. **Database Status**
   - Verify PostgreSQL is responsive: `docker exec srscm-db pg_isready`
   - Check disk usage: `docker exec srscm-db df -h /var/lib/postgresql`
   - Alert if disk usage > 80%
   - Action: Engage database team if issues present

### 2.2 Monitoring Dashboard Setup

1. Open Grafana dashboard: https://grafana.internal/d/srscm-daily
2. Set time range to last 24 hours
3. Document baseline metrics:
   - Alert count: ___
   - System CPU: ___
   - Memory usage: ___
   - Threat detection latency (p95): ___

## 3. Hourly Monitoring Tasks (Every hour on the hour)

### 3.1 Alert Queue Review

1. **Login to alert console:** `https://alerts.srscm.internal`
2. **Check alert queue:**
   - Critical alerts (red): Should be 0-2 per hour
   - Warning alerts (yellow): Document count
   - Info alerts (blue): Review sample for patterns
3. **Actions:**
   - Critical alert → Immediate escalation to SecOps (Slack: #srscm-critical)
   - 5+ warning alerts in single hour → Check logs for root cause
   - Info alerts trending upward → Investigate for false positives

### 3.2 Performance Metrics

Run the hourly metrics check script:
```bash
docker exec srscm-api python scripts/metrics-check.py
```

Expected output includes:
- Mean Time to Detect (MTTD): < 5 minutes
- Event processing latency (p95): < 2 seconds
- System availability: > 99.5%

### 3.3 Data Quality Spot Check

- Verify at least 1000 events received from SAP in the last hour
- Check for any SAP field extraction errors in logs
- Count unique data sources (should be stable day-to-day)

## 4. Daily Close-Out Tasks (17:00 UTC)

### 4.1 End-of-Day Report

1. **Generate daily summary:**
   ```bash
   docker exec srscm-api python scripts/daily-report.py --date today --output /tmp/daily-report.json
   ```

2. **Review key metrics:**
   - Total alerts generated: ___
   - Unique threat patterns detected: ___
   - False positive rate: ___
   - System uptime: ___

3. **Post to team channel:** Slack #ops-daily-standup with report

### 4.2 Log Retention Check

1. Verify logs are within retention policy:
   ```bash
   docker exec srscm-db psql -c "SELECT pg_size_pretty(pg_database_size('srscm')) as db_size;"
   ```

2. If database size > quota, trigger cleanup (see Data Retention & Cleanup Runbook)

### 4.3 Incident Review

- Check if any critical incidents occurred today
- If yes, log into incident tracking system
- Escalate recurring issues to platform team

## 5. Alerting Thresholds and Escalation

| Metric | Threshold | Action | Escalation |
|--------|-----------|--------|------------|
| MTTD | > 10 min | Check logs | SecOps lead |
| Alert latency (p95) | > 5 sec | Restart API | Platform |
| Database size | > 80% quota | Run cleanup | DBA |
| SAP connector failures | > 3 in 1 hour | Restart connector | SecOps lead |
| Splunk stream lag | > 30 sec | Check network | Network team |

## 6. Communication Channels

- **Critical alerts:** #srscm-critical (PagerDuty integration)
- **Daily standup:** #ops-daily-standup
- **Escalations:** Direct Slack DM to on-call SecOps lead
- **Scheduled maintenance:** #srscm-maintenance

## 7. Change History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-05-28 | Initial runbook | Operations |
