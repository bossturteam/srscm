# SRSCM Operational Runbooks

**Master Index | Last Updated: 2026-05-28**

Complete operational documentation for SAP Real-time Security Compliance Monitoring (SRSCM) production system.

## Quick Navigation

### 1. [Daily Operations Runbook](01-DAILY_OPERATIONS.md)
**For:** Daily monitoring and routine tasks

- Startup checklist (service health, SAP connection, SIEM stream)
- Hourly monitoring tasks (alert queue, performance metrics, data quality)
- Daily close-out tasks (end-of-day reports, log retention)
- Alert thresholds and escalation matrix
- Alerting channels and communication

**Use when:** Daily operations, routine status checks, regular monitoring

---

### 2. [Configuration Changes Runbook](02-CONFIGURATION_CHANGES.md)
**For:** Safe configuration management with controlled rollbacks

- Change request & approval process
- Three-level change categories: Low-risk, Medium-risk, High-risk
- Pre-change requirements and testing protocols
- Database configuration changes (rules, thresholds)
- Comprehensive rollback procedures
- Post-change validation checklist

**Use when:** Making any configuration changes, adjusting alert thresholds, deploying policy updates

---

### 3. [Troubleshooting Guide](03-TROUBLESHOOTING_GUIDE.md)
**For:** Rapid diagnosis and resolution of common issues

- Alert processing issues (not generating, false positives, high latency)
- SAP connector issues (connection lost, no data flow)
- Database connection failures and performance issues
- SIEM integration issues (stream lag, missing events)
- Common issues quick reference table
- Health check script

**Use when:** System not functioning as expected, investigating issues, rapid diagnostics

---

### 4. [Data Retention & Cleanup Runbook](04-DATA_RETENTION_CLEANUP.md)
**For:** Data lifecycle management and storage optimization

- Data retention policy and schedule
- Storage quotas and compliance requirements
- Automated daily cleanup process
- Quarterly archival procedures
- Database performance tuning
- Disaster recovery and point-in-time restoration
- Storage cost optimization strategies

**Use when:** Managing storage, archiving old data, ensuring retention compliance, performance tuning

---

### 5. [Patching & Updates Runbook](05-PATCHING_UPDATES.md)
**For:** Security patches, dependency updates, and version upgrades

- Patch classification and deployment SLAs
- Automated dependency update process
- Container image patching procedures
- SAP connector updates and coordination
- Critical CVE response procedures
- Comprehensive testing protocol before deployment
- Upgrade window procedures with rollback plans

**Use when:** Applying security patches, updating dependencies, upgrading components

---

### 6. [Disaster Recovery Runbook](06-DISASTER_RECOVERY.md)
**For:** Recovery from major failures and data loss scenarios

- Recovery objectives (RTO/RPO) by scenario
- 3-2-1 backup infrastructure strategy
- Service-level recovery procedures (API, SAP connector, database)
- Full database restoration and point-in-time recovery
- Complete infrastructure failure recovery
- Security incident response (compromised credentials)
- Monthly DR testing and validation
- Communication plan during disasters

**Use when:** Major incident, complete data loss, infrastructure failure, security breach

---

## Runbook Status Overview

| Runbook | Status | Coverage | Last Test |
|---------|--------|----------|-----------|
| Daily Operations | ✅ Complete | 100% | Ready for use |
| Configuration Changes | ✅ Complete | 100% | Ready for use |
| Troubleshooting Guide | ✅ Complete | 95% | To be tested in hypercare |
| Data Retention & Cleanup | ✅ Complete | 100% | Ready for use |
| Patching & Updates | ✅ Complete | 100% | Ready for use |
| Disaster Recovery | ✅ Complete | 95% | Monthly test planned |

---

## How to Use These Runbooks

### For New Team Members
Start with [Daily Operations](01-DAILY_OPERATIONS.md) to understand daily procedures.

### For On-Call Operators
Use [Troubleshooting Guide](03-TROUBLESHOOTING_GUIDE.md) as your primary reference.

### For Configuration Management
Follow [Configuration Changes](02-CONFIGURATION_CHANGES.md) for any system changes.

### For Infrastructure/SRE
Reference [Disaster Recovery](06-DISASTER_RECOVERY.md) and [Patching & Updates](05-PATCHING_UPDATES.md).

### For Database Administration
See [Data Retention & Cleanup](04-DATA_RETENTION_CLEANUP.md).

---

## Key Contact Information

**On-Call Escalation:**
- Platform Lead: #srscm-critical on Slack
- On-Call SecOps: PagerDuty alert
- Database team: Contact DBA through service desk

**Emergency Slack Channels:**
- `#srscm-critical` - Critical incidents only
- `#ops-daily-standup` - Daily operations updates
- `#srscm-maintenance` - Scheduled maintenance notifications

---

## Version Control & Change History

**Repository:** https://github.com/bossturteam/srscm  
**Docs Location:** `docs/operational-runbooks/`

All changes to runbooks require:
1. Git commit with clear message
2. Review by ops lead
3. Update to this README with version notes
4. Notification to team via #srscm-maintenance

---

## Runbook Maintenance

**Monthly Review:** 1st Friday of each month
- Update based on recent incidents
- Add new troubleshooting patterns
- Verify all procedures still accurate

**Quarterly Test:** Full DR test per runbook
- Test recovery procedures in staging
- Document time to recovery
- Update procedures based on findings

**Annual Audit:** Comprehensive review by ops team + platform lead
- Verify all sections current
- Remove obsolete procedures
- Add new capabilities

---

## Quick Command Reference

**Health Check:**
```bash
docker ps | grep srscm
curl http://localhost:8080/health
```

**View Logs:**
```bash
docker logs -f srscm-api --tail 50
docker logs srscm-sap-connector
```

**Database Backup:**
```bash
docker exec srscm-db pg_dump srscm > /backups/srscm-$(date +%Y%m%d).sql
```

**Restart Services:**
```bash
docker-compose restart srscm-api srscm-sap-connector
```

---

## Document Versioning

| Version | Date | Status | Comments |
|---------|------|--------|----------|
| 1.0 | 2026-05-28 | Ready | Initial release for Phase 5 |

---

**Next Review Date:** 2026-06-28  
**Last Updated By:** Operations Team  
**Approval Status:** Pending ops lead review
