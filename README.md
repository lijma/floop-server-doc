# floop Server

floop connects your AI development workflow to real user feedback.

[![Docker Image](https://img.shields.io/badge/Docker%20Hub-marvintalk%2Ffloop-2496ed?logo=docker&logoColor=white)](https://hub.docker.com/r/marvintalk/floop)
[![Public Site](https://img.shields.io/badge/Public%20Site-floop--server.vercel.app-111827)](https://floop-server.vercel.app)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-agent--skill--floop-7c3aed)](https://github.com/lijma/agent-skill-floop)
[![Enterprise License](https://img.shields.io/badge/Enterprise%20License-contact%20marvincs2005%40hotmail.com-0f766e)](mailto:marvincs2005@hotmail.com)

Build with the [floop Agent Skill](https://github.com/lijma/agent-skill-floop), distribute prototypes as shareable links, and collect inline comments: no extra tools, no vendor lock-in.

floop Server is the review and feedback layer for teams that upload HTML prototypes, share review links, collect browser-native comments, and close the feedback loop before implementation moves forward.

This repository is the public landing and feedback space for floop Server. Use issues for product feedback, deployment questions, and scenario requests.

## Why Teams Use It

| User pain | floop Server response |
|---|---|
| Feedback is scattered across screenshots, chat, docs, and meetings. | Keep comments on the live prototype. |
| Reviewers talk about different prototype versions. | Attach feedback to a specific project, version, and page. |
| External stakeholders need a low-friction review link. | Share browser-based preview links without forcing internal tooling. |
| AI-generated UI prototypes need fast human review. | Upload generated builds and collect actionable feedback before the next iteration. |
| Enterprise teams need control over assets and feedback data. | Run with your own database, object storage, auth, and infrastructure boundary. |

## Review Loop

```mermaid
flowchart LR
  A[Upload prototype build] --> B[Share review link]
  B --> C[Review live UI in browser]
  C --> D[Comment on page, region, or element]
  D --> E[Triage with status, priority, assignee, due date]
  E --> F[Resolve feedback or upload next version]
  F --> B
  D --> G[Feedback stays tied to version and page]
```

## Deployment Shape

```mermaid
flowchart TB
  Reviewers[Designers, PMs, engineers, QA, clients] --> Browser[Shared review link]
  Browser --> App[floop Server app]
  App --> Image[Docker Hub image]
  App --> DB[(PostgreSQL)]
  App --> Store[(S3-compatible storage)]
  App --> Auth[Admin, users, SSO/OIDC]
  App --> API[API keys and upload workflows]
```

## Core Capabilities

| Area | Capabilities |
|---|---|
| Prototype review | Projects, versions, upload flow, share links, browser previews |
| Feedback | Point, region, page, and element-level comments with replies |
| Workflow | Status, priority, assignee, due date, labels, and resolution tracking |
| Administration | Users, projects, versions, usage, audit-oriented controls |
| Automation | API keys for scripted upload and review workflows |
| Self-hosting | Docker image, PostgreSQL, S3-compatible storage |
| Enterprise | SSO/OIDC, team collaboration, governance, production support |

## Docker Hub Quick Start

The published image is `marvintalk/floop:latest`.

Run it with an existing PostgreSQL database and an existing S3-compatible bucket:

```bash
docker run -d \
  --name floop \
  -p 3000:3000 \
  -e DATABASE_URL="postgres://user:password@your-db-host:5432/floop" \
  -e JWT_SECRET="your-random-secret-at-least-32-chars" \
  -e INITIAL_ADMIN_USERNAME="admin" \
  -e INITIAL_ADMIN_PASSWORD="your-strong-password" \
  -e S3_BUCKET="your-bucket" \
  -e S3_REGION="us-east-1" \
  -e S3_ACCESS_KEY_ID="your-key" \
  -e S3_SECRET_ACCESS_KEY="your-secret" \
  marvintalk/floop:latest
```

For Cloudflare R2, MinIO, or another non-AWS S3-compatible provider, add:

```bash
  -e S3_ENDPOINT="https://your-endpoint" \
  -e S3_FORCE_PATH_STYLE="true"
```

Open `http://localhost:3000` and sign in with `INITIAL_ADMIN_USERNAME` and `INITIAL_ADMIN_PASSWORD`.

Stop the container:

```bash
docker rm -f floop
```

Production note: the runtime image starts the application. Prepare the database schema and storage bucket as part of your deployment process before rolling out a new container version.

## Required Configuration

| Variable | Required | Purpose |
|---|---:|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `JWT_SECRET` | Yes | Session token signing secret |
| `INITIAL_ADMIN_USERNAME` | No | Initial admin username, defaults to `admin` |
| `INITIAL_ADMIN_PASSWORD` | Yes | Initial admin password |
| `S3_BUCKET` | Yes | Prototype asset bucket |
| `S3_REGION` | Yes | Storage region |
| `S3_ACCESS_KEY_ID` | Yes | Storage access key |
| `S3_SECRET_ACCESS_KEY` | Yes | Storage secret key |
| `S3_ENDPOINT` | For non-AWS storage | Custom S3-compatible endpoint |
| `S3_FORCE_PATH_STYLE` | For MinIO/path-style storage | Set to `true` when required by provider |
| `APP_URL` | Recommended | Public application URL |
| `FLOOP_LICENSE_KEY` | Enterprise | Enterprise license key |

Optional production integrations:

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_CLOUDFLARE_TURNSTILE_SITE_KEY` | Turnstile site key for login and signup protection |
| `CLOUDFLARE_TURNSTILE_SECRET_KEY` | Turnstile server-side verification key |
| `RESEND_API_KEY` | Outbound auth email provider |
| `EMAIL_FROM` | Sender identity for auth emails |

## Choose The Right Path

```mermaid
flowchart TD
  Start[What do you need?] --> Prototype[Build enterprise-grade prototypes]
  Start --> Feedback[Get feedback quickly]
  Start --> Control[Need data and infra control]
  Prototype --> Skill[Use agent-skill-floop]
  Skill --> Upload[Upload prototype builds]
  Upload --> Review[Review in floop Server]
  Feedback --> SaaS[Use floop Server SaaS]
  Control --> SelfHost[Self-host floop Server]
  Control --> Enterprise[Request Enterprise license]
```

## Companion Project: agent-skill-floop

[agent-skill-floop](https://github.com/lijma/agent-skill-floop) complements floop Server.

| Need | Use |
|---|---|
| Generate enterprise-grade HTML prototypes with an AI coding agent | `agent-skill-floop` |
| Share generated prototypes and collect structured feedback | floop Server |
| Move from prototype iteration to review workflow | Use both together |

Typical workflow:

```mermaid
flowchart LR
  Idea[Product idea or requirement] --> Skill[agent-skill-floop]
  Skill --> Prototype[Enterprise-grade HTML prototype]
  Prototype --> Upload[Upload to floop Server]
  Upload --> Review[Share link and collect feedback]
  Review --> Iterate[Revise prototype or implementation]
  Iterate --> Skill
```

Use `agent-skill-floop` when the main problem is producing a high-quality prototype. Use floop Server when the main problem is getting feedback, managing review state, and keeping prototype assets under control.

## Supported Scenarios

| Scenario | Best fit |
|---|---|
| AI-generated UI review | Human review before the next agent iteration |
| Design QA | Responsive, interaction, layout, and copy checks in a real browser |
| Client review | Low-friction external review link |
| Product and engineering review | Shared triage across PM, design, frontend, QA, and leadership |
| Enterprise self-hosting | Prototype assets and feedback remain in your infrastructure |
| Prototype version history | Feedback stays connected to the version that produced it |

## Enterprise License

For Enterprise licensing, private deployment, SSO/OIDC, governance, or production support, contact:

```text
marvincs2005@hotmail.com
```

Include the useful facts up front:

- Team or company name.
- Expected number of users and reviewers.
- Deployment model: Docker, Vercel, Kubernetes, private cloud, or other.
- Database and object storage providers.
- Security requirements: SSO, audit logs, private network, compliance review.
- Evaluation or procurement timeline.

## Feedback Requests

Open an issue when you want to discuss:

- Review workflow pain points.
- Self-hosting requirements.
- Enterprise security requirements.
- Prototype upload and preview needs.
- Pricing, licensing, and trial questions.
- Bugs or missing documentation.

## Links

- Public site: [https://floop-server.vercel.app](https://floop-server.vercel.app)
- Docker Hub: [marvintalk/floop](https://hub.docker.com/r/marvintalk/floop)
- Companion prototype skill: [agent-skill-floop](https://github.com/lijma/agent-skill-floop)
- Enterprise license: [marvincs2005@hotmail.com](mailto:marvincs2005@hotmail.com)
