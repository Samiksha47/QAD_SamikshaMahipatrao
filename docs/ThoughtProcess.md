# Thought Process & Trade-offs

## Why This Pipeline Design?
- **Shift-left approach**: Embedding security early in the SDLC prevents costly late-stage fixes.
- **Automation**: Manual testing is too slow for modern CI/CD. Automated scans keep up with frequent commits.
- **Defense-in-depth**: Multiple layers of checks (SAST, DAST, SCA, container scans) ensure coverage across different risk areas.

## Trade-offs Considered
1. **Speed vs Security**
   - Running all scans on every commit slows developers.
   - Solution: lightweight scans on PRs, deeper scans nightly/weekly.

2. **Strictness vs Productivity**
   - Blocking every warning frustrates developers.
   - Solution: block only *critical/high* issues; medium issues → warnings.

3. **Open Source vs Commercial Tools**
   - Commercial tools are powerful but costly.
   - Solution: use open-source tools (Semgrep, Trivy, OWASP ZAP) for student/demo pipeline.

4. **False Positives vs Coverage**
   - Too many false alerts create “alert fatigue.”
   - Solution: tune rules gradually and use prioritization.

5. **Security vs Usability**
   - Developers want fast merges, but security requires checks.
   - Solution: balance by running fast checks inline and full scans asynchronously.

## Final Decision
The chosen pipeline balances **developer velocity** with **security assurance**, ensuring that only secure builds reach production while avoiding unnecessary delays.
