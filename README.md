# CI/CD Pipelines

A collection of Jenkins declarative pipelines I wrote some time ago. They cover building, scanning, deploying and rolling back containerised .NET services and web clients on Kubernetes, plus a dynamic Playwright test runner.

They're shared as reference: the patterns, not a drop-in setup.

## Stack

Jenkins (declarative pipelines) · Docker / Buildx · AWS ECR (image scanning) · AWS S3 · Helm · Kubernetes · [zot](https://zotregistry.dev/) registry + skopeo · .NET (`dotnet test` / `publish`) · Playwright · Google Chat webhooks · email notifications

## Pipelines

| Path | What it does |
|------|--------------|
| [`Jenkinsfile`](Jenkinsfile) | Parameterised build: checkout → Docker build → push to ECR → ECR image scan → Google Chat notification with the scan findings. |
| [`multibranch/`](multibranch/Jenkinsfile) | Tag-driven multibranch pipeline. Runs .NET unit tests (results uploaded to S3), builds and pushes to ECR, scans the image and reports only critical findings, runs Helm lint, then deploys with `helm upgrade`. The target cluster (dev / qa / stage / prod) comes from the git tag. Without a deploy tag there's a short manual-approval window. Each deployment is appended to a JSON deployment history in S3. Emails the commit author at start and finish. |
| [`rollback/`](rollback/Jenkinsfile) | Reads the S3 deployment history and redeploys either a specific image tag or the previous deployment with Helm. |
| [`platform-monolithic/sequential/`](platform-monolithic/sequential/Jenkinsfile) | Same flow as `multibranch`, for a monorepo that produces three images (API, seed job, spreadsheet job), built, pushed and scanned one after another. |
| [`platform-monolithic/single/`](platform-monolithic/single/Jenkinsfile) | The monorepo variant where you pick one of the three projects to build via a parameter. |
| [`platform-monolithic/new/api/deploy/`](platform-monolithic/new/api/deploy/Jenkinsfile) | Builds a branch or a specific commit, pushes to ECR and can optionally deploy over SSH to a dev/qa host (`kubectl rollout restart`). Sends Google Chat card notifications. |
| [`redacted-platform-api/platform-api/`](redacted-platform-api/platform-api/Jenkinsfile) | CI for an API. Builds once with Buildx and stamps OCI labels (commit, branch, author), then tags per environment (dev / qa / both). Pushes to both a local zot registry and ECR, triggers a downstream job, and kicks off the CD pipeline for dev. |
| [`redacted-platform-api/outsider-api/`](redacted-platform-api/outsider-api/Jenkinsfile) | Publishes a .NET API for `win-x64`, strips local-only config files, and commits the build output into a separate deployment repo under a per-environment folder. |
| [`redacted-dashboard-webclient/`](redacted-dashboard-webclient/Jenkinsfile) | Same CI pattern as `platform-api`, for a web client, with an environment-specific build arg for dev builds. |
| [`cd-pipeline/platform-api/`](cd-pipeline/platform-api/Jenkinsfile), [`cd-pipeline/dashboard-webclient/`](cd-pipeline/dashboard-webclient/Jenkinsfile) | CD side. Reads the OCI labels from the image in zot with `skopeo` (to report which commit and author is going out), then restarts the environment's deployments over SSH and waits for each rollout to finish. |
| [`cd-pipeline/seedjob/`](cd-pipeline/seedjob/Jenkinsfile) | Re-runs a Kubernetes seed Job: deletes the old Job, reinstalls it via `helm upgrade`, and streams logs until it completes or fails. |
| [`playwright-test/`](playwright-test/Jenkinsfile) | Builds a Playwright (.NET) test image and runs a stage graph defined in a JSON parameter (nested `sequence` / `parallel` / `command` stages). Injects container env vars from a parameter via an env file, copies results to a NAS share, and emails an HTML report with the parsed test summary. |

## Recurring patterns

- **Build once, tag many**: a single image build retagged per environment and pushed to multiple registries.
- **Traceable images**: OCI labels carry commit, branch and author, and CD jobs read them back for notifications.
- **Deployment history in S3**: a per-service JSON log of what was deployed when, which the rollback pipeline uses.
- **Scan gating info**: ECR scan results filtered to critical findings and included in notifications.
- **Tag-based deployment**: the git tag decides whether a build deploys, and to which cluster.

## Running them

These won't run as-is. To adapt them you'd need:

- **Jenkins plugins:** Pipeline, Git, Credentials Binding, AWS Credentials, Pipeline Utility Steps (`readJSON`), Email Extension, Google Chat Notification, SSH Agent.
- **Jenkins credentials:** secrets are only referenced by credential ID (e.g. `bitbucket-creds`, `ECR-TEST`, `google_chat_webhook`, `<env>-kubeconfig`, `AWS_ACCOUNT_ID`); nothing secret lives in the files.
- **Build agents:** with the labels used here (`docker-build-machine`, `local-build-agent`).
- **Your own values:** registries, hosts, namespaces, repos and Helm chart paths.

## Notes

- Organisation-specific names, hosts, accounts and emails have been replaced with `redacted` (or `123456789012` for the AWS account ID). Anything named `redacted…` is a placeholder.
- The pipelines are kept as they were written, rough edges included, and aren't maintained.
