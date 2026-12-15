# evercollections.org

The marketing site for EverCollections at [evercollections.org](https://evercollections.org): what it is, how collectors add their pieces, and where to start. The application is at app.evercollections.org; the catalogs are at [catalog.evercollections.org](https://catalog.evercollections.org) and [moonlightmint.evercollections.org](https://moonlightmint.evercollections.org).

The site is static, built with Astro in `site/` and served by Cloudflare Workers from `site/dist`.

```sh
cd site
npm install
npm run dev      # local preview
npm run build    # type-check and build to dist/
npm run deploy   # build and publish to evercollections.org and www.evercollections.org
```

Pages:

- `/`: what EverCollections is, how it works, what is free, and where to start.
- `/age/`: why creating an account asks for the month and year you were born. The sign-in service links here.

Set `appOpen` in `site/src/site.ts` to `true` when the application opens to collectors; until then its buttons say it is opening soon, and the site asks not to be indexed.
