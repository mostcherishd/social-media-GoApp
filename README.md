# social-media-GoApp

CI/CD pipeline and AWS deployment for a Go social media profile application. Users log in, edit their profile and upload a profile picture, which is stored in **Amazon S3**, with profile data held in **Amazon DynamoDB**.

The focus of this project is the DevOps work around the app: containerisation, automated build and push with GitHub Actions, and EC2 deployment with least-privilege IAM.

## Architecture

```
 git push ──► GitHub Actions ──► go test ──► docker build (Buildx) ──► Docker Hub
                                                                         │
                                                                         ▼
                            EC2 instance (user-data bootstrap) ── pulls and runs the container :8080
                                    │  IAM role (no access keys on the server)
                                    ├──► S3        profile-pictures/*
                                    └──► DynamoDB  profiles table
```

## Repository structure

| Path | Purpose |
|------|---------|
| `main.go`, `templates/` | Go web app: login, profile, logout and `/healthz` |
| `main_test.go` | Unit tests run in CI: login, profile flow, validation, logout |
| `Dockerfile` | Multi-stage build producing a small, non-root Alpine image |
| `.github/workflows/docker-publish.yml` | CI/CD pipeline: test, build and push to Docker Hub |
| `deploy/iam/policy.json` | Least-privilege IAM policy for S3 and DynamoDB |
| `deploy/iam/trust-policy.json` | Trust policy letting EC2 assume the role |
| `deploy/userdata/docker-userdata.sh` | EC2 bootstrap: installs Docker, pulls and runs the image |
| `deploy/userdata/golang-build-service-userdata.sh` | Alternative bootstrap: builds from source and runs it as a systemd service |

## CI/CD pipeline

Runs on every push to `main` or `master`, or on demand with `workflow_dispatch`:

1. Check out the code and set up Go from `go.mod`.
2. Run `go test ./...`. The pipeline stops here if any test fails.
3. Log in to Docker Hub using the repository secrets `DOCKER_USERNAME` and `DOCKER_PASSWORD`.
4. Build with Docker Buildx and push two tags: `v1` and the short commit SHA, so every image can be traced back to its commit.

## Docker image

- **Stage 1** (`golang:1.24-alpine`): downloads modules and builds a static binary (`CGO_ENABLED=0`, `-trimpath -ldflags="-s -w"`).
- **Stage 2** (`alpine:3.20`): copies in only the binary and templates, installs CA certificates and runs as a dedicated non-root `app` user.

The result is a small image with a reduced attack surface.

## Deploying to AWS EC2

1. **Create the AWS resources**: an S3 bucket and a DynamoDB table with partition key `username` (String).
2. **Create the IAM role**: use `deploy/iam/trust-policy.json` as the trust policy and attach `deploy/iam/policy.json`, replacing `BUCKET_NAME`, `REGION`, `ACCOUNT_ID` and `TABLE_NAME`. The role can only read and write `profile-pictures/*` in the bucket and get or put items in the one table.
3. **Launch an EC2 instance** with that role attached, IMDSv2 enabled with a hop limit of 2 (so the container can reach the instance metadata service), and port 8080 open in the security group.
4. **Paste a user-data script** after setting `S3_BUCKET` and the other values at the top:
   - `docker-userdata.sh` installs Docker on dnf, yum or apt systems and runs the container with `--restart unless-stopped`.
   - `golang-build-service-userdata.sh` installs Go, builds the app and runs it as a systemd service under a non-login system user, restarting it automatically on failure.
5. Open `http://<public-ip>:8080`.

Both scripts use `set -euxo pipefail` and log everything to `/var/log/user-data.log` for troubleshooting.

## Running locally

```bash
go test ./...
docker build -t social-media-goapp .
docker run -p 8080:8080 -e AWS_REGION=us-east-1 -e S3_BUCKET=<bucket> -e DYNAMODB_TABLE=<table> social-media-goapp
```

## Tools

Go, Docker, Docker Buildx, GitHub Actions, Docker Hub, AWS EC2, IAM, S3, DynamoDB, Bash, systemd
