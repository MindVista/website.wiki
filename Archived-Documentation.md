For documentation which may no longer be relevant.

# Table of Contents
- [Conventional Commit Guidelines](./%5BArchived%5D-Conventional-Commits-Guideline) (deprecated in [#172](https://github.com/MindVista/website/pull/172))
# Other

### Bulk Importing to Payload

To (re)import **club** or **resource tags**, modify the `json` files located in [scripts/bulkUpload/tagData/](scripts/bulkUpload/tagData/), then run:

```sh
payload run scripts/bulkUpload/bulkUploadTags.ts <club|resource>
```

To (re)import **clubs** or **resources**, modify the `json` files located in [scripts/bulkUpload/entityData/](scripts/bulkUpload/entityData/), then run:

```sh
payload run scripts/bulkUpload/bulkUploadClubs.ts
# or
payload run scripts/bulkUpload/bulkUploadResources.ts
```