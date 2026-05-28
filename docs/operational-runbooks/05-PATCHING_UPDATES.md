# Patching & Updates Runbook

**Document Version:** 1.0  
**Last Updated:** 2026-05-28  
**Maintained By:** Platform & Security Teams  
**Review Cycle:** Quarterly or after major updates

## 1. Purpose

Define procedures for applying security patches, dependency updates, and version upgrades to SRSCM systems while maintaining availability and minimizing risk.

## 2. Patch Classification & Schedule

### 2.1 Patch Types

| Type | Severity | SLA to Deploy | Testing Requirement | Downtime Allowed |
|------|----------|---------------|-------------------|-----------------|
| Security (Critical) | CVSS 9.0+ | 24 hours | Staging + staging smoke tests | Yes, can plan |
| Security (High) | CVSS 7.0-8.9 | 7 days | Staging + full test suite | No, during maint window |
| Bug fix | Medium | 14 days | Staging only | No |
| Feature/Enhancement | Low | 30 days | Staging + acceptance testing | No, during maint window |

### 2.2 Release Schedule

- **Security patches:** ASAP, within SLA
- **Regular updates:** 2nd Tuesday of month, 09:00-11:00 UTC
- **Hotfixes:** Anytime (requires SecOps lead approval)
- **Blackout periods:** Phase 5 Hypercare (Week 11-12)

### 2.3 Monitoring Patches

**Automated scanning every 6 hours:**
```bash
# Trivy scanning for container vulnerabilities
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --severity HIGH,CRITICAL \
  srscm:latest >> /var/log/security-scan.log
```

**Subscribe to advisories:**
- GitHub: Watch releases for `bossturteam/srscm`
- Docker Hub: Enable notifications for `srscm` image
- NPM/Python: Subscribe to security bulletins for dependencies

---

## 3. Dependency Update Process

### 3.1 Automated Dependency Updates

**Renovate bot runs daily:**
- Checks for new versions of all dependencies
- Creates pull requests for non-breaking updates
- Runs tests on each PR automatically
- Safe to auto-merge if: tests pass + no security issues

**PR approval flow:**
1. Renovate creates PR (e.g., "Update postgres from 14.5 to 14.6")
2. Automated tests run (30 minutes)
3. If all tests pass → auto-merge to main
4. If tests fail → manual review required

**Configuration:** `.renovaterc.json`
```json
{
  "extends": ["config:base"],
  "automerge": true,
  "majorVersions": false,
  "minorVersions": true,
  "patchVersions": true,
  "prConcurrentLimit": 5,
  "schedule": ["before 09:00"]
}
```

### 3.2 Manual Dependency Updates

**For breaking changes or major versions:**

1. **Create a feature branch:**
   ```bash
   git checkout -b update/postgres-15-upgrade
   ```

2. **Update in isolation:**
   ```bash
   # For Python
   pip install --upgrade psycopg2-binary==3.1.0
   python -m pip freeze > requirements.txt
   
   # For Node
   npm update package-name@latest
   npm audit fix
   ```

3. **Test on staging:**
   ```bash
   docker-compose -f docker-compose.staging.yml up -d
   
   # Run full test suite
   pytest tests/ -v --tb=short
   
   # Manual testing (30 minutes minimum)
   # Check all critical workflows
   ```

4. **Create PR with test evidence:**
   - Link to staging test results
   - Document any compatibility changes
   - Get peer review from 2 engineers

5. **Deploy to production (after PR approval):**
   ```bash
   git merge update/postgres-15-upgrade
   docker pull srscm:latest
   docker-compose up -d
   
   # Verify
   curl http://localhost:8080/health
   ```

---

## 4. Container Image Updates

### 4.1 Base Image Patching

**Current base images:**
- `python:3.11-slim` - Application
- `postgres:15-alpine` - Database
- `redis:7-alpine` - Cache
- `ubuntu:22.04` - Tools

**Process:**

1. **Monitor for new base image versions:**
   ```bash
   # Manual check weekly
   docker pull python:3.11-slim
   docker image inspect python:3.11-slim | grep Created
   ```

2. **Rebuild SRSCM image:**
   ```bash
   # Trigger build with latest base images
   docker build --no-cache \
     --build-arg PYTHON_VERSION=3.11-slim \
     -t srscm:$(date +%Y%m%d) .
   ```

3. **Test new image:**
   ```bash
   docker-compose -f docker-compose.staging.yml up -d
   
   # Run critical path tests
   pytest tests/integration/ -v
   ```

4. **Tag and deploy:**
   ```bash
   docker tag srscm:20260528 srscm:latest
   docker tag srscm:20260528 gcr.io/srscm-prod/srscm:latest
   docker push gcr.io/srscm-prod/srscm:latest
   
   # Production deployment
   docker pull srscm:latest
   docker-compose up -d srscm-api
   ```

---

## 5. SAP Connector Updates

### 5.1 SAP RFC Patches

**When SAP releases RFC library updates:**

1. **Check compatibility:**
   - SAP Note: Check for known issues with our version
   - Test on DEV SAP system first
   - Verify no authentication changes

2. **Deploy to connector:**
   ```bash
   # Update Python requirement
   echo "pyrfc==2.5.1" >> requirements.txt
   
   # Rebuild connector image
   docker build -f Dockerfile.connector -t srscm-sap-connector:latest .
   
   # Test on staging SAP system
   docker run --rm -e SAP_HOST=dev.sap.internal \
     -e SAP_CLIENT=800 \
     srscm-sap-connector:latest \
     python test-connection.py
   ```

3. **Gradual production rollout:**
   ```bash
   # 1. Deploy to 1 replica (if multi-replica)
   docker service update --image srscm-sap-connector:latest --replicas 1 srscm-connector
   
   # 2. Monitor for 30 minutes
   docker logs -f srscm-sap-connector
   
   # 3. If healthy, scale up
   docker service update --replicas 3 srscm-connector
   ```

### 5.2 SAP Kernel Patches

**When SAP system receives kernel patches:**

1. **Notify SAP team:** Request maintenance window
2. **Pre-patch testing:**
   - Stop SRSCM connector (graceful shutdown)
   - Verify no in-flight transactions
3. **Post-patch validation:**
   - Test SAP connectivity: `python test-sap-connection.py`
   - Verify all RFC functions respond
   - Restart SRSCM connector

---

## 6. Security Patch Deployment (Critical)

### 6.1 Critical CVE Response (CVSS 9.0+)

**Timeline: Deploy within 24 hours**

**Example:** CVE found in Python dependency

1. **Immediate (0-2 hours):**
   - Verify impact on SRSCM (review code using vulnerable module)
   - If impactful: Create emergency ticket
   - Estimate fix complexity (minor patch vs. code change)

2. **Short-term (2-8 hours):**
   - If patch available:
     ```bash
     pip install --upgrade vulnerable-package==X.X.X
     ```
   - If no patch: Determine workaround
   - Run full test suite on fix

3. **Deployment (8-24 hours):**
   - Deploy to production during business hours if possible
   - If exploitable in wild: Deploy immediately regardless of time
   ```bash
   docker build -t srscm:patched-CRITICAL .
   docker push gcr.io/srscm-prod/srscm:patched-CRITICAL
   
   # Production deployment (blue-green if possible)
   docker-compose pull
   docker-compose up -d
   ```

4. **Post-deployment:**
   - Verify vulnerability patched: `docker run trivy image srscm:patched-CRITICAL`
   - Monitor for issues (4-hour watch period)
   - Post incident report to security team

### 6.2 High CVE Response (CVSS 7.0-8.9)

**Timeline: Deploy within 7 days**

1. **Assessment (24 hours):**
   - Evaluate risk to SRSCM
   - Determine if patch available or workaround needed
   - Plan deployment window

2. **Testing (3 days):**
   - Deploy to staging
   - Full test suite
   - Acceptance testing with team

3. **Production deployment (days 4-7):**
   - Schedule during maintenance window
   - Deploy with monitoring
   - Keep deployment team on standby 1 hour after

---

## 7. Upgrade Testing Protocol

### 7.1 Pre-Upgrade Checklist

Before ANY update to production:

- [ ] Backup current production database
- [ ] Backup current configuration
- [ ] Staging environment deployed with new version
- [ ] All automated tests passing on staging
- [ ] No active critical incidents
- [ ] Maintenance window scheduled
- [ ] Rollback plan documented and tested
- [ ] Change ticket approved by 2 leads
- [ ] On-call team notified

### 7.2 Staging Test Suite

**Run these tests on staging before production deployment:**

```bash
# 1. Health checks
pytest tests/health/ -v

# 2. Integration tests
pytest tests/integration/ -v --timeout=300

# 3. Performance regression
pytest tests/performance/ -v --benchmark

# 4. Security tests
pytest tests/security/ -v

# 5. SAP connector tests (if applicable)
pytest tests/sap-connector/ -v

# 6. Manual smoke test (30 minutes)
# - Generate test alert
# - Verify in SIEM
# - Check dashboard metrics
# - Test user login/logout
```

### 7.3 Upgrade Window Procedure

**Estimated time: 30 minutes (+ testing)**

1. **Pre-deployment (T-0:10):**
   ```bash
   # Notify team
   slack-send "Starting deployment to production at T-5"
   
   # Create backup
   docker exec srscm-db pg_dump srscm > /backups/pre-upgrade.sql
   ```

2. **Deployment (T-0:00):**
   ```bash
   # Pull new image
   docker pull srscm:latest
   
   # Stop services gracefully
   docker-compose down
   
   # Deploy new version
   docker-compose up -d
   
   # Wait for startup (30-60 seconds)
   sleep 60
   ```

3. **Verification (T+0:05):**
   ```bash
   # Health check
   curl -f http://localhost:8080/health || exit 1
   
   # Check services running
   docker ps | grep -q srscm-api || exit 1
   
   # Verify database connected
   docker exec srscm-api python -c "import db; db.ping()" || exit 1
   
   # Check for errors in logs
   ERROR_COUNT=$(docker logs srscm-api | grep ERROR | wc -l)
   [ $ERROR_COUNT -lt 5 ] || exit 1
   ```

4. **Monitoring (T+0:30):**
   - Watch metrics dashboard
   - Monitor error rate
   - Check alert processing rate
   - Verify SIEM stream active

5. **Success (T+1:00):**
   ```bash
   # Post completion message
   slack-send "Production deployment successful. All systems operational."
   
   # Update ticket
   jira-comment BOS-XYZ "Deployment complete. Version: XYZ"
   ```

### 7.4 Rollback Procedure (if needed)

**Execute immediately if any of:**
- Error rate > 1%
- Alert processing stops for > 1 minute
- Database connectivity lost
- SIEM stream fails

**Rollback steps:**
```bash
# 1. Stop current version
docker-compose stop

# 2. Restore backup
docker exec srscm-db psql srscm < /backups/pre-upgrade.sql

# 3. Revert to previous image
docker-compose -f docker-compose.backup.yml up -d

# 4. Verify services
curl http://localhost:8080/health

# 5. Post incident
slack-send "ROLLBACK EXECUTED. Previous version restored. RCA pending."

# 6. Engage incident commander
# Create RCA ticket
```

---

## 8. Coordinated Updates with SAP

### 8.1 SAP Patch Tuesday Coordination

When SAP releases monthly patches:

1. **Weeks 1-2:** Review patch notes
   - Impact assessment on SRSCM
   - Any SAP RFC changes?
   - New security features?

2. **Week 2:** Deploy to DEV/QA SAP systems
   - Verify RFC functions still work
   - Test connector on DEV SAP

3. **Week 3:** SAP patches PROD system
   - Coordinate downtime window
   - SRSCM connector takes downtime (planned)
   - Post-patch validation by SAP team

4. **Week 4:** Verify SRSCM connector
   - Restart connector
   - Verify RFC connectivity
   - Monitor for issues

---

## 9. Version Tracking

### 9.1 Current Versions

**Update this table after each deployment:**

| Component | Current Version | Release Date | Next Update |
|-----------|-----------------|--------------|------------|
| SRSCM App | 2.5.0 | 2026-05-28 | TBD |
| Python | 3.11.2 | 2026-05-28 | 3.11.3 (when available) |
| PostgreSQL | 15.3 | 2026-05-28 | 15.4 (planned) |
| SAP RFC | 2.5.1 | 2026-04-01 | 2.6.0 (planned) |
| SIEM Connector | 1.2.0 | 2026-05-01 | 1.2.1 (patch) |

### 9.2 Update Log

```bash
# Create entry after each deployment
cat >> UPDATES_LOG.md << EOF
## [Date] - Version X.X.X

**Changes:**
- [List changes]

**Testing:** [Link to test results]
**Deployed By:** [Name]
**Approval:** [Ticket]
**Duration:** [Minutes]
**Issues:** [Any issues or rollback]

EOF
```

---

## 10. Change History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-05-28 | Initial runbook | Operations |
