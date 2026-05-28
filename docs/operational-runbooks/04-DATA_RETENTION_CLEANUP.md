# Data Retention & Cleanup Runbook

**Document Version:** 1.0  
**Last Updated:** 2026-05-28  
**Maintained By:** Operations & DBA Teams  
**Review Cycle:** Quarterly

## 1. Purpose

Define data retention policies, cleanup procedures, and archival processes for SRSCM audit logs, alerts, and events. Ensures system performance, compliance, and storage cost optimization.

## 2. Data Retention Policy

### 2.1 Retention Schedule

| Data Type | Retention Period | Archive? | Notes |
|-----------|-----------------|----------|-------|
| Real-time alerts | 90 days | Yes | SIEM keeps 1 year |
| SAP events (raw) | 30 days | Yes | High volume, keep for pattern analysis |
| Alert audit trail | 2 years | Yes | Compliance requirement |
| API logs | 30 days | No | Debug purposes only |
| Splunk/SIEM stream | Splunk policy | N/A | Managed by SIEM team |
| Database backups | 7 full + 30 days incrementals | Yes | Disaster recovery |
| Configuration snapshots | Indefinite | N/A | Version controlled in Git |

### 2.2 Storage Quotas

| Component | Quota | Alert Threshold |
|-----------|-------|------------------|
| PostgreSQL database | 200 GB | 80% (160 GB) |
| Alert archive (local) | 500 GB | 80% |
| Log volume | 100 GB | 75% |

### 2.3 Compliance Requirements

- **SOX Audit Trail:** Alert modifications must be retained 7 years
- **GDPR:** User data must be deleted upon request within 30 days
- **Internal Policy:** SoD violations must be retained for investigation period (2 years)

## 3. Automated Cleanup (Daily Process)

### 3.1 Daily Cleanup Job Configuration

The system runs automatic cleanup daily at 02:00 UTC:

**Configuration file:** `config/cleanup-policy.yaml`
```yaml
cleanup:
  enabled: true
  schedule: "0 2 * * *"  # 2 AM UTC daily
  jobs:
    - name: "expire_raw_events"
      table: "sap_events"
      retention_days: 30
      enabled: true
    
    - name: "expire_api_logs"
      table: "api_logs"
      retention_days: 30
      enabled: true
    
    - name: "expire_non_critical_alerts"
      table: "alerts"
      where: "severity != 'CRITICAL'"
      retention_days: 90
      enabled: true
    
    - name: "vacuum_database"
      operation: "vacuum_analyze"
      enabled: true
      schedule: "0 3 * * *"  # After cleanup
```

### 3.2 Manual Cleanup Trigger

If database reaches 80% quota before next scheduled cleanup:

```bash
# 1. Check current usage
docker exec srscm-db du -sh /var/lib/postgresql/data/

# 2. View cleanup job status
docker exec srscm-api python manage.py cleanup-jobs --status

# 3. Run cleanup immediately
docker exec srscm-api python manage.py run-cleanup --aggressive

# 4. Verify results
docker exec srscm-db psql -c "SELECT pg_size_pretty(pg_database_size('srscm'));"
```

### 3.3 Monitoring Cleanup Execution

**Dashboard:** https://grafana.internal/d/srscm-cleanup-jobs

Track these metrics:
- `cleanup_job_duration_seconds` - How long cleanup takes
- `cleanup_rows_deleted` - How many rows removed
- `cleanup_errors` - Any failures
- `database_size_after_cleanup` - Storage freed

**Alerts:**
- If cleanup takes > 30 minutes: Investigate slow queries
- If cleanup errors > 0: Check logs for issues
- If space freed < 20 GB: May need manual archival

---

## 4. Manual Data Archival (Quarterly)

### 4.1 Archive Old Alerts (Every 90 days)

**Purpose:** Move cold data to compressed archive, freeing hot storage

```bash
# 1. Create archive directory
mkdir -p /archives/alerts/2026-Q2

# 2. Export alerts older than 90 days
docker exec srscm-db psql << EOF
COPY (
  SELECT * FROM alerts 
  WHERE created_at < NOW() - INTERVAL '90 days'
  AND archived = false
) TO STDOUT 
WITH CSV HEADER
EOF > /archives/alerts/2026-Q2/alerts-export-$(date +%Y%m%d).csv

# 3. Compress archive
gzip /archives/alerts/2026-Q2/alerts-export-*.csv

# 4. Verify export completeness
wc -l /archives/alerts/2026-Q2/*.gz

# 5. Mark as archived in database
docker exec srscm-db psql -c "UPDATE alerts SET archived = true WHERE created_at < NOW() - INTERVAL '90 days' AND archived = false;"

# 6. Verify archive successful
docker exec srscm-db psql -c "SELECT COUNT(*) FROM alerts WHERE archived = true;"

# 7. Upload to S3 (long-term storage)
aws s3 cp /archives/alerts/2026-Q2/ s3://srscm-archives/alerts/2026-Q2/ --recursive --sse AES256

# 8. Verify S3 upload
aws s3 ls s3://srscm-archives/alerts/2026-Q2/ --recursive --human-readable
```

**Timing:** Run during maintenance window (low activity)

---

### 4.2 Archive SAP Events (Monthly)

**Purpose:** Free database space while preserving event history for pattern analysis

```bash
# 1. Export events older than 30 days
docker exec srscm-db psql << EOF
COPY (
  SELECT * FROM sap_events 
  WHERE ingested_at < NOW() - INTERVAL '30 days'
) TO STDOUT 
WITH CSV HEADER
EOF | gzip > /archives/events/sap-events-$(date +%Y%m%d).csv.gz

# 2. Delete exported events from database
docker exec srscm-db psql -c "DELETE FROM sap_events WHERE ingested_at < NOW() - INTERVAL '30 days';"

# 3. Run VACUUM to reclaim space
docker exec srscm-db psql -c "VACUUM FULL sap_events;"

# 4. Verify space reclaimed
docker exec srscm-db du -sh /var/lib/postgresql/data/base/

# 5. Backup the archive file
cp /archives/events/sap-events-*.csv.gz /backups/archive-backup/
```

**Frequency:** 1st day of each month

---

## 5. Critical Data Preservation (Don't Delete)

### 5.1 Compliance-Critical Data

**DO NOT delete without authorization:**

- Active SoD violation alerts (regardless of age)
- User provisioning/deprovisioning audit trail
- Access approval change history
- Emergency access (firefighter ID) checkout logs
- Configuration change audit trail
- Failed authentication attempts (> 5 in 1 hour)

**Retention requirement:** 2 years minimum

**How to protect:**
```bash
# Mark rows for preservation
docker exec srscm-db psql -c "
UPDATE alerts 
SET do_not_delete = true 
WHERE alert_type IN ('SOD_VIOLATION', 'EMERGENCY_ACCESS', 'AUTH_FAILURE')
  AND severity = 'CRITICAL';"

# Verify protection
docker exec srscm-db psql -c "
SELECT COUNT(*) as protected_rows 
FROM alerts 
WHERE do_not_delete = true;"
```

### 5.2 Recent High-Severity Data

**DO NOT delete:**
- Any alert from last 7 days (incident investigation window)
- Critical (severity=CRITICAL) alerts from last 90 days
- Active incidents or open tickets referencing the data

---

## 6. Database Performance Tuning

### 6.1 Automatic VACUUM Schedule

Runs after each data deletion to reclaim storage:

```bash
# Current schedule (from config)
docker exec srscm-api python manage.py show-vacuum-schedule

# Edit schedule if needed
# Edit: config/maintenance.yaml
# Restart: docker-compose restart srscm-api
```

### 6.2 Index Maintenance

**Check index bloat:**
```bash
docker exec srscm-db psql << EOF
SELECT schemaname, tablename, indexname,
       pg_size_pretty(pg_relation_size(indexrelid)) as index_size
FROM pg_stat_user_indexes
WHERE idx_blk_read > 1000000  -- Frequently accessed
ORDER BY pg_relation_size(indexrelid) DESC;
EOF
```

**Rebuild bloated indexes (during maintenance window):**
```bash
# Identify index
# docker exec srscm-db psql -c "REINDEX INDEX CONCURRENTLY index_name;"
```

### 6.3 Query Optimization

**Identify slow queries:**
```bash
docker exec srscm-db psql << EOF
SELECT query, calls, mean_exec_time 
FROM pg_stat_statements 
WHERE mean_exec_time > 1000  -- > 1 second
ORDER BY mean_exec_time DESC 
LIMIT 10;
EOF
```

**Create indexes for slow queries:**
```bash
# Example: If alerts table filtered by severity frequently
docker exec srscm-db psql -c \
  "CREATE INDEX CONCURRENTLY idx_alerts_severity ON alerts(severity, created_at DESC);"
```

---

## 7. Disaster Recovery & Restoration

### 7.1 Restore from Backup

**Scenario:** Need to recover deleted data

```bash
# 1. Identify which backup to restore
ls -lh /backups/srscm-*.sql | tail -5

# 2. Create temporary restore database
docker exec srscm-db psql -c "CREATE DATABASE srscm_restore;"

# 3. Restore backup to temp database
docker exec srscm-db psql -d srscm_restore < /backups/srscm-2026-05-27.sql

# 4. Query restored database for needed data
docker exec srscm-db psql -d srscm_restore -c "SELECT * FROM alerts WHERE id = '<alert-id>';"

# 5. Merge data back if needed
docker exec srscm-db psql << EOF
INSERT INTO alerts (SELECT * FROM srscm_restore.public.alerts WHERE id = '<alert-id>');
EOF

# 6. Drop temporary database
docker exec srscm-db psql -c "DROP DATABASE srscm_restore;"
```

### 7.2 Point-in-Time Recovery (PITR)

**If PITR is configured:**

```bash
# List available backup timelines
docker exec srscm-db ls -la /var/lib/postgresql/wal/

# Restore to specific time
# This requires Postgres WAL archiving setup - contact DBA
```

---

## 8. Storage Cost Optimization

### 8.1 Compression Strategy

**Current:** Raw events compressed after 30 days
**Target:** Reduce storage costs by 60%

```bash
# Compression rates observed:
# - Raw events: 85% compression (1 TB → 150 GB)
# - Alert logs: 70% compression (100 GB → 30 GB)

# Enable aggressive compression for very old data
find /archives -name "*.csv" -mtime +90 -exec \
  sh -c 'gzip -9 "$1" && echo "Compressed $1"' _ {} \;
```

### 8.2 S3 Archive Lifecycle

Configure automatic archival to cheaper storage tier:

```bash
# Current: Hot storage (AWS S3 Standard)
# 30 days: S3 Standard-IA (Infrequent Access)
# 90 days: S3 Glacier (Cold storage, lower cost)

# S3 Lifecycle policy file: s3-lifecycle-policy.json
# Apply: aws s3api put-bucket-lifecycle-configuration --bucket srscm-archives --lifecycle-configuration file://s3-lifecycle-policy.json
```

---

## 9. Audit and Compliance

### 9.1 Deletion Audit Log

All deletions are logged in `deletion_audit` table:

```bash
# Query deletion history
docker exec srscm-db psql -c "
SELECT deleted_at, table_name, row_count, deleted_by 
FROM deletion_audit 
WHERE deleted_at > NOW() - INTERVAL '30 days' 
ORDER BY deleted_at DESC;"
```

### 9.2 Compliance Verification

**Monthly compliance check:**
```bash
# Verify critical data NOT deleted
docker exec srscm-db psql -c "
SELECT COUNT(*) as critical_sod_alerts 
FROM alerts 
WHERE alert_type = 'SOD_VIOLATION' 
  AND severity = 'CRITICAL' 
  AND created_at > NOW() - INTERVAL '2 years';"

# Should return: > 100 (depending on real violations)
# If < 100: investigate potential unauthorized deletion
```

### 9.3 Archive Integrity Check

**Quarterly:**
```bash
# Verify all archived files readable
for file in /archives/**/*.gz; do
  if ! gunzip -t "$file" 2>/dev/null; then
    echo "CORRUPTION DETECTED: $file"
  fi
done

# Verify S3 checksums match local
aws s3 sync /archives s3://srscm-archives --dryrun --checksum-only
```

---

## 10. Emergency Procedures

### 10.1 Database Disk Full (Space Exhausted)

**If database quota exceeded:**

```bash
# 1. IMMEDIATE: Stop new writes
docker exec srscm-api python manage.py set-mode read-only

# 2. Run aggressive cleanup NOW
docker exec srscm-api python manage.py run-cleanup --aggressive --delete-all-expired

# 3. Archive recent cold data
docker exec srscm-db psql -c "DELETE FROM sap_events WHERE ingested_at < NOW() - INTERVAL '7 days';"

# 4. VACUUM FULL (reclaim all space, takes 30+ minutes)
docker exec srscm-db psql -c "VACUUM FULL ANALYZE;"

# 5. Expand disk volume (if quota-based)
# Contact infrastructure team to expand /var/lib/postgresql volume

# 6. Resume normal operations
docker exec srscm-api python manage.py set-mode read-write

# 7. Post-incident review
# Create ticket: "Storage quota exceeded - review retention policies"
```

---

## 11. Change History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-05-28 | Initial runbook | Operations |
