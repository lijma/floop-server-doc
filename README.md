# Floop Server

**Connect real user feedback to your AI coding workflow.** Review an HTML build or a live website in the browser. Add Floop SDK to your app so users can point to a problem and testers can send exception reports. Each report stays with the version that produced it.

[Start a hosted project](https://floop-server.vercel.app) · [Run with Docker](#docker-hub-quick-start) · [Install the CLI](https://github.com/lijma/floop-client#quickstart) · [Try the SDK](https://github.com/lijma/floop-sdk#try-the-demo)

This repository is the public guide and [issue tracker](https://github.com/lijma/floop-server-doc/issues) for Floop Server.

## Choose a feedback workflow

| What you have | What the reviewer does | Setup |
| --- | --- | --- |
| HTML prototype, exported slide deck or static site | Open a review link and comment on the page, a region or an element | Upload the HTML and assets. No SDK required. |
| Deployed website | Review the live site at different viewport sizes and mark a location | Register an HTTPS URL. No SDK required. |
| Web or Flutter app | Select an element, registered widget or region in the app. Consenting testers can also report errors. | Add [Floop SDK](https://github.com/lijma/floop-sdk) and a version-specific submission key. |

## Start a browser review

No build handy? Try the [first review challenge](examples/first-review/README.md) with a downloadable fictional booking prototype and a concrete feedback task.

1. Sign in to [Floop SaaS](https://floop-server.vercel.app) and create a project.
2. Add a version. Choose static files for a reproducible build or an HTTPS URL for a running site.
3. Open the owner preview. Choose **Share** to create or copy a project review link.
4. Ask a reviewer to select **Add comment**, mark a location and describe what they expected.

An existing project share link follows the newest ready version. Reviewers can switch versions while earlier comments stay attached to their original version. Uploading a build returns an owner `previewUrl`. It does not create a share link.

A live URL can change independently of Floop. Use a deployment-specific URL to preserve what reviewers saw. If the site blocks embedding, open it in a new tab. Cross-origin pages restrict direct element inspection. For in-app element selection, integrate the SDK.

Already building with [fdesign](https://github.com/lijma/fdesign) or [fppt](https://github.com/lijma/fppt)? Publish the generated HTML through [Floop CLI](https://github.com/lijma/floop-client#publish-a-version). The same workflow works with your own build pipeline.

## Collect reports inside an app

Imagine a boarding pass app. A traveler taps **Gate B12** and asks for a stronger boarding indicator. During testing, a seat change times out. Both reports appear under the same build, with different evidence.

| Feedback from a user | Exception from a test session |
| --- | --- |
| <img src="https://raw.githubusercontent.com/lijma/floop-sdk/v0.2.0/docs/images/widget.png" width="210" alt="The traveler selects the gate and writes a suggestion"> | <img src="https://raw.githubusercontent.com/lijma/floop-sdk/v0.2.0/docs/images/timeout.png" width="250" alt="Only the approved fictional boarding pass appears in the timeout screenshot"> |
| The app sends the message and selection bounds. | The collector sends the exception category, available stack locations and an optional screenshot. |

[Run the Flutter demo locally](https://github.com/lijma/floop-sdk#try-the-demo) without an account. To send reports to a server, connect a ready version using the [Web](https://github.com/lijma/floop-sdk#web) or [Flutter](https://github.com/lijma/floop-sdk#flutter) guide. Your app controls the button, form and consent flow. Screenshots contain unmasked pixels. Only include a designated safe area.

## How it works

```mermaid
flowchart TD
  A[HTML build] --> R[Browser review]
  B[Live HTTPS URL] --> R
  R -->|UI comments| V[Floop Server · project and version]
  C[Web or Flutter app] --> S[Floop SDK]
  S -->|User feedback and opt-in errors| V
  V -->|Owner access| L[Floop CLI]
  L --> D[Developer or coding agent]
  D --> F[Reproduce, fix and test]
  F --> N[Publish a new version]
  N -->|Verify the fix| O[Resolve the original report]
```

The project owner can review all three types with [Floop CLI 2.2.0 or later](https://pypi.org/project/floop/). From a [linked workspace](https://github.com/lijma/floop-client#quickstart), replace `demo` with your local project name and `ver_example` with the affected server version ID.

```sh
floop comments --project demo --version-id ver_example --json-output
```

Look for `comment` (browser review), `feedback` (in-app report) and `error` (exception). Check `warnings` for missing sources. A project review link gives access to browser review. SDK evidence is available through the owner API.

### Work with a coding agent

Try this prompt in Codex or Claude Code with the [Floop skill](https://github.com/lijma/floop-client#use-with-a-coding-agent) installed.

> Read unresolved reports for project demo, version ver_example. Identify the affected build, group repeated exceptions and reproduce one problem against the matching source. Add a regression test and propose a fix. Show me the evidence and test results before publishing or resolving anything.

Server suggestions use rules based on the exception category. Your agent compares that evidence with your local source. After verifying the fix in a newer version, [resolve the original report](https://github.com/lijma/floop-client#review-and-resolve).

## Deployment options

Choose the hosted service for a quick start. For self-hosting, confirm that your chosen image supports the features you need, especially URL versions and the SDK feedback endpoints. Older images can support browser reviews alone.

### Server capabilities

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

Choose a compatible [Docker Hub image](https://hub.docker.com/r/marvintalk/floop/tags). Set `FLOOP_IMAGE` to the full image name with a verified release tag. Prepare the database schema and bucket before starting the container.

Run it with an existing PostgreSQL database and an existing S3-compatible bucket:

```bash
docker run -d \
  --name floop \
  -p 127.0.0.1:3000:3000 \
  -e DATABASE_URL="postgres://user:password@your-db-host:5432/floop" \
  -e JWT_SECRET="your-random-secret-at-least-32-chars" \
  -e INITIAL_ADMIN_USERNAME="admin" \
  -e INITIAL_ADMIN_PASSWORD="your-strong-password" \
  -e S3_BUCKET="your-bucket" \
  -e S3_REGION="us-east-1" \
  -e S3_ACCESS_KEY_ID="your-key" \
  -e S3_SECRET_ACCESS_KEY="your-secret" \
  "${FLOOP_IMAGE:?Set FLOOP_IMAGE to the selected image and tag}"
```

For Cloudflare R2, MinIO, or another non-AWS S3-compatible provider, add:

```bash
  -e S3_ENDPOINT="https://your-endpoint" \
  -e S3_FORCE_PATH_STYLE="true"
```

Open `http://localhost:3000` and sign in with `INITIAL_ADMIN_USERNAME` and `INITIAL_ADMIN_PASSWORD`.

Stop the container:

```bash
docker stop floop
```

Keep credentials in a private environment file or a secret manager. Replace the sample values before use.

## Required Configuration

| Variable | Required | Purpose |
|---|---:|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `JWT_SECRET` | Yes | Session token signing secret |
| `INITIAL_ADMIN_USERNAME` | No | Initial admin username, defaults to `admin` |
| `INITIAL_ADMIN_PASSWORD` | Yes | Initial admin password |
| `S3_BUCKET` | Yes | Version assets and SDK evidence |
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

Use [GitHub Issues](https://github.com/lijma/floop-server-doc/issues) for the following topics. Omit credentials, private URLs and user data.

- Review workflow pain points.
- Self-hosting requirements.
- Enterprise security requirements.
- Prototype upload and preview needs.
- Pricing, licensing, and trial questions.
- Bugs or missing documentation.
