# Metrics & KPIs

Tracking metrics helps measure pipeline effectiveness and improve security posture.

## Core Security Metrics
- **MTTD (Mean Time to Detect)** → Average time to discover vulnerabilities.
- **MTTR (Mean Time to Remediate)** → Average time developers take to fix.
- **# of Vulnerabilities per Build** → Tracked by severity (Critical, High, Medium).
- **False Positive Rate** → To measure scanner quality.

## Pipeline Health Metrics
- **Scan Duration** → Time taken by SAST, DAST, SCA scans.
- **Build Failure Rate** → Percentage of builds blocked due to security.
- **PR Gate Failures** → How often merges are stopped for critical findings.

## Compliance Metrics
- **Coverage of OWASP Top 10 checks** (percentage).
- **Compliance Pass Rate** → Number of builds that meet OWASP/GDPR/ISO controls.
- **Secrets Detection** → # of secrets exposed vs # blocked.

## Reporting & Dashboards
- Export results to dashboards (Grafana, GitHub Security tab, or Excel).
- Weekly/Monthly reports highlight trends in vulnerabilities and remediation speed.
