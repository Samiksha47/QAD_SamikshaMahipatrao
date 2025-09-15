# Compliance Mapping

This pipeline enforces security standards and compliance requirements:

## OWASP Top 10
- **A01: Injection** → SAST/DAST catch unsafe SQL, command injections.
- **A02: Broken Authentication** → DAST tests login endpoints.
- **A03: Sensitive Data Exposure** → Secret scans, encryption checks.
- **A05: Security Misconfiguration** → Container/IaC scanning.
- **A06: Vulnerable Components** → Dependency scans (SCA).

## GDPR (General Data Protection Regulation)
- Ensures personal data is not logged insecurely.
- Secret scanning prevents accidental exposure of user data.
- Access control and audit logging checks integrated in CI/CD.

## ISO 27001
- Enforces secure development lifecycle practices.
- CI/CD logs provide audit trails for every build.
- Automated compliance checks ensure policy adherence.

## Other Standards (Optional)
- **PCI-DSS**: Ensure no hardcoded card data.
- **HIPAA**: For healthcare apps → protect PHI in pipelines.
