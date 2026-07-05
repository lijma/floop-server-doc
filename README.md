# floop Server

floop connects your AI development workflow to real user feedback.

[![Docker Image](https://img.shields.io/badge/Docker%20Hub-marvintalk%2Ffloop-2496ed?logo=docker&logoColor=white)](https://hub.docker.com/r/marvintalk/floop)
[![Public Site](https://img.shields.io/badge/Public%20Site-floop--server.vercel.app-111827)](https://floop-server.vercel.app)
[![Enterprise License](https://img.shields.io/badge/Enterprise%20License-contact%20marvincs2005%40hotmail.com-0f766e)](mailto:marvincs2005@hotmail.com)

Upload any HTML prototype, share a link, and collect inline comments — right on the live UI. No extra tools, no vendor lock-in.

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
  Start[What do you need?] --> Upload[Upload & review HTML prototypes]
  Start --> Feedback[Get structured feedback fast]
  Start --> Control[Need data and infra control]
  Upload --> SaaS[Use floop Server SaaS]
  Upload --> SelfHost[Self-host floop Server]
  Feedback --> SaaS
  Control --> SelfHost
  Control --> Enterprise[Request Enterprise license]
```

## How to Upload

floop Server accepts any HTML prototype. Choose the upload path that fits your workflow:

### Use Case 1: AI-Generated Prototypes (fdesign)

Build with [fdesign](https://github.com/lijma/fdesign) — the AI-native prototype toolkit with design tokens, components, and journey checks. fdesign's agent skill automatically creates version containers and uploads via [floop-client](https://github.com/lijma/floop-client).

```text
fdesign build → floop-client upload → floop Server review
```

### Use Case 2: AI-Generated Decks (fppt)

Build presentations with [fppt](https://github.com/lijma/fppt) — the AI-native deck toolkit with MECE outlines, themes, and authored presentation UI. fppt's agent skill packages decks and uploads via floop-client.

```text
fppt build → floop-client upload → floop Server review
```

### Use Case 3: Manual Upload

Don't use fdesign or fppt? No problem. Upload any HTML prototype directly through the floop Server web UI or API:

- **Web UI**: Create a project, drag-and-drop your HTML files, and share the review link.
- **API**: Use the REST API to script uploads from any build pipeline — CI/CD, custom scripts, or other AI tools.

```text
Any HTML prototype → floop Server upload → share link → collect feedback
```

> **floop-client** is the CLI bridge for automated uploads. It's bundled with fdesign and fppt agent skills, but floop Server itself is artifact-agnostic — it reviews whatever HTML you give it.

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
- Enterprise license: [marvincs2005@hotmail.com](mailto:marvincs2005@hotmail.com)

### Ecosystem

- Prototype toolkit: [fdesign](https://github.com/lijma/fdesign)
- Deck toolkit: [fppt](https://github.com/lijma/fppt)
- Review-loop CLI: [floop-client](https://github.com/lijma/floop-client)
