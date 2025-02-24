# GitHub Actions

Read more on [events that trigger workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows).

## Reusable Workflows

### Vercel Production Deployment

- **Name**: Vercel Production Deployment
- **File**: [`vercel-deploy-prod.yml`](../blob/master/.github/workflows/vercel-deploy-prod.yml)
- **Description**: This reusable workflow is designed for deploying to the Vercel production environment from the master branch.
- **Triggers**:
    - `workflow_dispatch`: Allows manual triggering from GitHub's UI.
    - `workflow_call`: Allows the workflow to be called by other workflows.

### Vercel Preview Deployment
- **Name**: Vercel Preview Deployment
- **File**: [`vercel-deploy-preview.yml`](../blob/master/.github/workflows/vercel-deploy-preview.yml)
- **Description**: Exact same as [Vercel Production Deployment](#vercel-production-deployment) but for preview on non-master branches.
- **Triggers**:
    - `workflow_dispatch`: Allows manual triggering from GitHub's UI.
    - `workflow_call`: Allows the workflow to be called by other workflows.

### CommitLint

- **Name**: CommitLint
- **File**: [`commitlint.yml`](../blob/master/.github/workflows/commitlint.yml)
- **Description**: This reusable workflow is used for commit linting to ensure commit messages adhere to the conventional commit guidelines.
- **Triggers**:
    - `workflow_call`: This workflow can be called by other workflows.

## On Pull / PR

### Lint, Build, and Deploy (Production)

- **Name**: Lint, Build, and Deploy (Production)
- **File**: [`deploy-master.yml`](../blob/master/.github/workflows/deploy-master.yml)
- **Description**: This workflow automates the process of linting, building, and deploying to Vercel for the master branch.
- **Triggers**:
    - [`push`](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#push): Triggered on pushes to the `master` branch (includes PR merges into `master`)
    - [`pull_request`](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#pull_request): Triggered on pull requests to the `master` branch
- **Jobs**:
    - **commitlint**:
        - Uses the reusable workflow [`commitlint.yml`](../blob/master/.github/workflows/commitlint.yml) to validate commit messages.
    - **deploy**:
        - Depends on the `commitlint` job, ensuring that commit linting must pass before deployment.
        - Uses the reusable workflow [`vercel-deploy-prod.yml`](../blob/master/.github/workflows/vercel-deploy-prod.yml) to deploy to Vercel production.

### Lint, Build, and Deploy (Preview)

- **Name**: Lint, Build, and Deploy (Preview)
- **File**: [`deploy-preview.yml`](../blob/master/.github/workflows/deploy-preview.yml)
- **Description**: Exact same as [Lint, Build, and Deploy (Production)](#lint-build-and-deploy-production) but for preview on non-master branches.
- **Triggers**:
    - [`push`](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#push): Triggered on pushes to any non-`master` branch (includes PR merges into said branch)
    - [`pull_request`](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#pull_request): Triggered on pull requests to any non-`master` branch
- **Jobs**:
    - **commitlint**:
        - Uses the reusable workflow [`commitlint.yml`](../blob/master/.github/workflows/commitlint.yml) to validate commit messages.
    - **deploy**:
        - Depends on the `commitlint` job, ensuring that commit linting must pass before deployment.
        - Uses the reusable workflow [`vercel-deploy-preview.yml`](../blob/master/.github/workflows/vercel-deploy-preview.yml) to deploy to Vercel preview.

## Scheduled Workflows

### Backup Payload / PostgreSQL Database

- **Name**: Backup Payload / PostgreSQL Database
- **File**: [`backup.yml`](../blob/master/.github/workflows/backup.yml)
- **Description**: This workflow creates nightly backups of the PostgreSQL database and stores them in AWS S3.
- **Schedule**: Backups are made nightly at 03:42 EST.
- **More information**: See [PostgreSQL Backups with AWS S3](#postgresql-backups-with-aws-s3).
