## Error Handling / Common Errors

### Dynamic APIs are Asynchronous

Read [Dynamic APIs are Asynchronous](https://nextjs.org/docs/messages/sync-dynamic-apis) and run

```sh
npx @next/codemod@canary next-async-request-api .
```

Then commit

```sh
git commit -m "fix: sync dynamic APIs"
```

### Type errors in src/app/(payload)/

Do not edit any files in the `(payload)` folder, with the exception of `custom.scss` and `layout.tsx`. To address any type issues, consider upgrading Payload to the latest version. **CAUTION:** Verify that the project is already on the latest version of Payload before proceeding. Upgrading without this confirmation could introduce unexpected issues, so ensure the decision to upgrade is made carefully. If upgrading is not feasible, explore alternative solutions.

To update Payload, use the following command:

```sh
npx create-payload-app@latest
```

Then commit:

```sh
git commit -m "cms: fix ts errors in (payload)"
```

Ensure you add a message if an upgrade was actually made (i.e. the version changed).
