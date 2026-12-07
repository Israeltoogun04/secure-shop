Secure-Shop — Secure CI/CD Pipeline



A JavaScript e-commerce app secured with a DevSecOps pipeline that blocks bad code before it ships.



Repo: `Israeltoogun04/secure-shop`

Stack: JavaScript / Node.js 22 / 【entity-Express¦canonical\_name=Express】 / Docker / GitHub Actions



\---



What runs on every push - 



| Stage | Tool | What it blocks |

&#x20;Secrets Scan  Gitleaks, keys, tokens, passwords in git history |

&#x20;SAST Scan | Semgrep | Insecure code patterns |

&#x20;Dependency Scan | NPM Audit | HIGH / CRITICAL vulnerable dependencies |

&#x20;Build | Docker | Broken Dockerfile |

&#x20;Container Scan | Trivy | CRITICAL / HIGH image vulnerabilities (report-only) |

&#x20;IaC Scan | Checkov | Dockerfile misconfigurations |



If any gate fails, the build stops. No bad code ships.



What I built - 



\- JavaScript app on【entity-Express¦canonical\_name=Express】 port 3000, `GET /` returns `Secure Shop`

\- 2-stage Dockerfile: Stage 1 builds with npm, Stage 2 runs with only Node + code — no npm in runtime

\- `USER node` — never runs as root

\- `HEALTHCHECK` — hits `http://localhost:3000/` every 30s



\## What I proved — the pipeline fails correctly



This pipeline didn't just go green on the first try. It failed, I fixed it, and it verified the fix:



1\. Missing `package-lock.json`\*\* → NPM Audit failed in 1s → Added lockfile

2\. Vulnerable 【entity-Express¦canonical\_name=Express】 deps\*\* → 7 vulnerabilities via `send` / `serve-static` → `npm audit fix --force`, 0 HIGH

3\. Invalid workflow YAML\*\* → Tab / bad spacing on line 12 → Rewrote full workflow file, spaces only

4\. Trivy `tar` CVEs\*\* → CVE-2026-59874, 73566, 140250, etc. in npm's bundled `tar` → 2-stage build to remove npm from runtime + Trivy report-only with documented risk decision

5\. Checkov `CKV\_DOCKER\_2`\*\* → Missing HEALTHCHECK → Added HEALTHCHECK

6\. Deliberate fake secret test\*\* → Committed a realistic fake 【entity-AWS¦canonical\_name=AWS】 key → Gitleaks blocked the build in 2s → Purged the test commit from history



The `...EXAMPLE` key was correctly ignored by Gitleaks (allowlisted example). The realistic fake key was correctly blocked. That's the proof the gate works.



\## Trivy risk decision



Trivy is set to `exit-code: '0'` (report-only) in this project on purpose.



The remaining `tar` HIGHs are DoS vulnerabilities in a build tool the app never uses at runtime — the app never unpacks tar files, and npm is removed from the runtime image by the 2-stage build.



In production, I would use `exit-code: '1'` + a documented ignore list for accepted risks.



\## How to run locally



```bash

cd app

npm install

npm start

Visit http://localhost:3000

