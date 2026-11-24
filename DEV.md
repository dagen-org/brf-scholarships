# Local Development Environment

How to rebuild the local dev/test environment on a fresh OS install. Written against Ubuntu-style Linux (the current machine runs a Linux 7.0 kernel with zsh), but only the package-install step is distro-specific.

## 1. System prerequisites

| Tool | Version in use | Notes |
|---|---|---|
| git | any recent | repo: `github.com/dagen-org/brf-scholarships` |
| Python | 3.14.4 locally (3.12 in `backend/Dockerfile` and CI) | needs `python3-venv`; 3.12 is the safest match for prod |
| Node.js + npm | Node 24.x (CI uses 24) | install via NodeSource, nvm, or fnm |
| Podman | 5.7.0 | the Makefile calls `podman compose`, **not** `docker compose` |
| podman-compose | system package (`/usr/bin/podman-compose`) | the `podman compose` provider |
| make | any | |
| VS Code | optional | `.vscode/settings.json` only sets `makefile.configureOnOpen: false` |

Ubuntu/Debian example:

```
sudo apt install git make python3 python3-venv python3-pip podman podman-compose
# Node 24: use nvm / fnm / NodeSource, then verify:
node --version   # v24.x
```

Podman registry config: images are pulled from Docker Hub, so unqualified search needs `docker.io`. The current `~/.config/containers/registries.conf` contains:

```
unqualified-search-registries = ["docker.io"]
```

(Rootless Podman is fine; no Docker daemon is installed or needed.)

## 2. Get the code

```
mkdir -p ~/Projects && cd ~/Projects
git clone git@github.com:dagen-org/brf-scholarships.git
cd brf-scholarships
```

Restore your SSH key / `gh auth login` first. Git identity used here: `Damon Gentry`.

## 3. Install dependencies and hooks

```
make install
```

This runs:
- `install-backend`: creates `backend/.venv`, then `pip install -r backend/requirements.txt -r backend/requirements-dev.txt` (FastAPI, uvicorn, Mangum, boto3, pydantic-settings, python-jose, bcrypt, aiosmtplib, pytest, ruff, mypy, ...).
- `install-frontend`: `cd frontend && npm install` (React, Vite, Tailwind, TypeScript, axios, ESLint).
- `install-hooks`: `git config core.hooksPath .githooks`. The pre-commit hook rejects commits whose staged `backend/app/*.py` files fail `ruff format --check`. It needs `backend/.venv/bin/ruff`, so run `make install-backend` first. Fix with `backend/.venv/bin/ruff format backend/app`.

If the venv Python version matters, create it explicitly with 3.12 before `make install`: `python3.12 -m venv backend/.venv`.

## 4. Backend environment file (not in git)

`backend/.env` is gitignored, so it is lost on reinstall unless backed up. Its current contents are just:

```
DYNAMODB_ENDPOINT_URL=http://localhost:8000
S3_ENDPOINT_URL=http://localhost:9000
```

Everything else comes from the defaults in `backend/app/core/config.py`:

| Setting | Default |
|---|---|
| `SECRET_KEY` | `dev-secret-change-in-production` (JWT signing) |
| `AWS_REGION` | `us-west-2` |
| `DYNAMODB_TABLE_NAME` | `brf-scholarships` |
| `S3_BUCKET_NAME` | `brf-uploads` |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | `minioadmin` / `minioadmin` |
| `SMTP_HOST` / `SMTP_PORT` | `localhost` / `1025` (MailHog) |
| `USE_SES` | `false` |
| `FRONTEND_URL` | `http://localhost:5173` |
| `CORS_ORIGINS` | `["http://localhost:5173"]` (JSON list) |

No frontend `.env` is needed. Vite proxies `/api` to `http://127.0.0.1:8080` (see `frontend/vite.config.ts`).

## 5. Start the stack

```
make up            # podman compose up -d
make setup         # waits, then runs backend/scripts/setup_local.py
make dev-backend   # uvicorn on :8080 with --reload  (terminal 1)
make dev-frontend  # Vite on :5173                   (terminal 2)
```

`make setup` is idempotent. It creates:
- DynamoDB table `brf-scholarships` (PK/SK, `PAY_PER_REQUEST`, GSI1 and GSI2 with `GSI1PK/GSI1SK` and `GSI2PK/GSI2SK`, projection ALL).
- MinIO bucket `brf-uploads`.

Run it again whenever the DynamoDB container's data is gone, for example after `make down` followed by `make up`. The compose file starts DynamoDB Local with `-sharedDb` and mounts a volume at `/home/dynamodblocal/data`, but does not point `-dbPath` at it, so don't assume tables survive a container recreate.

Then bootstrap the admin account at http://localhost:5173/setup.

## 6. Services and ports (`docker-compose.yml`)

| Service | Image | Ports | Credentials |
|---|---|---|---|
| DynamoDB Local | `amazon/dynamodb-local:latest` | 8000 | dummy (`local` / `local`) |
| MinIO (S3) | `minio/minio:latest` | 9000 (API), 9001 (console) | `minioadmin` / `minioadmin` |
| MailHog | `mailhog/mailhog:latest` | 1025 (SMTP), 8025 (web UI) | none |

URLs:
- App: http://localhost:5173
- API docs: http://localhost:8080/docs
- MinIO console: http://localhost:9001
- Captured email: http://localhost:8025

Ports 5173, 8080, 8000, 9000, 9001, 1025 and 8025 must be free.

## 7. Daily workflow and checks

```
make lint                        # ruff check backend/app + frontend eslint
backend/.venv/bin/ruff format backend/app
make test                        # pytest in backend/
cd frontend && npm run build     # tsc + vite build; run before every commit
make logs                        # tail container logs
make down                        # stop containers
```

CI (`.github/workflows/ci.yml`) runs `ruff check`, `ruff format --check`, and the frontend `npm ci` and build. Deploys happen on push to `main`. Never `git push` without checking first; see `CLAUDE.md`.

## 8. Things that are NOT in git (back up before wiping)

- `backend/.env` (see section 4; trivial to recreate).
- `CLAUDE.md` is listed in `.gitignore` but is currently tracked. Keep a copy anyway.
- `seaweedfs-s3.json`: untracked in the repo root. It is an S3 identity config for SeaweedFS (identity `local`, minioadmin secret) from an experiment. The stack uses MinIO, so it is only needed if you revisit SeaweedFS.
- `.gitignore` also reserves these paths, which don't exist right now: `secrets/aws.json`, `infra/terraform/terraform.tfvars`, `aws-notes.txt`. If you keep real AWS credentials or Terraform variables locally, back them up (and `~/.aws` if you use it for deploys).
- Local data (DynamoDB table contents, MinIO uploads, test applications and accounts) lives in Podman volumes `dynamodb-data` and `minio-data`. It is disposable test data. Re-create accounts through `/setup`.
- `~/.claude/` project memory and settings, if you want to keep Claude Code context.
- SSH keys, `gh` auth, and your git config (`git config --global user.name "Damon Gentry"` and your email).

## 9. Troubleshooting

- `podman compose` prints an "external compose provider" banner. That is normal, because it delegates to `podman-compose`.
- `make setup` says DynamoDB isn't reachable: check `podman ps`, or wait a few seconds and re-run.
- Commit blocked by the pre-commit hook: run `backend/.venv/bin/ruff format backend/app`, re-stage, commit.
- Ruff version drift has caused lint differences before (`requirements-dev.txt` uses `ruff>=0.4.0`). If CI and local disagree, compare `ruff --version`.
- Uploads fail from the browser: confirm the `brf-uploads` bucket exists in the MinIO console and that `S3_ENDPOINT_URL` is `http://localhost:9000`.
- For prod infrastructure (Terraform, Lambda, CloudFront, SES), see `deploy.md` and `infra/`. It is not needed for local development.
