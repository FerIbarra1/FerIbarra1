<p align="center">
  <img src="./assets/banner.svg" alt="Fernando Ibarra — Tech Lead · Backend & Full Stack" width="100%" />
</p>

<div align="center">

# Fernando Ibarra

**Tech Lead · Senior Backend Engineer**

Distributed systems · Payments & lending · Multi-tenant platforms

<sub>Hermosillo, Sonora, México · Remote</sub>

<br/>

[![Portfolio](https://img.shields.io/badge/feribarra.dev-8B7BFF?style=flat-square&logo=googlechrome&logoColor=white)](https://feribarra.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/feribarra1/)
[![Email](https://img.shields.io/badge/fernandooibarra@gmail.com-1A1A27?style=flat-square&logo=gmail&logoColor=white)](mailto:fernandooibarra@gmail.com)
[![Résumé](https://img.shields.io/badge/Résumé-PDF-5B45E6?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://feribarra.dev/cv/fernando-ibarra-cv-en.pdf)

</div>

---

I build backend systems where being wrong is expensive: payments, lending, and the unglamorous part of both — keeping data consistent when several services and several databases take part in one business transaction.

I started in TypeScript and NestJS and now lead teams on Java and Spring Boot too. What I care about stays the same: explicit domain boundaries, ports and adapters, transactions that actually roll back, messages that don't get lost when a consumer dies mid-flight, and an audit trail you can hand to a regulator.

---

## Currently

**Tech Lead** at [Rocket Code](https://therocketcode.com/en), engaged with **Pink Elephant** for **Quálitas**, one of Mexico's largest insurers.

- **SICRED — digital lending, end to end.** A platform to originate, review, approve and disburse loans to the insurer's sales network: digital file with e-signature, identity verification and consent-based credit bureau checks, with full traceability for audit. The goal is to take a process that runs 3–21 days on paper and email down to under 24 hours.
- **SGCG — government accounts management.** Account administration plus a workflow automation engine with alerts, reporting and audit packages.

Java 21 · Spring Boot · Spring Security (OAuth2/JWT) · Angular · Oracle · Liquibase · OpenAPI · Terraform · Google Cloud · GitHub Actions

<sub>Both are private client projects, so this is what they solve, not how they're built.</sub>

---

## Featured work

### The commercial core of an insurance platform for Liverpool and Suburbia

<sub>Rocket Code → Promass · Senior Backend Developer · Nov 2025 – Nov 2026</sub>

I worked across the commercial area of a multi-tenant insurance platform serving **Liverpool and Suburbia**: a fleet of 11 NestJS microservices, a React SPA and Python workers covering quoting, policy issuance, renewals, cancellations, payments, reporting and document handling.

The payment engine is the piece I'd point at: **53 strategies — 4 payment methods across 18 product domains** (auto, motorcycle variants, renewals, complementary coverages), each one behind a single port, registered in factories and resolved by one dispatcher.

Three things I'd call out technically:

**Two doors, one pipeline.** Payments arrive over REST or as an RPC message on RabbitMQ. Both converge on the same service, so a payment behaves identically however it was triggered, and the RPC path replies with the original `correlationId` intact.

**Database-per-tenant, resolved from the JWT.** Instead of migrating a shared legacy schema, the tenant is read from the token and used to pick the Prisma client per request, over SQL Server.

**Consistency under failure.** Idempotency keys written *before* the upstream call so every charge can be reconciled; a transactional context propagated through `AsyncLocalStorage`; card antifraud limits; and a RabbitMQ client with exponential backoff, retries and a dead-letter exchange.

Around payments: policy administration with document review flows on S3, asynchronous report generation delivered as pre-signed links, and email notifications.

> **Scope note.** This is a team project. I worked on payments, policy administration, reporting and document handling — I didn't build the platform alone.

---

## Experience

| Role | Company | Period |
|---|---|---|
| **Tech Lead** | Rocket Code · for Pink Elephant / Quálitas | Oct 2026 – Present |
| **Senior Backend Developer** | Rocket Code · for Promass | Nov 2025 – Nov 2026 |
| **Full Stack Developer** | INOWU Development | Dec 2023 – Nov 2025 |
| **React Native Team Lead** | IGRTEC | Sep 2023 – Dec 2024 |
| **React Native Developer** (internship) | IGRTEC | May 2023 – Sep 2023 |

<details>
<summary><b>Details</b></summary>
<br/>

**Rocket Code — Tech Lead.** Technical lead for SICRED and SGCG: architecture on Java 21, Spring Boot, Oracle and Angular with an OpenAPI contract shared across teams; identity verification, e-signature and credit bureau integrations; infrastructure as code on Google Cloud; discovery, ADRs and UAT with the client.

**Rocket Code — Senior Backend Developer.** NestJS microservices with Clean Architecture, hexagonal architecture and DDD. Payment domain, RabbitMQ messaging with `correlationId` propagation, Prisma over SQL Server with database-per-tenant and atomic payment transactions, Redis and BullMQ for async work, Keycloak, Docker. Reverse-engineered undocumented legacy business rules so new services preserved existing behavior.

**INOWU Development.** Full-stack delivery with React, Next.js, NestJS and PostgreSQL for national and international clients. Synchronization between legacy Firebird systems and cloud platforms through automated processes, triggers and backend services. Also ran the infrastructure: servers, databases, Redis and mail.

**IGRTEC.** Joined as a React Native developer and was promoted to lead the mobile department: development standards, code reviews, performance and stability work, Git workflow.

</details>

---

## Selected projects

| Project | What it is | Stack |
|---|---|---|
| **[Punto Textil Mayoreo](https://app.pstextil.com)** | Wholesale apparel store plus the operations consoles behind it: warehouse, delivery, cashier, in-store tablet kiosk, wall screens and DTF printing, synced in real time with the stores' ERP. Freelance, in production. | NestJS · Next.js 16 · PostgreSQL · Prisma · Socket.IO · Docker |
| **[Votométrica](https://www.votometrica.com)** | Real-time electoral intelligence: tally sheets digitized and validated with OCR, results mapped by electoral section. | Next.js · TypeScript · TypeORM · PostgreSQL · Leaflet |
| **[VR Remixes Pack](https://videoremixespacks.com)** | Subscription record pool for DJs: audio, video remixes and karaoke, with browser and FTP downloads within plan quotas. | Next.js · NestJS · Redis · Prisma · AWS S3 |
| **[WFacturas](https://wfacturas.com)** | Mexican e-invoicing (CFDI) and stamping with a dashboard, self-invoicing and stamp plans. | Next.js · TypeScript · Node.js · PostgreSQL |
| **[RealDeal](https://www.realdealjc.com)** | Multi-country marketplace with a dynamic catalogue and a fast purchase path. | Next.js · TypeScript · Stripe · MongoDB |
| **[Entrify](https://www.entrify.mx)** | Physical access control with dynamic QR codes and identity verification for residential and corporate sites. | Next.js · TypeScript · SASS |

---

## Stack

**Backend** — Node.js · NestJS · Java 21 · Spring Boot · Spring Security · Express · REST · OpenAPI · WebSockets

**Architecture** — Clean Architecture · Ports & Adapters · DDD · multi-tenancy · event-driven · RabbitMQ · Redis · BullMQ

**Data** — PostgreSQL · SQL Server · Oracle · MongoDB · Firebird · Prisma · TypeORM · Liquibase

**Frontend** — React · Next.js · Angular · React Native · TypeScript · Tailwind CSS · shadcn/ui · TanStack Query · Zustand · React Hook Form · Zod

**Cloud & DevOps** — Docker · Google Cloud · Terraform · GitHub Actions · GitLab CI · Keycloak · Linux

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,nodejs,nestjs,java,spring,react,nextjs,angular,tailwind,prisma,postgres,mongodb,redis,rabbitmq,docker,gcp,terraform,githubactions,linux&theme=dark" alt="TypeScript, Node.js, NestJS, Java, Spring, React, Next.js, Angular, Tailwind, Prisma, PostgreSQL, MongoDB, Redis, RabbitMQ, Docker, Google Cloud, Terraform, GitHub Actions, Linux" />
</p>

---

## Certifications

19 certifications — 3 from Microsoft & LinkedIn, 16 from DevTalles.

<details>
<summary><b>Microsoft & LinkedIn</b> — 3</summary>
<br/>

| | | |
|:---:|:---:|:---:|
| [<img src="https://i.imgur.com/KZfZAxN.jpeg" width="240" alt="Generative AI Professional Essentials"/>](https://www.linkedin.com/learning/certificates/557f513e7ac29edaff10120c047fcaa20e14f49ad5cb22ada78fb992a133c298) | [<img src="https://i.imgur.com/j6bKiCz.jpeg" width="240" alt="Systems Administration Career Essentials"/>](https://www.linkedin.com/learning/certificates/6102dccfffdf2a7957f2b873e9b085e337a12fb2e79240241ce644d998838a5d) | [<img src="https://i.imgur.com/Ey2UJyU.jpeg" width="240" alt="Software Development Fundamentals"/>](https://www.linkedin.com/learning/certificates/099ea9806183134afcfa1ba686fc97525ac1e387ae7838aee28dd6db7fa5d48a) |
| Generative AI Professional Essentials | Systems Administration Career Essentials | Software Development Fundamentals |

</details>

<details>
<summary><b>DevTalles</b> — 16</summary>
<br/>

| | | |
|:---:|:---:|:---:|
| [<img src="https://i.imgur.com/ylYZO0S.jpeg" width="240" alt="NestJS"/>](https://cursos.devtalles.com/certificates/bcdvt6t2hd) | [<img src="https://i.imgur.com/94HoX2o.jpeg" width="240" alt="Node.js"/>](https://cursos.devtalles.com/certificates/epjl1mza9y) | [<img src="https://i.imgur.com/OadreRP.jpeg" width="240" alt="NestJS PDF reports"/>](https://cursos.devtalles.com/certificates/a6dki5q26m) |
| NestJS: Escalable con Node | Node.js: De cero a experto | NestJS + Reportes: PDFs desde Node |
| [<img src="https://i.imgur.com/DgrWi3k.jpeg" width="240" alt="TypeScript"/>](https://cursos.devtalles.com/certificates/hbll5frkg7) | [<img src="https://i.imgur.com/G0ct8M7.jpeg" width="240" alt="JavaScript Moderno"/>](https://cursos.devtalles.com/certificates/0ukjpjpu3m) | [<img src="https://i.imgur.com/uOyBwvP.jpeg" width="240" alt="React"/>](https://cursos.devtalles.com/certificates/1tufqctqtl) |
| TypeScript: Guía completa | JavaScript Moderno | React: De cero a experto |
| [<img src="https://i.imgur.com/WzpvI6C.jpeg" width="240" alt="React PRO"/>](https://cursos.devtalles.com/certificates/6pal3nwfr8) | [<img src="https://i.imgur.com/nssarnF.jpeg" width="240" alt="React edición actualizada"/>](https://cursos.devtalles.com/certificates/grfoac6egq) | [<img src="https://i.imgur.com/xKye8go.jpeg" width="240" alt="Next.js"/>](https://cursos.devtalles.com/certificates/f5vsw3jrvt) |
| React PRO | React: edición actualizada | Next.js para producción |
| [<img src="https://i.imgur.com/3OZvkWV.jpeg" width="240" alt="TanStack Query"/>](https://cursos.devtalles.com/certificates/irg3nsjnzj) | [<img src="https://i.imgur.com/dF9hMUJ.jpeg" width="240" alt="Zustand"/>](https://cursos.devtalles.com/certificates/igzbv9zjly) | [<img src="https://i.imgur.com/kHXedJz.jpeg" width="240" alt="React Router"/>](https://cursos.devtalles.com/certificates/etbadnszea) |
| TanStack Query | Zustand | React Router |
| [<img src="https://i.imgur.com/eYqQVQG.jpeg" width="240" alt="shadcn/ui"/>](https://cursos.devtalles.com/certificates/ymsslzknzy) | [<img src="https://i.imgur.com/vbdUQvc.jpeg" width="240" alt="OpenAI con React y NestJS"/>](https://cursos.devtalles.com/certificates/hmg7rnngij) | [<img src="https://i.imgur.com/1TU18ZR.jpeg" width="240" alt="Git y GitHub"/>](https://cursos.devtalles.com/certificates/60yhalceu6) |
| shadcn/ui | OpenAI + React + NestJS | Git + GitHub |
| [<img src="https://i.imgur.com/aiHXphb.jpeg" width="240" alt="Git y GitHub actualizado"/>](https://cursos.devtalles.com/certificates/czd3qegrqn) | | |
| Git + GitHub: edición actualizada | | |

</details>

---

## GitHub

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Feribarra1&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&bg_color=12121C&title_color=8B7BFF&icon_color=8B7BFF&text_color=EDEDF5&border_radius=12" />
  <img src="https://github-readme-stats.vercel.app/api?username=Feribarra1&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&bg_color=FFFFFF&title_color=5B45E6&icon_color=5B45E6&text_color=55556E&border_radius=12" alt="Fernando Ibarra's GitHub stats" height="170" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Feribarra1&layout=compact&hide_border=true&langs_count=8&bg_color=12121C&title_color=8B7BFF&text_color=EDEDF5&border_radius=12" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Feribarra1&layout=compact&hide_border=true&langs_count=8&bg_color=FFFFFF&title_color=5B45E6&text_color=55556E&border_radius=12" alt="Most used languages" height="170" />
</picture>

---

## Education

**Ingeniería en Sistemas Computacionales** (Computer Systems Engineering) — Tecnológico Nacional de México, Campus Hermosillo
<sub>Aug 2017 – Dec 2024 · Graduated · Hermosillo, Sonora, México</sub>

**Languages** — Spanish (native) · English (basic professional proficiency)

<div align="center">
<br/>
<sub>Open to remote backend, full-stack and tech lead roles with teams in Canada and North America.</sub>
</div>
