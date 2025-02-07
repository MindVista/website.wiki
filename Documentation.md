# Documentation

## Table of Contents

0. [General Guidelines](#general-guidelines)
    1. [Commit Guidelines](#conventional-commit-guidelines)
1. [Stack](#stack)
2. [Payload CMS](#payload-cms)
3. [Styling](#styling)
    1. [Colours](#colours)
    2. [Lexical Rich Text (Payload)](#payload-cms-lexical-rich-text)
4. [Layouts](#layouts)
5. [Routing and Rendering](#rendering)
    1. [Static Routes](#static-routing)
    2. [Dynamic Routes](#dynamic-routes)
    3. [Static Rendering](#static-rendering-aka-ssg-in-the-pages-router)
    4. [ISR](#incremental-static-regeneration-isr)
    5. [Dynamic Rendering](#dynamic-rendering-aka-ssr-in-the-pages-router)
6. [GitHub Actions](#github-actions)
    1. [Reusable Workflows](#reusable-workflows)
    2. [On Pull / PR](#on-pull--pr)
    3. [Scheduled Workflows](#scheduled-workflows)
7. [Search Engine Optimization](#search-engine-optimization-seo)
    1. [Pages](#pages)
        1. [Clubs and Resources](#clubs--resources)
8. [Integrations](#integrations)
    1. [Mailchimp](#mailchimp)
9. [Error Handling / Common Errors](#error-handling--common-errors)
10. [Backups](#postgresql-backups-with-aws-s3)
11. [Favicon](#favicon)
12. [Archived Documentation](#archived-documentation)

## Stack

- Payload CMS
- Next.js
- Tailwind CSS
- Neon Serverless Postgres

Not all dependencies are listed above. Run `npm list` for all dependencies.

## Payload CMS

This project runs on [Payload CMS](https://payloadcms.com/docs/getting-started/what-is-payload).

### Versioning and Drafts

Unless explicitly stated below, a collection does not allow for versioning nor drafting. (Note that drafting is dependent on versioning being enabled.)

- there's nothing here cause there ain't no collections allowing versioning nor drafting

## Styling

### Colours

[Tailwind CSS](https://tailwindcss.com/docs) is used for styling. See the [config](./tailwind.config.js) for colours defined in [src/global.css](src/global.css). Attempt to always use colours defined in these files.

### Payload CMS' Lexical Rich Text

See Tailwind CSS' [Typography plugin](https://github.com/tailwindlabs/tailwindcss-typography) for a set of prose classes to style Rich Text from Payload.

## Rendering

### Static Routing

All routes are statically generated on build, by default. If a page is not mentioned below as dynamically routed, it is statically routed (caution as the below is currently a WIP).

### Dynamic Routes

Coming soon...in the meantime, see Next.js' documentation on [Dynamic Routing](https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes).

### Static Rendering (aka SSG in the Pages router)

Coming soon...in the meantime, see Next.js' documentation on [Static Rendering](https://nextjs.org/docs/app/building-your-application/rendering/server-components#static-rendering-default).

### Incremental Static Regeneration (ISR)

Coming soon...in the meantime, see Next.js' documentation on [ISR](https://nextjs.org/docs/app/building-your-application/data-fetching/incremental-static-regeneration).

### Dynamic Rendering (aka SSR in the Pages router)

Coming soon...in the meantime, see Next.js' documentation on [Dynamic Rendering](https://nextjs.org/docs/app/building-your-application/rendering/server-components#dynamic-rendering).

## Search Engine Optimization (SEO)

### Pages

SEO titles and meta descriptions for each page are pulled from Payload's `Pages` collection.

Metadata is exported as such in each page's code:

```tsx
import { Metadata } from "next";
import { getPageFromCMS } from "@/lib/getPageFromCMS";

export async function generateMetadata(): Promise<Metadata> {
    const page = await getPageFromCMS("page-slug-here");
    return {
        ...(page && {
            title: page.title,
            description: page.seoDescription,
        }),
    };
}
```

#### Clubs & Resources

SEO title and description are respectively pulled from the `title` and `description` fields of Payload's `Clubs` or `Resources` collection.

## Integrations

### Mailchimp

API keys are secured server-side with Next.js' server components. See [Mailchimp's stance on API key security](https://mailchimp.com/help/about-api-keys/#api+key+security). See Mailchimp's [documentation](https://mailchimp.com/developer/marketing/api/) for more.

#### To add a subscriber

Use `addListMember(email_address: string)` from [addMailchimpSubscriber.ts](src/lib/addMailchimpSubscriber.ts).

#### Removing subscribers

Please ARCHIVE subscribers. Do not permanently delete a user unless they have requested their data deleted. If a user is permanently deleted; they will not be able to resubcribe with the same email using our newsletter form.

See this [StackOverflow explanation](https://stackoverflow.com/a/52376496/) and Mailchimp's [official documentation](https://mailchimp.com/help/delete-contacts/#Archive_vs._Remove).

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

## PostgreSQL Backups with AWS S3

Originally set up with [these instructions](https://joshstrange.com/2024/04/26/nightly-postgres-backups-via-github-actions/) on Friday, January 17, 2025.

### Backups

- **Schedule**: Backups are made nightly at 03:42 EST with Github Actions. See the [workflow]().
- **Lifecycle**:
    - Current versions of objects will be [expired](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-expire-general-considerations.html) 30 days after object creation.
    - Noncurrent versions of objects will be [permanently deleted](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html) after 90 days; 10 of the newest noncurrent versions are retained.

## Favicon

All related files:

- [public/web-app-manifest-192x192.png](public/web-app-manifest-192x192.png)
- [public/web-app-manifest-512x512.png](public/web-app-manifest-512x512.png)
- [src/app/apple-icon.png](src/app/apple-icon.png)
- [src/app/favicon.ico](src/app/favicon.ico)
- [src/app/icon.svg](src/app/icon.svg)
- [src/app/manifest.json](src/app/manifest.json)


