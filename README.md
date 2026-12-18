# OG Image preview returns 404 after navigation

Reproduction for [nuxt-modules/og-image#878](https://github.com/nuxt-modules/og-image/issues/878).
Based on the [basic Takumi example](https://github.com/nuxt-modules/og-image/tree/main/examples/basic-takumi)
with two pages, Nuxt SEO and `zeroRuntime: true`.

## Run locally

Tested with Node 24 and pnpm 12.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

1. Open http://localhost:3000/ and click **Resources** to navigate via NuxtLink.
2. Without reloading, open Nuxt DevTools (Shift + Alt + D).
3. Open the OG Image playground and refresh the preview.

The preview should show the Resources card. Instead the resolver returns a 404.

## Check the resolver directly

With the dev server running, open these URLs or run the commands below.

```sh
curl -sSL -D - http://localhost:3000/_og/r/resources.png -o /dev/null
curl -i http://localhost:3000/_og/r/resources.json
```

The PNG request redirects to `/_og/d/...` and returns HTTP 200 with `image/png`.
The JSON request tries to fetch a page named `/resources.json` and returns HTTP 404.

```text
[Nuxt OG Image] Failed to fetch /resources.json: [GET] "/resources.json": 404 Page not found: /resources.json
```
