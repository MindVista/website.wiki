# Deployment Workflows

This page covers workflows for deployments and PR checks. For maintenance workflows like backups, refer to [Maintenance Workflows](./GitHub-Actions-‐-Maintenance-Workflows).

## Core Workflows

### Deploy ([`deploy.yml`](../blob/master/.github/workflows/deploy.yml))

- **Triggers**: Push to any branch, manual workflow dispatch
- **Purpose**: Handles all deployments and commit validation for repository branches
- **Key Features**:
    - Uses GitHub environments (`production`/`development`)
    - Concurrency groups to cancel outdated deployments
    - Automatic environment selection based on branch
    - Sets deployment URL for PR linking
- **Flow**:
    1. Lint commits
    2. Deploy to appropriate environment:
        - master branch → production
        - other branches → development

### PR Checks ([`pr-checks.yml`](../blob/master/.github/workflows/pr-checks.yml))

- **Triggers**: Pull request to any branch
- **Purpose**: Validates commits for PRs from forks
- **Key Features**:
    - Only runs commit linting for PRs from forks
    - Skips linting for PRs from repository branches (already done by deploy.yml)
    - Works with GitHub's automatic deployment linking
- **Flow**:
    1. Check if PR is from fork
    2. If from fork: Lint commits
    3. If from repository: Skip (commits already linted by deploy.yml)

## Reusable Workflows

### Vercel Deploy ([`vercel-deploy.yml`](../blob/master/.github/workflows/vercel-deploy.yml))

- **Type**: Reusable workflow
- **Purpose**: Handles Vercel deployments
- **Features**:
    - Supports both production and preview deployments
    - Pulls environment information
    - Builds and deploys project artifacts
    - Returns deployment URL

### CommitLint ([`lint-commits.yml`](../blob/master/.github/workflows/lint-commits.yml))

- **Type**: Reusable workflow
- **Purpose**: Validates commit messages
- **Usage**: Called by both deploy and PR workflows

## Deployment Strategy

### Production Deployments

- Triggered by pushes to master
- Requires clean commit history (checked by deploy.yml)
- Uses production environment
- Cancels outdated deployments via concurrency
- Full build and deploy process

### Preview Deployments

- Created by push to non-master branch
- Requires clean commit history (checked by deploy.yml)
- Uses development environment
- Linked to PRs automatically by GitHub

## Environment Structure

```
environments/
├── production/    # production deployments (master branch)
└── development/   # preview deployments (all other branches)
```

## Efficiency

### Concurrency

- Each branch has its own deployment group
- In-progress deployments cancelled when new commits pushed
- Prevents queue buildup and resource waste

### PR Integration

- Intelligent commit validation:
    - Repository branches: Validated on push by deploy.yml
    - Fork PRs: Validated by pr-checks.yml
    - No duplicate validation
- Automatic preview handling:
    - Preview created on branch push
    - GitHub automatically links preview to PR
- Clear deployment status in PR checks
- Automatic URL linking

## Usage Examples

### Direct Development

1. Push to feature branch

    ```
    → deploy.yml
      - Runs commit lint
      - Creates preview in development environment
    ```

2. Merge to master
    ```
    → deploy.yml
      - Runs commit lint
      - Creates production deployment
    ```

### Pull Request Flow

1. From Repository Branch

    ```
    → deploy.yml (on push)
      - Runs commit lint
      - Creates preview deployment
    → pr-checks.yml (on PR)
      - Skips commit lint (already done)
    ```

2. From Fork
    ```
    → pr-checks.yml (on PR)
      - Runs commit lint
    ```
    - Uses deployment from deploy.yml if available

## References

- [GitHub Actions Events](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)
- [GitHub Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [GitHub Reusable Workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
- [GitHub Environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [GitHub Actions Concurrency](https://docs.github.com/en/actions/using-jobs/using-concurrency)
- [Vercel CLI](https://vercel.com/docs/cli)
