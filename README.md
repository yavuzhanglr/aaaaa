# StudyVault — Multicloud Study Planner

StudyVault is a cloud-backed study planner. Students sign in, keep a list of study tasks, and upload course materials (PDF, TXT, DOCX, PPTX). The **React frontend is hosted on Azure** (Storage static website). The **API, database, private file storage, encryption secret and file processor run on AWS**. **Microsoft Entra ID** signs users in, and the AWS API validates every access token before it touches data.

All infrastructure is Terraform. Deployment identities use **OpenID Connect (OIDC)** federation, so no long-lived cloud credentials live in GitHub.

**Frontend (Azure):** https://studyvaultwebvg77m9.z1.web.core.windows.net
**API (AWS):** run `terraform -chdir=infra/aws output api_base_url`

## Demo video

[Watch the demo (≤ 10 min)](ADD_VIDEO_LINK_HERE)

## Table of contents

- [Architecture](#architecture)
- [Azure, AWS and Microsoft Entra integration](#azure-aws-and-microsoft-entra-integration)
- [Features](#features)
- [API reference](#api-reference)
- [Data model](#data-model)
- [Data flows](#data-flows)
- [Repository layout](#repository-layout)
- [Technology stack](#technology-stack)
- [Local development and environment configuration](#local-development-and-environment-configuration)
- [Backend configuration and packaging](#backend-configuration-and-packaging)
- [Task encryption](#task-encryption)
- [File-processing security](#file-processing-security)
- [Terraform and remote state](#terraform-and-remote-state)
- [CI/CD and OIDC deployment](#cicd-and-oidc-deployment)
- [GA4 analytics](#ga4-analytics)
- [Security model and known limitations](#security-model-and-known-limitations)
- [Troubleshooting](#troubleshooting)
- [External configuration dependencies](#external-configuration-dependencies)
- [Project scope and roadmap](#project-scope-and-roadmap)

---

## Architecture

```mermaid
flowchart TD
    User["Student<br/>(browser)"]

    subgraph MS["Microsoft"]
        Entra["Microsoft Entra ID<br/>sign-in + delegated access tokens"]
    end

    subgraph AZ["Azure (swedencentral)"]
        Web["Storage static website<br/>React + Vite + MSAL + GA4"]
    end

    subgraph AWS["AWS (eu-north-1)"]
        APIGW["API Gateway<br/>HTTP API"]
        ApiLambda["Lambda: studyvault-api<br/>JWT validation, tasks, upload URLs"]
        DB[("DynamoDB: studyvault-data<br/>tasks + file metadata")]
        S3[("Private S3 bucket<br/>studyvault-uploads-*")]
        Secret["Secrets Manager<br/>Fernet key"]
        Processor["Lambda: studyvault-file-processor<br/>size check + SHA-256"]
        State[("S3 bucket<br/>studyvault-tfstate-*<br/>Terraform state")]
    end

    subgraph GH["GitHub"]
        Actions["GitHub Actions<br/>OIDC, no stored cloud keys"]
    end

    GA4["Google Analytics 4"]

    User --> Web
    Web <-->|"MSAL sign-in / token"| Entra
    Web -->|"HTTPS + Bearer token"| APIGW
    Web -.->|"page views + custom events"| GA4
    APIGW --> ApiLambda
    ApiLambda --> DB
    ApiLambda --> Secret
    ApiLambda -->|"pre-signed PUT URL"| Web
    Web -->|"PUT file"| S3
    S3 -->|"ObjectCreated:Put<br/>prefix uploads/"| Processor
    Processor -->|"read object"| S3
    Processor -->|"status, sha256, size"| DB

    Actions -.->|"OIDC: plan / apply"| AWS
    Actions -.->|"OIDC: plan / apply / publish site"| AZ
    Actions -.->|"state for AWS and Azure"| State
```

### Components

| Layer | Service | Responsibility |
| ----- | ------- | -------------- |
| Frontend | Azure Storage static website (`$web`) | Hosts the built React app. `index.html` also serves as the 404 document for SPA behaviour. |
| Identity | Microsoft Entra ID | Sign-in and delegated access tokens for the StudyVault API. |
| API | API Gateway HTTP API → Lambda `studyvault-api` (Python 3.12, 256 MB, 30 s) | Token validation, task CRUD, file metadata, pre-signed upload URLs. |
| Database | DynamoDB `studyvault-data` (on-demand) | Single table for tasks and file metadata. |
| Object storage | S3 `studyvault-uploads-<suffix>` | Private bucket for uploaded materials (SSE-S3, public access blocked). |
| Processing | Lambda `studyvault-file-processor` (Python 3.12, 128 MB, 30 s) | Triggered by S3; validates size, computes SHA-256, updates the file record. |
| Secret | Secrets Manager `studyvault/task-encryption-key` | Fernet key for task encryption. |
| State | S3 `studyvault-tfstate-<suffix>` | Versioned, encrypted Terraform state for all three configurations. |
| Analytics | Google Analytics 4 | Page views and two custom events. |

---

## Azure, AWS and Microsoft Entra integration

**Why multicloud?** Azure serves the static frontend and hosts one of the two CI identities. AWS runs the serverless data plane. Entra is the single identity layer both sides trust.

### Microsoft Entra ID

- Two app registrations: a **single-page application** for the frontend and a **backend API** registration exposing the delegated scope `access_as_user`.
- The frontend uses MSAL (`@azure/msal-browser` / `@azure/msal-react`). It signs in with `openid`, `profile` and the API scope, then silently acquires an access token for each API call. Tokens are cached in `sessionStorage`.
- Authentication redirects use `/redirect.html` (MSAL redirect bridge), built as a second Vite entry point.
- The Lambda accepts **v1.0 and v2.0** Entra tokens. For each it checks: RS256 signature (against the tenant's JWKS), tenant (`tid`), issuer, audience (the API client ID, plus the `api://…` App ID URI for v1.0), required claims (`exp`, `iss`, `aud`, `sub`, `tid`), expiry, and that `scp` contains the required scope.
- The user's `oid` (falling back to `sub`) becomes the DynamoDB partition key, so every request is scoped to the signed-in user.

### Azure (`infra/azure`, region `swedencentral`)

- Resource group, Storage account (`studyvaultweb<suffix>`) with static website hosting enabled.
- Storage hardening: TLS 1.2 minimum, HTTPS only, no public blobs, **shared-key access disabled**, local users disabled; the provider uses Entra auth (`storage_use_azuread`).
- Two user-assigned managed identities for GitHub Actions (plan and deploy) with federated credentials.

### AWS (`infra/aws`, region `eu-north-1`)

- HTTP API with six routes, two Lambdas, DynamoDB table, private uploads bucket (+ CORS, encryption, public-access block, S3 → Lambda notification), Secrets Manager secret, least-privilege execution roles.
- GitHub OIDC provider and two IAM roles (plan and deploy).

### Cross-cloud trust

| From | To | Mechanism |
| ---- | -- | --------- |
| Browser | Entra ID | MSAL sign-in, delegated token |
| Browser | AWS API Gateway | HTTPS + `Authorization: Bearer`, CORS restricted |
| API Lambda | Entra signing keys | JWT signature validation via JWKS |
| Browser | S3 | Short-lived pre-signed `PUT` (no AWS credentials) |
| GitHub Actions | AWS | OIDC → `AssumeRoleWithWebIdentity` |
| GitHub Actions | Azure | OIDC → federated credential on a managed identity |
| Azure Terraform | AWS S3 | Azure's Terraform state is stored in the AWS state bucket, so Azure runs also need AWS access |

---

## Features

- Microsoft Entra ID sign-in / sign-out.
- Per-user tasks: create (with a subject), mark complete / reopen, delete. Dashboard shows total / pending / completed.
- Study-material uploads: PDF, TXT, DOCX, PPTX, up to 20 MB, direct browser → S3.
- Live processing status: the UI polls every 2.5 s while any file is `UPLOADING`, then shows `processed` or `failed` with the file size.
- Application-level encryption of task titles and subjects (Fernet, key in Secrets Manager).
- Event-driven file integrity processing (size validation, SHA-256).
- GA4 page views plus `task_created` and `material_uploaded` events.
- Infrastructure as code for AWS, Azure and the Terraform state bucket.
- Pull-request plans and `main`-branch deployments via OIDC.

---

## API reference

All routes require `Authorization: Bearer <Entra access token>`. Base URL: `terraform output api_base_url`.

| Method | Path | Body | Description |
| ------ | ---- | ---- | ----------- |
| `GET` | `/tasks` | – | List the user's tasks (decrypted). |
| `POST` | `/tasks` | `{ "title": ≤200 chars, "subject": ≤100 chars }` | Create a task. Returns `201`. |
| `PATCH` | `/tasks/{id}` | `{ "done": true \| false }` | Update completion. |
| `DELETE` | `/tasks/{id}` | – | Delete a task. |
| `POST` | `/files/upload-url` | `{ "filename": ≤255 chars, "contentType": allowed type }` | Create a file record (`UPLOADING`) and a 300 s pre-signed `PUT` URL. |
| `GET` | `/files` | – | List the user's file records. |

Error mapping: `401` invalid/expired token, `403` missing bearer token or missing scope, `400` validation, `404` unknown route or task, `500` unexpected AWS/server error.

---

## Data model

One DynamoDB table (`studyvault-data`), partition key `PK`, sort key `SK`, on-demand billing.

| Item | `PK` | `SK` | Attributes |
| ---- | ---- | ---- | ---------- |
| Task | `USER#<entra oid>` | `TASK#<taskId>` | `taskId`, `title` *(encrypted)*, `subject` *(encrypted)*, `done`, `createdAt`, `encryptionVersion = 1` |
| File | `USER#<entra oid>` | `FILE#<fileId>` | `fileId`, `filename` *(sanitized)*, `contentType`, `objectKey`, `status`, `createdAt`; after processing: `sha256`, `fileSize`, `processedAt`; on failure: `error` |

File `status` lifecycle: `UPLOADING` → `PROCESSED` or `FAILED`.
S3 object key layout: `uploads/<user id>/<fileId>/<sanitized filename>`.

---

## Data flows

### Authenticated API request

```mermaid
sequenceDiagram
    autonumber
    actor U as Student
    participant FE as Frontend (Azure)
    participant E as Microsoft Entra ID
    participant GW as API Gateway
    participant L as API Lambda
    participant D as DynamoDB

    U->>FE: Open app, click Sign in
    FE->>E: MSAL sign-in (openid, profile, API scope)
    E-->>FE: Access token (access_as_user)
    FE->>GW: Request + Bearer token
    GW->>L: Proxy event
    L->>L: Validate signature, tenant, issuer,<br/>audience, expiry, scope
    L->>D: Query / write under USER#<oid>
    D-->>L: Items
    L-->>FE: JSON
```

### Task creation (with encryption)

1. The frontend sends `POST /tasks` with title and subject.
2. The Lambda validates input, loads the Fernet key from Secrets Manager (cached while warm), and **encrypts title and subject**.
3. The encrypted item is stored in DynamoDB; the API returns the plaintext task to the caller.
4. On reads, the Lambda decrypts the fields. Legacy records without `encryptionVersion` are returned as plaintext.
5. The frontend emits GA4 `task_created`.

### File upload and processing

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant L as API Lambda
    participant D as DynamoDB
    participant S as Private S3 bucket
    participant P as File-processor Lambda

    FE->>FE: Validate type and size (≤ 20 MB)
    FE->>L: POST /files/upload-url (filename, contentType)
    L->>D: Put FILE# record, status UPLOADING
    L-->>FE: Pre-signed PUT URL (300 s)
    FE->>S: PUT file (Content-Type bound to the signature)
    S-->>P: ObjectCreated:Put (prefix uploads/)
    P->>S: HEAD object (size) then stream object
    P->>P: Reject if empty or > 20 MB, else compute SHA-256
    P->>D: Conditional update: PROCESSED + sha256 + fileSize<br/>(or FAILED + error)
    FE->>L: GET /files (polls every 2.5 s while UPLOADING)
```

---

## Repository layout

```
.
├── backend/
│   ├── api/
│   │   ├── handler.py            # API Lambda: auth, tasks, files, encryption
│   │   └── requirements.txt      # PyJWT[crypto], cryptography (pinned)
│   ├── processor/
│   │   └── handler.py            # S3-triggered file processor
│   └── dist/                     # Lambda ZIPs (build output, git-ignored)
├── frontend/
│   ├── index.html
│   ├── redirect.html             # MSAL redirect bridge page
│   ├── vite.config.js            # two entry points: index + redirect
│   └── src/
│       ├── App.jsx               # UI, GA4 tracking, status polling
│       ├── api.js                # API client + S3 upload
│       ├── authConfig.js         # MSAL configuration
│       └── main.jsx              # MSAL bootstrap
├── infra/
│   ├── bootstrap/                # Terraform state bucket
│   ├── aws/                      # API, Lambdas, DynamoDB, S3, IAM, secret, GitHub OIDC roles
│   └── azure/                    # Resource group, static website, GitHub OIDC identities
├── docs/
└── README.md
```

---

## Technology stack

| Area | Technology |
| ---- | ---------- |
| Frontend | React 19, Vite 8, `@azure/msal-browser` 5, `@azure/msal-react` 5, `react-ga4` |
| API / processor | Python 3.12, boto3 (runtime-provided), PyJWT 2.10.1, `cryptography` |
| Data | DynamoDB (single table), S3 |
| Identity | Microsoft Entra ID (delegated scope `access_as_user`) |
| Hosting | Azure Storage static website |
| IaC | Terraform ≥ 1.11 (`aws` >= 5, < 7; `azurerm` ~> 4.0; `random`) |
| CI/CD | GitHub Actions with AWS and Azure OIDC federation |

---

## Local development and environment configuration

### Prerequisites

- Node.js and npm.
- Entra frontend and API app registrations (see [External configuration dependencies](#external-configuration-dependencies)).
- A deployed backend (or your own deployment of `infra/aws`).

### 1. Install

```bash
cd frontend
npm ci
```

### 2. Configure `frontend/.env.local` (git-ignored)

```bash
VITE_API_BASE_URL=https://<api-id>.execute-api.eu-north-1.amazonaws.com
VITE_ENTRA_TENANT_ID=<tenant id>
VITE_ENTRA_FRONTEND_CLIENT_ID=<frontend SPA client id>
VITE_ENTRA_API_SCOPE=api://<API_APP_CLIENT_ID>/access_as_user
VITE_GA_MEASUREMENT_ID=<G-XXXXXXXXXX>
```

| Variable | Required | Purpose |
| -------- | -------- | ------- |
| `VITE_API_BASE_URL` | yes | AWS HTTP API base URL (trailing slash is trimmed). |
| `VITE_ENTRA_TENANT_ID` | yes | Tenant used for the MSAL authority. |
| `VITE_ENTRA_FRONTEND_CLIENT_ID` | yes | SPA app registration client ID. |
| `VITE_ENTRA_API_SCOPE` | yes | Delegated API scope requested at sign-in. |
| `VITE_GA_MEASUREMENT_ID` | no | If missing, analytics is disabled with a console warning. |

The app throws at start-up if the three Entra variables are missing. The redirect URI is `<origin>/redirect.html`; register both of these on the **SPA** registration:

```
http://localhost:5173/redirect.html
https://studyvaultwebvg77m9.z1.web.core.windows.net/redirect.html
```

> `VITE_*` values are compiled into the public bundle. Never put secrets in them.

### 3. Run, lint, build

```bash
npm run dev      # http://localhost:5173
npm run lint
npm run build    # outputs frontend/dist (index.html + redirect.html)
```

> **Local uploads:** the S3 bucket's CORS rule only allows `studyvault_frontend_origin` (the Azure URL in the default configuration). Signing in and tasks work from `localhost`, but browser uploads to S3 will fail with a CORS error until `http://localhost:5173` is added to the S3 CORS origins. See [Troubleshooting](#troubleshooting).

---

## Backend configuration and packaging

### Environment variables (set by Terraform)

| Function | Variable | Purpose |
| -------- | -------- | ------- |
| API | `TASKS_TABLE` | DynamoDB table name. |
| API | `UPLOAD_BUCKET` | Uploads bucket. |
| API | `TASK_ENCRYPTION_SECRET_ARN` | Secret holding the Fernet key. |
| API | `TENANT_ID`, `API_CLIENT_ID`, `REQUIRED_SCOPE` | Token validation. |
| API | `API_APP_ID_URI` *(optional)* | Defaults to `api://<API_CLIENT_ID>`; accepted audience for v1.0 tokens. |
| API | `ALLOWED_ORIGIN` | CORS origin header (defaults to `*` if unset). |
| Processor | `TASKS_TABLE` | DynamoDB table name. |

### Building the Lambda ZIPs

Terraform reads `backend/dist/api.zip` and `backend/dist/processor.zip` (`filebase64sha256`), so **`terraform plan` fails until both exist**. CI is the source of truth for packaging; for a local build, target the Lambda platform so `cryptography` gets a Linux wheel:

```bash
mkdir -p backend/dist build/api

pip install -r backend/api/requirements.txt -t build/api \
  --platform manylinux2014_x86_64 --implementation cp \
  --python-version 3.12 --only-binary=:all:

cp backend/api/handler.py build/api/
(cd build/api && zip -qr ../../backend/dist/api.zip .)
(cd backend/processor && zip -q ../dist/processor.zip handler.py)
```

ZIP timestamps affect the hash, so a local build can show Lambda changes in `terraform plan` that CI would not. Prefer the pipeline for real releases.

---

## Task encryption

- Task **title** and **subject** are encrypted with **Fernet** (AES-128-CBC + HMAC, authenticated) before `put_item`. Records carry `encryptionVersion = 1`.
- The key is read from **Secrets Manager** through the API Lambda's execution role (`secretsmanager:GetSecretValue` on that one secret), cached for the life of the warm execution environment, and never logged.
- The key never reaches the browser. The API returns decrypted fields to the signed-in owner.
- Records without `encryptionVersion` are treated as legacy plaintext; unknown versions raise an error.
- A decryption failure returns a `500` rather than leaking ciphertext.
- Terraform creates the secret **container only**. The key value is set out-of-band so it never appears in Terraform state:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"

aws secretsmanager put-secret-value \
  --secret-id studyvault/task-encryption-key \
  --secret-string "<generated key>" --region eu-north-1
```

> Losing or replacing the key makes existing encrypted tasks unreadable. Back it up securely before changing it.

---

## File-processing security

| Control | Detail |
| ------- | ------ |
| Private bucket | Public access block (all four settings), SSE-S3 (AES-256). |
| No browser credentials | The browser receives a 300-second pre-signed `PUT`; the `Content-Type` is part of the signed request. |
| Authenticated issuance | URLs are only issued after Entra token validation. Records and S3 keys are namespaced by user ID. |
| Allow-list | `application/pdf`, `text/plain`, DOCX and PPTX content types; filename ≤ 255 chars, sanitized to `[A-Za-z0-9._-]`. |
| Least privilege | API role: `s3:PutObject` on `uploads/*` only. Processor role: `s3:GetObject` on `uploads/*` and `dynamodb:UpdateItem` only. |
| Scoped trigger | S3 notification is `ObjectCreated:Put` with prefix `uploads/`; S3 is the only principal allowed to invoke the processor. |
| Server-side validation | Processor rejects empty files and files over 20 MB, then streams the object in 1 MB chunks to compute a **SHA-256**. |
| Safe status updates | Updates use `attribute_exists(PK) AND attribute_exists(SK)`, so a record deleted mid-processing is never recreated. |
| Failure handling | Errors are caught per object; the record becomes `FAILED` with a truncated error message. |

**What this is not:** there is no antivirus/malware scanning, no content sniffing (magic bytes), and no text extraction. The 20 MB limit is enforced by the browser and re-checked by the processor *after* upload; a pre-signed `PUT` cannot cap size, so an oversized object is marked `FAILED` but stays in the bucket.

---

## Terraform and remote state

Three configurations, one state bucket, three state keys:

| Directory | Manages | Remote state key |
| --------- | ------- | ---------------- |
| `infra/bootstrap` | The S3 state bucket (versioning, SSE, public-access block). | `studyvault/bootstrap/terraform.tfstate` |
| `infra/aws` | API, Lambdas, DynamoDB, uploads bucket, IAM, secret, GitHub OIDC roles. | `studyvault/aws/terraform.tfstate` |
| `infra/azure` | Resource group, storage + static website, GitHub OIDC identities, RBAC. | `studyvault/azure/terraform.tfstate` |

All three use the S3 backend with encryption and native locking (`use_lockfile = true`, Terraform ≥ 1.11):

```hcl
# infra/bootstrap/backend.tf
terraform {
  backend "s3" {
    bucket       = "studyvault-tfstate-c1c04c99"
    key          = "studyvault/bootstrap/terraform.tfstate"
    region       = "eu-north-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

```hcl
# infra/aws/backend.tf
terraform {
  backend "s3" {
    bucket       = "studyvault-tfstate-c1c04c99"
    key          = "studyvault/aws/terraform.tfstate"
    region       = "eu-north-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

```hcl
# infra/azure/backend.tf
terraform {
  backend "s3" {
    bucket       = "studyvault-tfstate-c1c04c99"
    key          = "studyvault/azure/terraform.tfstate"
    region       = "eu-north-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

> The bootstrap state started local and was migrated to this backend after the bucket existed. **A fork or new deployment must run `infra/bootstrap` with a local backend first, then change the `bucket` name in all three `backend.tf` files** (the bucket name has a random suffix). Never commit state files; `*.tfstate*` and `*.tfvars` are git-ignored.

### Input variables

`*.tfvars` is git-ignored, so supply values through a local `terraform.tfvars` or `TF_VAR_*` environment variables.

| Config | Variable | Notes |
| ------ | -------- | ----- |
| aws | `studyvault_entra_tenant_id` | Required. |
| aws | `studyvault_entra_api_client_id` | Required. API app registration client ID. |
| aws | `studyvault_frontend_origin` | Default `http://localhost:5173`; production uses the Azure site URL. Drives Lambda CORS and S3 CORS. |
| aws | `studyvault_required_scope` | Default `access_as_user`. |
| aws | `aws_region` | Default `eu-north-1`. |
| azure | `subscription_id` | Required. |
| azure | `website_deployer_object_id` | Required. Entra object ID of the developer allowed to upload the site manually. |
| azure | `location`, `resource_group_name` | Defaults `swedencentral`, `studyvault-azure-rg`. |

### Working with the configurations

```bash
terraform -chdir=infra/bootstrap init && terraform -chdir=infra/bootstrap plan
terraform -chdir=infra/aws init       && terraform -chdir=infra/aws plan   # needs backend/dist/*.zip
terraform -chdir=infra/azure init     && terraform -chdir=infra/azure plan # needs AWS access for the state
```

Useful outputs: `api_base_url`, `uploads_bucket_name`, `dynamodb_table_name`, `task_encryption_secret_arn`, `github_actions_role_arn`, `github_actions_plan_role_arn` (aws); `website_url`, `storage_account_name`, `github_actions_client_id`, `github_actions_plan_client_id` (azure).

---

## CI/CD and OIDC deployment

GitHub Actions workflows live in `.github/workflows/`. Their cloud access is defined entirely by the Terraform in this repo: **separate identities for pull requests (read-only plan) and for `main` (apply/deploy)**, on both clouds.

```mermaid
flowchart LR
    PR["Pull request"] --> Plan["Plan jobs"]
    Plan --> AwsPlan["AWS role<br/>studyvault-github-actions-plan-role<br/>(read-only)"]
    Plan --> AzPlan["Azure identity<br/>studyvault-github-actions-plan<br/>(Reader)"]

    Main["Merge / push to main"] --> Deploy["Deploy job"]
    Deploy --> AwsDeploy["AWS role<br/>studyvault-github-actions-role"]
    Deploy --> AzDeploy["Azure identity<br/>studyvault-github-actions<br/>(Contributor + Blob Data Contributor)"]
    Deploy --> Site["Publish frontend to Azure web container"]
```

### How OIDC works here

GitHub issues a short-lived OIDC token per workflow run. Each cloud validates it against a trust configured in Terraform; no access keys or client secrets are stored in GitHub.

| | AWS | Azure |
| - | --- | ----- |
| Trust object | IAM OIDC provider `token.actions.githubusercontent.com` | Federated identity credentials on user-assigned managed identities |
| Audience | `sts.amazonaws.com` | `api://AzureADTokenExchange` |
| Deploy trust (subject) | `…:ref:refs/heads/main` | `…:ref:refs/heads/main` |
| Plan trust (subject) | `…:pull_request` | `…:pull_request` |
| Subject format | `repo:<owner>@<owner id>/<repo>@<repo id>:…` | same |

The subject is pinned to this repository by **name and numeric ID** (so a renamed, transferred or forked repo cannot assume the roles) and to either `main` or `pull_request`.

### Permissions

| Identity | Can |
| -------- | --- |
| AWS plan role | Read state, take/release lock files, read bucket/table/Lambda/API/IAM/secret **metadata**. Cannot write state, change resources, or read secret values. |
| AWS deploy role | Everything the plan role does, plus: write the AWS/Azure state files, manage the uploads bucket configuration, DynamoDB table settings, `studyvault-*` Lambdas, and API Gateway APIs; `iam:PassRole` for the two Lambda roles only. IAM access is **read-only**, and there is no `GetSecretValue`. |
| Azure plan identity | `Reader` on the resource group. |
| Azure deploy identity | `Contributor` and `Role Based Access Control Administrator` on the resource group; `Storage Blob Data Contributor` on the website storage account (to publish the site). |

> **Practical consequence:** the AWS deploy role cannot create or change IAM roles/policies or Secrets Manager resources. Changes to `iam.tf` or `secrets.tf` must be applied once from an administrator's machine, or the role's permissions must be extended.

### What the pipeline does

- **On pull requests:** frontend install, lint and build; backend checks; Terraform format check; Terraform plans for AWS and Azure using the plan identities.
- **On merge to `main`:** build the frontend, package both Lambdas, authenticate to AWS and Azure via OIDC, apply Terraform, and publish `frontend/dist` to the Azure static website.

Values the workflows need come from Terraform outputs (role ARNs, managed-identity client IDs) plus tenant/subscription IDs and the frontend `VITE_*` build variables, which are non-secret.

> Do not place AWS access keys, Azure client secrets, Entra client secrets or the Fernet key in the repository or in GitHub secrets.

---

## GA4 analytics

`react-ga4` is initialised once with `VITE_GA_MEASUREMENT_ID` and `send_page_view: false`. Page views are sent manually, so single-page navigation is counted once per view.

| Event | When | Parameters |
| ----- | ---- | ---------- |
| `page_view` | Switching between Dashboard, My Tasks and Study Materials | `page` (`/dashboard`, `/tasks`, `/materials`), `title` |
| `task_created` | After the API confirms task creation | `subject` (one of five fixed values) |
| `material_uploaded` | After the S3 upload succeeds | `file_type` (extension), `file_size_bytes` |

All tracking calls are wrapped in `try/catch`, so ad blockers or analytics errors never break the app. Task titles and file names are **not** sent.

**Checking it:** GA4 → Reports → **Realtime**, perform an action in the app, and look for the event within seconds. Standard reports can lag by hours.

---

## Security model and known limitations

**In place**

- Entra token validation on every request (signature, tenant, issuer, audience, expiry, scope); user data scoped by `PK = USER#<oid>`.
- Application-level encryption of task content; key in Secrets Manager, read via role.
- Private S3, SSE, public-access block, short-lived pre-signed uploads, least-privilege roles.
- Remote, versioned, encrypted and locked Terraform state.
- OIDC for deployments, with separate read-only plan identities, subject-pinned to this repository.
- Azure storage with shared-key access disabled.

**Known limitations**

- Upload size cannot be capped by a pre-signed `PUT`; oversized objects are flagged but retained.
- No malware scanning or content-type verification beyond the declared `Content-Type`.
- A single static Fernet key with no rotation mechanism.
- The API does not paginate DynamoDB queries (results are capped at one 1 MB page).
- No API Gateway–level authorizer, throttling or access logs; the Lambda does all validation.
- The CI deploy role cannot change IAM or Secrets Manager resources.
- Azure `Role Based Access Control Administrator` on the resource group is unconditioned.
- Uploaded materials cannot yet be opened or deleted from the UI (see roadmap).

---

## Troubleshooting

**CORS error when uploading from `localhost`**
API Gateway allows `http://localhost:5173`, but the S3 bucket's CORS rule only allows `studyvault_frontend_origin` and the Azure URL. Add the local origin to `aws_s3_bucket_cors_configuration.uploads` (for development) and apply.

**Sign-in works but API calls return 401 / 403**
`401` means an invalid or expired token (check tenant ID, audience and that the API registration issues the expected token version). `403` means a missing bearer token or missing `access_as_user` scope; verify API permissions are granted to the SPA registration.

**`AADSTS50011` / redirect-URI mismatch**
Register the exact `…/redirect.html` URI for each origin on the SPA registration.

**App fails at start with "Missing Microsoft Entra configuration"**
`VITE_ENTRA_TENANT_ID`, `VITE_ENTRA_FRONTEND_CLIENT_ID` or `VITE_ENTRA_API_SCOPE` is unset. For the deployed site they must be present at **build** time.

**`terraform plan` fails on `filebase64sha256`**
`backend/dist/api.zip` or `processor.zip` is missing. Build them first (see [packaging](#building-the-lambda-zips)).

**Unexpected Lambda updates in a local plan**
ZIP timestamps differ from CI's package. Rely on the pipeline's build.

**`terraform init` fails or a state lock remains**
Check the bucket, key and region, and that your credentials can reach the state bucket. An interrupted run can leave `terraform.tfstate.tflock` in S3; confirm no run is active before removing it.

**A task fails to load with "Unable to decrypt stored task data"**
The Fernet key in Secrets Manager differs from the one used to encrypt the item.

**An upload stays `UPLOADING`**
Check S3 → Properties → Event notifications, the processor's CloudWatch log group (`/aws/lambda/studyvault-file-processor`), and its IAM permissions. The UI shows `failed` with a size or processing error otherwise.

**No events in GA4**
The measurement ID must be set at build time. Disable ad/tracker blockers and check DebugView or Realtime.

---

## External configuration dependencies

Some configuration lives outside Terraform:

| Dependency | What to configure | Used by |
| ---------- | ----------------- | ------- |
| **Entra app registrations** | SPA registration with local and production `…/redirect.html` URIs; API registration exposing `access_as_user`, with the SPA granted that permission. | Tenant ID + API client ID → Terraform; tenant ID + SPA client ID + scope → frontend build. |
| **Fernet key value** | Generate and store in the Secrets Manager secret Terraform creates (see [Task encryption](#task-encryption)). | API Lambda. |
| **Terraform state bucket** | Created by `infra/bootstrap`; its name must match all three `backend.tf` files. | All Terraform configurations. |
| **Terraform input values** | Entra IDs, frontend origin, Azure subscription ID and deployer object ID (git-ignored `tfvars` or `TF_VAR_*`). | `infra/aws`, `infra/azure`. |
| **GA4 property** | Web data stream; copy the measurement ID. | `VITE_GA_MEASUREMENT_ID`. |
| **GitHub repository settings** | Repository variables for the workflows (role ARNs, client IDs, tenant/subscription IDs, frontend `VITE_*` values); OIDC subject claims must match the subjects pinned in Terraform. | Workflows, IAM/Azure trusts. |
| **Cloud accounts and bootstrap access** | An AWS account and Azure subscription; an administrator applies IAM/secret changes and the first deployment of the OIDC identities. | Initial setup. |

---

## Project scope and roadmap

StudyVault currently provides **study-task management**, **private study-material storage** and **event-driven file-integrity processing** across Azure, AWS and Entra, deployed by a secure OIDC pipeline.

**Planned:** open uploaded materials in the browser (pre-signed `GET`), delete materials (S3 object + record), server-enforced upload size limits, orphaned-upload cleanup.

**Out of scope for now:** document text extraction / OCR, AI summaries, antivirus scanning, sharing between users.
