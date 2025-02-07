# Documentation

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

## Integrations

### Mailchimp

API keys are secured server-side with Next.js' server components. See [Mailchimp's stance on API key security](https://mailchimp.com/help/about-api-keys/#api+key+security). See Mailchimp's [documentation](https://mailchimp.com/developer/marketing/api/) for more.

#### To add a subscriber

Use `addListMember(email_address: string)` from [addMailchimpSubscriber.ts](src/lib/addMailchimpSubscriber.ts).

#### Removing subscribers

Please ARCHIVE subscribers. Do not permanently delete a user unless they have requested their data deleted. If a user is permanently deleted; they will not be able to resubcribe with the same email using our newsletter form.

See this [StackOverflow explanation](https://stackoverflow.com/a/52376496/) and Mailchimp's [official documentation](https://mailchimp.com/help/delete-contacts/#Archive_vs._Remove).

## Favicon

All related files:

- [public/web-app-manifest-192x192.png](public/web-app-manifest-192x192.png)
- [public/web-app-manifest-512x512.png](public/web-app-manifest-512x512.png)
- [src/app/apple-icon.png](src/app/apple-icon.png)
- [src/app/favicon.ico](src/app/favicon.ico)
- [src/app/icon.svg](src/app/icon.svg)
- [src/app/manifest.json](src/app/manifest.json)


