# PostgreSQL Backups with AWS S3
> [!NOTE]
> Originally set up with [these instructions](https://joshstrange.com/2024/04/26/nightly-postgres-backups-via-github-actions/) on Friday, January 17, 2025.
>
> February 26, 2025: We have/are expanding past the scope of this article. This notice will be removed soon.

## Backups

- **Schedule**: Backups are made every half hour with Github Actions. See the [workflow](../blob/master/.github/workflows/backup-payload.yml).
- **Object status**: Objects are never modified. New objects are uploaded for each backup.
- **Default Storage Class**: S3 Standard
- **Lifecycle**:
    - Objects are transferred to Glacier Instant Retrieval 30 days after object creation
    - Objects are transferred to Glacier Deep Archive 120 days after object creation (30 days after transitioning to Instant Retrieval)
    - Objects expire after a decade (3650 days)
    - Noncurrent versions are permanently deleted 1 day after

<img width="1156" alt="Object lifecycle diagram as described above" src="https://github.com/user-attachments/assets/c7c11c04-9749-4ee3-9014-871c1bf41de1" />
