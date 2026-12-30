# Hi, I'm Dinis Correia

**Computer Science Engineering student at ISEP | IT Infrastructure Coordinator at NEI ISEP | Software Developer**

I'm a Computer Science Engineering student with hands-on experience building and maintaining real-world software. My main interests are full-stack and backend development, software architecture, reliability, security, and infrastructure.

At **NEI ISEP**, I coordinate a 22-member IT infrastructure department and contribute to student-facing software platforms serving **1,000+ users**. As a freelance web developer, I've delivered **15+ websites** for small-business clients. I'm currently seeking a curricular software engineering internship.

[CV (PDF)](resume.pdf) · [LinkedIn](https://www.linkedin.com/in/dinisjcorreia) · [Email](mailto:dinisjcorreia@icloud.com)

## Selected projects

The projects below include collaborative work. The descriptions identify my own technical contributions, with links to representative merged pull requests where available.

### [FallStack](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-website) — NEI ISEP

Technology careers event platform supporting attendance, student profiles and interaction with participating companies. The event had approximately **200 attendees**.

- Implemented QR-based attendance tracking and Excel/CSV exports.
- Reduced the configured Prisma connection limit from 13 to 3 per web process and load-tested staging with up to 200 virtual users, identifying infrastructure bottlenecks.

**Stack:** Next.js, TypeScript, PostgreSQL, Prisma, Docker.

**Selected contributions:** [Attendance exports](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-website/pull/581) · [Connection pooling](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-website/pull/532) · [Staging load-testing and diagnosis](https://github.com/Nucleo-Estudantes-Informatica-ISEP/fallstack-website/pull/610)

### [AntiRecurso](https://github.com/Nucleo-Estudantes-Informatica-ISEP/antirecurso) — NEI ISEP

Exam-preparation platform that helps students access study resources and practise exams.

- Implemented authenticated PDF transfer workflows for private study resources.
- Developed transactional, idempotent exam grading with persistent attempt recovery, preventing duplicate scores when requests are retried.

**Stack:** Next.js, AdonisJS, TypeScript, PostgreSQL.

**Selected contributions:** [Authenticated PDF workflows](https://github.com/Nucleo-Estudantes-Informatica-ISEP/antirecurso/pull/186) · [Idempotent grading and attempt recovery](https://github.com/Nucleo-Estudantes-Informatica-ISEP/antirecurso-api-adonis/pull/158) · [API repository](https://github.com/Nucleo-Estudantes-Informatica-ISEP/antirecurso-api-adonis)

### [Unclassed](https://github.com/Nucleo-Estudantes-Informatica-ISEP/unclassed) — NEI ISEP

Student platform that facilitates class swaps and matching.

- Refactored matching-statistics dashboards into Next.js Server Components, replacing browser API polling for those statistics.
- Integrated self-hosted GlitchTip, adding privacy-conscious error reporting, correlated request and job logs, and alerts.

**Stack:** Next.js, TypeScript, MongoDB, GlitchTip, Docker.

**Selected contributions:** [Server-rendered dashboards](https://github.com/Nucleo-Estudantes-Informatica-ISEP/unclassed/pull/213) · [Monitoring integration](https://github.com/Nucleo-Estudantes-Informatica-ISEP/unclassed/pull/224)

### [AuthNEI](https://github.com/Nucleo-Estudantes-Informatica-ISEP/authnei) — NEI ISEP

Shared identity and authentication service for the NEI software ecosystem.

- Hardened the identity infrastructure through privilege separation, database isolation and security validation.
- Implemented cross-application logout for AntiRecurso and Unclassed, and verified token refresh, revocation and recovery in isolated tests.

**Stack:** ZITADEL, OIDC, Auth.js, Docker.

**Selected contributions:** [Infrastructure hardening](https://github.com/Nucleo-Estudantes-Informatica-ISEP/authnei/pull/78) · [AntiRecurso session lifecycle](https://github.com/Nucleo-Estudantes-Informatica-ISEP/antirecurso/pull/289) · [Unclassed session lifecycle](https://github.com/Nucleo-Estudantes-Informatica-ISEP/unclassed/pull/304)

### LaPrizza — ISEP academic project

Collaborative restaurant management system covering products, allergens and inventory.

- Developed REST API endpoints for product categories, allergens and inventory adjustments.
- Co-designed the OpenAPI contract and added integration tests for concurrent stock updates.

**Stack:** TypeScript, Express, React, Prisma, PostgreSQL.

## Personal projects

- **[Git FTP Desktop](https://github.com/dinisjcorreia/git-ftp-desktopapp)** — Cross-platform desktop interface for Git-based FTP deployments, with operating-system credential storage, execution logs and automated release packaging for Windows, macOS and Linux. Built with Rust, Tauri, React and TypeScript.
- **[Mealwise](https://github.com/dinisjcorreia/mealwise)** — Photo-first meal and water tracking PWA with AI-powered meal analysis, Supabase and Cloudflare Pages Functions. Built with React, TypeScript and Gemini.
- **[Breathscape VR](https://github.com/dinisjcorreia/BreathscapeVR)** — VR application developed as my final vocational project, bringing together guided breathing exercises, Unity and a PHP/MySQL backend.

## Technical toolkit

- **Languages:** Java, C, C#, JavaScript, TypeScript, Rust, PHP, SQL
- **Frameworks and runtimes:** React, Next.js, Node.js, Express.js, AdonisJS, Unity, Tauri
- **Web:** HTML, CSS, Tailwind CSS, REST APIs, OpenAPI
- **Databases:** PostgreSQL, MySQL, MongoDB, Prisma, Supabase
- **Infrastructure and engineering:** Docker, Git, GitHub Actions, OIDC, Jira, automated testing and monitoring

## Education, experience and achievements

- **Bachelor's degree in Computer Science Engineering** — Instituto Superior de Engenharia do Porto (ISEP), 2024–expected 2027
- **IT Infrastructure Department Coordinator** — NEI ISEP, June 2026–present; previously a department member and co-coordinator
- **Freelance Web Developer** — since April 2024
- **VR Development Intern** — Psychosocial Rehabilitation Laboratory (LabRP), 2023–2024
- **Computer and Multimedia Technologies Technician, QNQ Level 4** — Colégio de Gaia, 2021–2024
- **1st place, CodeSpring Hackathon** — ISEP, April 2024
- **Network Technician Career Path** — Cisco, February 2026 · [Career Path (PDF)](NetworkTechnicianCareerPath.pdf) · [Certificate (PDF)](Network_Technician_Career_Path_certificate.pdf)

I'm interested in contributing to software engineering teams where I can solve practical problems, learn through code review, and deepen my experience in building reliable applications.

[Get in touch](mailto:dinisjcorreia@icloud.com) · [LinkedIn](https://www.linkedin.com/in/dinisjcorreia)
