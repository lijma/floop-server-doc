# First review challenge: a three-minute booking review

[简体中文指南](README.zh-CN.md)

This miniature, fictional HTML build is a safe starter artifact for testing a feedback loop. You can try it without your own app or SDK. No customer data, real booking, payments, network calls, or tracking.

## Try it

Prefer to review a live URL? [Open the hosted fictional build, v1](https://lijma.github.io/lijma/examples/floop-first-review/v1/), then use that HTTPS address when adding a live website version in Floop. The ZIP option below remains available.

1. Download [booking-review-v1.zip](https://raw.githubusercontent.com/lijma/floop-server-doc/main/examples/first-review/booking-review-v1.zip). It contains one self-contained `index.html`. You can also download the [HTML source](https://raw.githubusercontent.com/lijma/floop-server-doc/main/examples/first-review/index.html) and view it locally.
2. Open [Floop](https://floop-server.vercel.app/). Create a test project and upload the static ZIP as a version.
3. Open the owner preview. If you have a reviewer, choose **Share** and send the review link to someone who has agreed to try it. If you are reviewing your own artifact, use it for a practice round, not as market evidence.
4. In the review, imagine you're deciding whether to book this workshop. Point to one area that is confusing and state what result you would expect. Try Continue; no payment is requested.
5. Read the report for the affected version with the CLI (see the [CLI guide](https://github.com/lijma/floop-client#review-and-resolve)). Ask a coding agent to propose a small fix only after identifying the problem. Publish a corrected version and verify before resolving the report against the original version.

The exercise purposely leaves one booking detail unclear. Don't tell a reviewer what to notice in advance. It tests not whether your reviewer agrees with you, but whether their feedback reaches a concrete part of the interface and can inform a verified change.

## Tell us about your experience

If you ran the exercise, please tell us where you got stuck or what worked: the version upload, making your comment, reading it, or verifying the next build. Use the [product feedback form](https://github.com/lijma/floop-server-doc/issues/new?template=product-feedback.yml). Keep the example fictional; please do not attach private information.

This is a practice fixture, not a customer case study, and does not imply real-world results.
