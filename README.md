StudyVault — Multicloud Study Planner
StudyVault is a cloud-backed study planner for managing study tasks and storing course materials. It demonstrates a multicloud architecture in which the React frontend is hosted on Microsoft Azure, while the application API, database, private file storage, application secret, and event-driven file processor run on Amazon Web Services (AWS).

Users authenticate through Microsoft Entra ID. The frontend obtains a delegated access token and sends it to the backend API, which validates the token before accessing the signed-in user's data.
Live deployment
Component	URL / configuration
StudyVault frontend	Open the application
Backend API	https://avqpu0viph.execute-api.eu-north-1.amazonaws.com
Source repository	yavuzhanglr/studyvault-multicloud
AWS region	eu-north-1
Azure region	swedencentral


The deployed frontend is configured to call the AWS API over HTTPS. The API's CORS configuration allows the production frontend origin and the local Vite development origin (http://localhost:5173).
Architecture
```mermaid
flowchart TD
    Student[Student / Browser]
    Entra[Microsoft Entra ID]
    Frontend[Azure Storage Static Website<br/>React + Vite + MSAL + GA4]
    Gateway[Amazon API Gateway<br/>HTTP API]
    API[AWS Lambda<br/>studyvault-api]
    DB[(Amazon DynamoDB<br/>studyvault-data)]
    S3[(Private Amazon S3<br/>Study materials)]
    Secret[AWS Secrets Manager<br/>Fernet key]
    Processor[AWS Lambda<br/>studyvault-file-processor]

    Student --> Frontend
    Frontend <-->|Sign-in and access token| Entra
    Frontend -->|HTTPS + Bearer token| Gateway
    Gateway --> API
    API --> DB
    API --> Secret
    API -->|Creates short-lived upload URL| S3
    Frontend -->|Direct pre-signed PUT upload| S3
    S3 -->|ObjectCreated:Put event| Processor
    Processor -->|Reads object and calculates SHA-256| S3
    Processor -->|Updates processing metadata| DB
```
Main components
Layer	Service	Responsibility
Frontend	Azure Storage static website	Hosts the React application and static assets.
Identity	Microsoft Entra ID	Authenticates users and issues delegated access tokens for the StudyVault API.
API	Amazon API Gateway HTTP API	Provides the HTTPS API endpoint and forwards requests to Lambda.
Application backend	AWS Lambda (studyvault-api)	Validates access tokens and handles task, file-metadata, and upload-URL operations.
Database	Amazon DynamoDB (studyvault-data)	Stores user-scoped tasks and uploaded-file metadata.
Object storage	Private Amazon S3 bucket	Stores study materials. The browser uploads files using short-lived pre-signed URLs.
Event processing	AWS Lambda (studyvault-file-processor)	Processes S3 object-created events, checks file size, calculates SHA-256, and updates file status.
Application secret	AWS Secrets Manager	Stores the Fernet key used to encrypt task titles and subjects.
Analytics	Google Analytics 4	Tracks page views and selected application events.


Main request flows
Authentication and task management
1. A user signs in through Microsoft Entra ID.
2. The frontend requests a delegated access token for the StudyVault API.
3. The frontend calls API Gateway with the token in the Authorization: Bearer header.
4. The API Lambda validates the token's signature, issuer, audience, expiry, tenant, and required delegated scope.
5. The API uses the authenticated Entra user identifier to scope that user's records in DynamoDB.
Study-material upload and event processing
1. The frontend asks the API for a pre-signed S3 upload URL.
2. The API creates the associated file metadata and returns a short-lived upload URL.
3. The browser uploads the file directly to the private S3 bucket; AWS credentials are not exposed to the browser.
4. S3 emits an ObjectCreated:Put event, which invokes the file-processor Lambda.
5. The processor checks the uploaded object's size, calculates its SHA-256 digest, and updates the file record in DynamoDB to PROCESSED or FAILED.
Features
- Microsoft Entra ID sign-in and sign-out.
- User-specific study-task creation, completion, deletion, and persistence.
- Study-material uploads for PDF, TXT, DOCX, and PPTX files.
- Browser-side upload limit of 20 MB.
- Private S3 object storage using short-lived pre-signed upload URLs.
- S3 event-triggered file processing and SHA-256 integrity metadata.
- Application-level encryption of task titles and subjects using Fernet, with the encryption key stored in AWS Secrets Manager.
- Google Analytics 4 page-view tracking and custom events (task_created and material_uploaded).
- Azure + AWS infrastructure provisioned with Terraform.
- GitHub Actions validation, pull-request Terraform plans, and OIDC-based deployment.
Current file-processing scope: the processor validates file size and records a SHA-256 digest and processing status. It does not currently extract document text, provide OCR, generate AI summaries, or perform antivirus scanning. The current uploaded-material workflow supports upload and status tracking; document preview/download and deletion are not implemented in the API/UI at this stage.

Technology stack
Area	Technologies
Frontend	React 19, Vite 8, JavaScript, MSAL, react-ga4
Backend	Python 3.12, AWS Lambda, API Gateway HTTP API
Database	Amazon DynamoDB
Object storage	Amazon S3
Secrets	AWS Secrets Manager
Cloud hosting	Azure Storage static website
Identity	Microsoft Entra ID, JWT validation with PyJWT and Microsoft signing keys
Encryption / integrity	Fernet (cryptography), SHA-256
Infrastructure as code	Terraform 1.11 or later
CI/CD	GitHub Actions, AWS OIDC federation, Azure workload identity federation
Analytics	Google Analytics 4


Repository structure
.
├── .github/
│   └── workflows/
│       ├── ci.yml                 # Pull-request checks and Terraform plans
│       └── deploy.yml             # Deployment workflow for main
├── backend/
│   ├── api/
│   │   ├── handler.py             # API Lambda handler
│   │   └── requirements.txt       # API Lambda Python dependencies
│   ├── processor/
│   │   └── handler.py             # S3 event processor Lambda handler
│   └── dist/                      # Generated Lambda deployment archives
├── docs/                          # Project documentation and supporting material
├── frontend/
│   ├── src/                       # React application source
│   ├── redirect.html              # Entra authentication redirect page
│   ├── package.json
│   └── package-lock.json
├── infra/
│   ├── bootstrap/                 # Terraform state bucket resources
│   ├── aws/                       # API, Lambda, DynamoDB, S3, IAM and Secrets Manager
│   └── azure/                     # Resource group, static website and GitHub OIDC identities
└── README.md
Generated ZIP files in backend/dist/ are deployment artifacts. They are built by the deployment workflow rather than treated as application source code.
Run the frontend locally
Prerequisites
- Node.js 22 and npm.
- A Microsoft Entra frontend application registration configured as a single-page application.
- A Microsoft Entra API application registration exposing the delegated access_as_user scope.
- Access to the deployed StudyVault API, or an independently deployed backend.
1. Install dependencies
From the repository root:
cd frontend
npm ci
2. Configure frontend environment variables
Create frontend/.env.local. Use the values from your own Entra app registrations and GA4 property:
VITE_API_BASE_URL=https://avqpu0viph.execute-api.eu-north-1.amazonaws.com
VITE_ENTRA_TENANT_ID=<MICROSOFT_ENTRA_TENANT_ID>
VITE_ENTRA_FRONTEND_CLIENT_ID=<FRONTEND_APP_CLIENT_ID>
VITE_ENTRA_API_SCOPE=api://<API_APP_CLIENT_ID>/access_as_user
VITE_GA_MEASUREMENT_ID=<GA4_MEASUREMENT_ID>
Register the local redirect URI in the frontend Entra app registration:
http://localhost:5173/redirect.html
The application derives its redirect URI from the current origin and uses /redirect.html. Add the production redirect URI to the same Entra registration for the deployed website.

Important: Vite exposes VITE_* values to the browser bundle. They are public configuration values, not secrets. Never put client secrets, passwords, private keys, AWS credentials, or the Fernet encryption key in this file.
3. Start the development server
From the frontend directory:
npm run dev
Open the local URL printed by Vite (normally http://localhost:5173) and sign in with an account authorized to use the Entra application.
4. Run frontend checks
From the frontend directory:
npm run lint
npm run build
Alternatively, run these from the repository root:
npm run lint --prefix frontend
npm run build --prefix frontend
The local frontend uses the API URL in VITE_API_BASE_URL. When using the deployed API, the local origin must be included in API Gateway's CORS configuration.
Backend configuration
The API Lambda dependencies are listed in backend/api/requirements.txt and include:
- PyJWT[crypto]
- cryptography
The AWS SDK is available through the Lambda Python runtime.

Terraform configures the API Lambda with environment variables including:
Variable	Purpose
TASKS_TABLE	DynamoDB table used for task and file metadata.
UPLOAD_BUCKET	Private S3 bucket used for uploaded materials.
TENANT_ID	Microsoft Entra tenant expected by the API.
API_CLIENT_ID	Audience/client identifier expected in the API access token.
REQUIRED_SCOPE	Delegated API scope required for access.
ALLOWED_ORIGIN	Frontend origin allowed by the application configuration.
TASK_ENCRYPTION_SECRET_ARN	ARN of the Fernet key secret in AWS Secrets Manager.


The file-processor Lambda uses TASKS_TABLE and is invoked by S3 object-created notifications.
Task encryption
The API Lambda retrieves the Fernet key from AWS Secrets Manager through its execution role. The key is not sent to the frontend or written to application logs. New task titles and subjects are encrypted before they are stored in DynamoDB and decrypted by the API when task data is returned. The handler also supports older records created before application-level encryption was introduced.
Terraform and infrastructure deployment
Terraform is organized into three configurations:
- infra/bootstrap creates the S3 bucket used for Terraform state, including versioning, server-side encryption, and public-access blocking.
- infra/aws provisions the API Gateway API, Lambda functions, DynamoDB table, private uploads bucket, IAM roles and policies, Secrets Manager secret, and AWS GitHub Actions OIDC roles.
- infra/azure provisions the Azure resource group and static website hosting, plus the managed identities, federated credentials, and role assignments used by GitHub Actions.
Remote state
The configurations use separate keys in the Terraform state bucket:
Configuration	State key
Bootstrap	studyvault/bootstrap/terraform.tfstate
AWS	studyvault/aws/terraform.tfstate
Azure	studyvault/azure/terraform.tfstate


The S3 backend is configured for encryption and native state locking with use_lockfile = true. The bootstrap configuration creates the bucket that the other configurations depend on. For a new environment, create the state bucket first and migrate the bootstrap state to its remote key once the bucket is available. Do not commit local state files or share state keys between independent deployments.
Existing deployment: the backend configuration in this repository is tied to the StudyVault environment. Before using this repository for a separate deployment, create a dedicated state bucket and update the backend configuration. Never point two deployments at the same state keys.

Initialize and inspect Terraform plans
Configure AWS credentials for the account and region that own the state bucket. Configure Azure authentication as required by the AzureRM provider. From the repository root, initialize and inspect each configuration:
terraform -chdir=infra/bootstrap init
terraform -chdir=infra/bootstrap plan

terraform -chdir=infra/aws init
terraform -chdir=infra/aws plan

terraform -chdir=infra/azure init
terraform -chdir=infra/azure plan
Review every plan before applying changes. The AWS Terraform configuration calculates Lambda source_code_hash values from the ZIP files in backend/dist. GitHub Actions builds these archives in its Linux runner using a controlled packaging process. Locally generated ZIPs can have different hashes, so inspect any proposed Lambda package update carefully and use the deployment workflow for normal application releases.
External configuration dependencies
Some integrations require configuration in their respective service consoles or GitHub repository settings:
- Microsoft Entra ID: frontend and API app registrations, the exposed delegated access_as_user scope, and local/production redirect URIs. The tenant and application identifiers are supplied to the frontend build and Terraform configuration.
- Google Analytics 4: a GA4 property and its measurement ID, supplied as VITE_GA_MEASUREMENT_ID.
- GitHub repository settings: repository variables used by the workflows. AWS IAM roles, Azure managed identities, federated credentials, and cloud-side role assignments are provisioned through Terraform.
These are integration and repository configuration dependencies, not additional application compute or storage services.
CI/CD with GitHub Actions
The repository uses two workflows.
ci.yml — pull-request validation
For pull requests targeting main, the workflow runs:
1. Frontend dependency installation, linting, and production build.
2. Backend dependency installation and Python compilation checks for both Lambda handlers.
3. Terraform formatting checks for the AWS and Azure configurations.
4. AWS and Azure Terraform plans using dedicated pull-request identities and OIDC federation, subject to the workflow's trust conditions.
The pull-request plan identities are separate from the deployment identities and are intended for validation, not application deployment.
deploy.yml — deployment from main
A push to main or a manual workflow dispatch triggers deployment. The workflow:
1. Builds the React frontend using the configured Vite variables.
2. Packages the Python 3.12 API and file-processor Lambda functions.
3. Authenticates to AWS and Azure using GitHub OIDC federation.
4. Applies the Terraform configurations.
5. Publishes the built frontend to Azure Storage static website hosting.
Cloud authentication uses short-lived federated credentials rather than long-lived AWS access keys or Azure client secrets stored in GitHub.

For an example of the pull-request process, see the merged AWS deployment-permission pull request. The repository's GitHub Actions page contains the validation and deployment run history.
Analytics
The frontend initializes Google Analytics 4 using VITE_GA_MEASUREMENT_ID. It tracks page views as users navigate between the Dashboard, My Tasks, and Study Materials sections. It also sends the following custom events:
Event	Trigger
task_created	A task is successfully created through the API.
material_uploaded	A study material is successfully uploaded.


Analytics failures are handled separately so they do not interrupt normal application operations.
Security considerations
- Authentication: the API requires a Microsoft Entra bearer token and validates its signature, issuer, audience, expiry, tenant, and required delegated scope.
- User isolation: DynamoDB operations are scoped using the authenticated Entra user identifier.
- Private uploads: the S3 uploads bucket blocks public access. The browser receives short-lived pre-signed URLs rather than AWS credentials.
- Secret management: the Fernet key is stored in AWS Secrets Manager and accessed by the API Lambda execution role.
- Application encryption: task titles and subjects are encrypted before being stored in DynamoDB.
- Infrastructure state: Terraform state is stored remotely with encryption, versioning, and locking. State files and backups must not be committed to Git.
- Frontend configuration: VITE_* values are compiled into browser code and must never contain confidential credentials.
- CI/CD identity: GitHub Actions uses AWS and Azure OIDC federation rather than static cloud access keys.
Troubleshooting
The browser reports a CORS error during local development

Confirm that Vite is running at http://localhost:5173 and that this exact origin is included in the API Gateway HTTP API CORS configuration. If Vite selects another port, update the allowed origin and apply the corresponding Terraform change.

Microsoft sign-in succeeds, but API calls return 401 or 403

Check the requested delegated scope, tenant ID, API application client ID, token audience, and Entra app registration configuration. A 401 generally indicates that the token is missing, invalid, or expired. A 403 can indicate a tenant or scope mismatch, or an authenticated user who does not satisfy the API's authorization requirements.

Terraform proposes unexpected Lambda package changes

Compare the locally generated ZIP packages with the deployed Lambda package hashes. The GitHub Actions workflow builds packages in a controlled Linux environment. Do not apply an unexpected Lambda package update just to clear a local plan difference.

An uploaded file remains in a processing state

Check the S3 object-created notification, the file-processor Lambda's CloudWatch logs, the processor's DynamoDB permissions, and the file metadata record. The expected terminal status is PROCESSED or FAILED.
Demo video
The project demonstration should cover the application, the upload-triggered Lambda processing flow, GA4 custom events, the Azure and AWS resources, Terraform, GitHub Actions, and secret management.
<!-- Add the unlisted YouTube, OneDrive, or Google Drive recording link here before submission. -->Cost and future work
The deployed application uses managed and serverless services, but cloud usage can still incur charges depending on storage, requests, logs, data transfer, and resource configuration. Review the AWS and Azure cost dashboards regularly and remove resources that are no longer needed in temporary environments.

Potential extensions include document text extraction, OCR, AI-generated study summaries, malware scanning, and secure document preview and deletion workflows.
