# Portfolio — Jorge Barragán

Senior Full Stack Developer · Technical Leadership · Java · Spring Boot · Vue · TypeScript · Google Cloud

🌐 **Live site: https://jorgebarragan020.github.io/portfolio/**

This repository collects **case studies** of systems I have built or helped build: the problem, the architecture,
the key decisions and the results. Client source code is private and is not published here; diagrams and
descriptions are simplified and contain no confidential data.

| Project | What it is | Stack | My role |
|---|---|---|---|
| [Docum (SGDEA)](case-studies/docum-sgdea.md) | Enterprise document & records management for a large insurance company | Java · Spring Boot · Vue 3 · TypeScript · GKE · PostgreSQL · Redis | Senior Full Stack Developer, PR approver, AppSec lead tasks |
| [ACTIA](case-studies/actia.md) | Desktop app that turns meeting recordings into formal minutes (.docx) | Electron · React · TypeScript · Python · whisper.cpp · FFmpeg | Design and full development |
| [InvitaPro](case-studies/invitapro.md) | Desktop app to organize WhatsApp event invitations from an Excel guest list | Python · Tkinter · openpyxl · Cloudflare Workers · D1 · KV · GitHub Actions | Design and full development |

## Engineering principles I apply

- **Architecture that can be verified.** Rules such as "caching goes through this port" are enforced by ArchUnit
  tests, not by code review alone.
- **Exactly-once in distributed systems.** Scheduled work runs from an external scheduler or behind a distributed
  lock, never once per replica.
- **Security by default.** Allowlist CORS, Content Security Policy, an authorization matrix covered by tests and
  dependency CVE remediation as part of the normal release flow.
- **Privacy first.** Process data locally whenever possible and make it explicit what leaves the machine.
- **Small, traceable releases.** Promotion branches, per-PR changelogs and approvals from DEV to PROD.

## Contact

[LinkedIn](https://www.linkedin.com/in/jorgebarraganbarreto/) · [GitHub profile](https://github.com/jorgebarragan020)
