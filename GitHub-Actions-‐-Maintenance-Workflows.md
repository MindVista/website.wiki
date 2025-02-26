# Maintenance Workflows

This page covers workflows for automated maintenance tasks. For deployment-related workflows, refer to [Deployment Workflows](./GitHub-Actions-‐-Deployment-Workflows).

## Scheduled Workflows

### Backup Payload's PostgreSQL Database ([`backup.yml`](../blob/master/.github/workflows/backup-payload.yml))

- **Name**: Backup Payload / PostgreSQL Database
- **Description**: This workflow creates nightly backups of the PostgreSQL database and stores them in AWS S3.
- **Schedule**: Backups are made nightly at 03:42 EST.
- **More information**: See [PostgreSQL Backups with AWS S3](./Backups#postgresql-backups-with-aws-s3).
