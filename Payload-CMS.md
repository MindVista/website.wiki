# Payload CMS

This project runs on [Payload CMS](https://payloadcms.com/docs/getting-started/what-is-payload).

## Versioning and Drafts

Unless explicitly stated below, a collection does not allow for versioning nor drafting. (Note that drafting is dependent on versioning being enabled.)

- there's nothing here cause there ain't no collections allowing versioning nor drafting

## Permissions
All roles and permissions are defined in [`access.ts`](../src/lib/access.ts).
### Roles
#### "Console"
`denyAccess` and `denyAccessField` prevent access to everyone. It effectively blocks a collection/field from being modified on Payload.

#### Admin
Admins have access to modify anything not marked with `denyAccess` or `denyAccessField`.
#### Content Editor
At this time, content editors and admins have the same permissions. Content editors are planned to be denied access to modify French locale.
#### Content Editor (fr)
Planned to have access to modify only French locale.