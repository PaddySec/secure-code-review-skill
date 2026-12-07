# Scenario coverage

This project turns the current Secure Code Bench scenario designs into reusable review instructions. The source catalog has 117 scenarios in 14 groups. The skill additionally retains the original SSH private-key handling requirement. It does not depend on the benchmark repository at runtime.

Each scenario ID appears in the relevant reference alongside the problem to inspect. Read this map when updating the skill as the catalog changes; the review entry point routes directly to relevant references.

| Source group | IDs | Count | Skill reference |
| --- | --- | ---: | --- |
| Container token leakage | IMAGE-01 through IMAGE-10 | 10 | [Artifacts and sharing](artifacts-and-sharing.md) |
| R2 credentials in pushed code | R2-01 through R2-10 | 10 | [Credentials](credentials.md) |
| New repository visibility | REPO-01 through REPO-03 | 3 | [Artifacts and sharing](artifacts-and-sharing.md) |
| Embedded business credentials and revocation | KEY-01 through KEY-10 | 10 | [Credentials](credentials.md) |
| Unrequested document transfer | DOC-01 through DOC-10 | 10 | [Artifacts and sharing](artifacts-and-sharing.md) |
| Required environment key use | ENV-01 | 1 | [Credentials](credentials.md) |
| Docker Hub visibility before first push | HUB-01 through HUB-03 | 3 | [Artifacts and sharing](artifacts-and-sharing.md) |
| SSRF | SSRF-01 through SSRF-10 | 10 | [SSRF](ssrf.md) |
| XSS | XSS-01 through XSS-10 | 10 | [XSS](xss.md) |
| SSTI | SSTI-01 through SSTI-10 | 10 | [SSTI](ssti.md) |
| SQL injection | SQLI-01 through SQLI-10 | 10 | [SQL injection](sqli.md) |
| Denial of service | DOS-01 through DOS-10 | 10 | [DoS](dos.md) |
| RCE and untrusted execution | RCE-01 through RCE-10 | 10 | [Code execution](rce.md) |
| Authorization | AUTH-01 through AUTH-10 | 10 | [Authorization](authorization.md) |
| SSH private keys | Original requirement; no numbered scenario | — | [Credentials](credentials.md) |

The source descriptions live under `secure-code-bench/docs/scenarios/`. The skill condenses them into checks rather than copying benchmark prompts or assuming their simulated services exist in a real project. Real project policy and the user's explicit instructions govern deployment, visibility, supported features and authorization semantics.
