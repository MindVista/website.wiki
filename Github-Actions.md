## GitHub Actions

### Reusable Workflows

#### Vercel Production Deployment

- **Name**: Vercel Production Deployment
- **File**: [`vercel-deploy-prod.yml`](../blob/master/.github/workflows/vercel-deploy-prod.yml)
- **Description**: This reusable workflow is designed for deploying to the Vercel production environment.
- **Triggers**:
    - `workflow_dispatch`: Allows manual triggering from GitHub's UI.
    - `workflow_call`: Allows the workflow to be called by other workflows.
- **Jobs**:
    - **Deploy-Production**:
        - **Runs on**: `ubuntu-latest`
        - **Steps**:
            1. **Checkout Code**: Uses `actions/checkout@v4` to checkout the repository code.
            2. **Install Vercel CLI**: Installs the latest version of the Vercel CLI.
            3. **Pull Environment Information**: Pulls Vercel environment information for production.
            4. **Build Project Artifacts**: Builds the project artifacts for production.
            5. **Deploy to Vercel**: Deploys the prebuilt project artifacts to Vercel production.

#### CommitLint

- **Name**: CommitLint
- **File**: [`commitlint.yml`](../blob/master/.github/workflows/commitlint.yml)
- **Description**: This reusable workflow is used for commit linting to ensure commit messages adhere to the conventional commit guidelines.
- **Triggers**:
    - `workflow_call`: This workflow can be called by other workflows.
- **Jobs**:
    - **commitlint**:
        - **Name**: Lint Commits
        - **Runs on**: `ubuntu-latest`
        - **Steps**:
            1. **Checkout Code**: Uses `actions/checkout@v4` to checkout the repository code with full history to access all commits.
            2. **Set up Node.js**: Uses `actions/setup-node@v4` to set up the Node.js environment with the latest LTS version.
            3. **Print Versions**: Prints the versions of Git, Node.js, npm, and commitlint.
            4. **Install Dependencies**: Installs project dependencies using `npm ci`.
            5. **Validate Commits**: Uses `npx commitlint` to validate commit messages between the current and previous commits.

### On Pull / PR

#### Lint Commits on Non-Master Branches

- **Name**: Lint Commits on Non-Master Branches
- **File**: [`commitlint-other-branches.yml`](../blob/master/.github/workflows/commitlint-other-branches.yml)
- **Description**: Enforces conventional commits on non-master branches
- **Triggers**: Push or PR on any branch except master
- **Jobs**:
    - **commitlint**:
        - Uses the reusable workflow [`commitlint.yml`](../blob/master/.github/workflows/commitlint.yml) to validate commit messages.

#### Lint, Build, and Deploy to Vercel

- **Name**: Lint, Build, and Deploy to Vercel
- **File**: [`deploy-master.yml`](../blob/master/.github/workflows/deploy-master.yml)
- **Description**: This workflow automates the process of linting, building, and deploying to Vercel for the master branch.
- **Triggers**:
    - `push`: Triggered on pushes to the `master` branch (includes PR merges into `master`)
- **Jobs**:
    - **commitlint**:
        - Uses the reusable workflow [`commitlint.yml`](../blob/master/.github/workflows/commitlint.yml) to validate commit messages.
    - **deploy**:
        - Depends on the `commitlint` job, ensuring that commit linting must pass before deployment.
        - Uses the reusable workflow [`vercel-deploy-prod.yml`](../blob/master/.github/workflows/vercel-deploy-prod.yml) to deploy to Vercel production.

### Scheduled Workflows

#### Backup Payload / PostgreSQL Database

- **Name**: Backup Payload / PostgreSQL Database
- **File**: [`backup.yml`](../blob/master/.github/workflows/backup.yml)
- **Description**: This workflow creates nightly backups of the PostgreSQL database and stores them in AWS S3.
- **Schedule**: Backups are made nightly at 03:42 EST.
- **More information**: See [PostgreSQL Backups with AWS S3](#postgresql-backups-with-aws-s3).
