# Archive Website Template

Use this template to publish a Minecraft archive and dictionary. Set your site's name,
logo, repository, base path and embed namespace in `lib/siteConfig.ts`.

## Run locally

```sh
npm ci
npm run dev
```

The first run downloads the archive indexes and builds thumbnails. Run `npm run images`
to refresh them. `SKIP_PREVIEW_DOWNLOAD=1` skips thumbnail generation and still updates
the indexes. `npm run build` exports the site to `out/`.

## Embed in another application

Archive files with a supported format open in Crea in a new tab. Embed hosts can
[override the viewer by file type](EMBED_API_DOCUMENTATION.md#viewer-buttons) and add
their own import buttons. The parent helper and TypeScript declarations are in
`public/embed-api.js` and `public/embed-api.d.ts`.
