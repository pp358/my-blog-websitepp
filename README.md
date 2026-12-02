# Bright Hearth

A static, multi-category reading site built with Next.js, TypeScript, Tailwind CSS, and MDX. It publishes four independent sections:

- Finance
- Bedtime stories
- Motivational stories
- Life and learning

Pages are generated at build time and written to the `out` folder, which is what Cloudflare Pages serves. There is no database and no API.

## Scripts

```bash
npm install
npm run dev
npm run build
```

On this Windows machine, Node does not see the system certificate store unless you start it with:

```bash
$env:NODE_OPTIONS="--use-system-ca"
```

Set that in the same terminal before `npm install` or `npm run build` if downloads fail with `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`. Cloudflare's build environment does not need that flag.

Before a public deploy, copy `env.example` to `.env.local` and set your real site URL:

```bash
NEXT_PUBLIC_SITE_URL=https://your-domain.example
```

Canonical links, Open Graph URLs, `robots.txt`, and the sitemap use this value. If it is missing, they fall back to `https://example.com`. Change the URL, then build again.

The contact email in the policy pages is the placeholder `hello@example.com`. Replace it in `lib/site.ts` before you invite readers to write to you. Do not invent a company address or registration number.

## Add a new article

You do not edit the homepage, the category page, or the router.

1. Create the same article twice, once in each language:

   - `content/en/<category>/<slug>.mdx`
   - `content/hi/<category>/<slug>.mdx`

   The filename must match. `content/en/finance/how-interest-works.mdx` and `content/hi/finance/how-interest-works.mdx` become `/en/finance/how-interest-works/` and `/hi/finance/how-interest-works/`. The header language control switches between those two addresses.

   Category folders:

   - `finance`
   - `bedtime-stories`
   - `motivational-stories`
   - `life-and-learning`

2. Start the file with this front matter:

```yaml
---
title: How Interest Works
description: One or two sentences that can stand alone in search results and on the article card.
category: finance
publishedAt: 2026-12-02
updatedAt: 2026-12-02
featuredImage: /images/finance/how-interest-works.svg
featuredImageAlt: Describe the picture in a full sentence.
author: Bright Hearth Editorial Team
tags:
  - saving
featured: false
---
```

`category` must match the folder. `updatedAt` cannot be earlier than `publishedAt`. `featuredImage` must point at a real file under `public`. Set `featured: true` on the article that should lead that category. The homepage lead is the newest article that has `featured: true`.

3. Write the article in Markdown under the front matter. Use `##` and `###` headings. Those headings become the table of contents. For a made-up example, use the callout:

```mdx
<Callout variant="example" title="Invented numbers">

These figures are not a real quote.

</Callout>
```

`variant` can be `note`, `example`, or `caution`. Link to another article with a root-relative path, including the trailing slash: `[a monthly budget](/finance/how-to-create-a-monthly-budget/)`.

4. Add an original illustration at the path you named in `featuredImage`. Record it in `IMAGE_SOURCES.md`. Do not use copyrighted characters, celebrity photos, film stills, or watermarked images. Do not put text or logos inside the image. Keep the alt text meaningful.

5. Run `npm run build`. Cards appear on the homepage and category page for each language that has a file. Related articles stay in the same language.

Links inside an article can stay unprefixed, such as `[a monthly budget](/finance/how-to-create-a-monthly-budget/)`. The site adds `/en/` or `/hi/` from the page the reader is on. Write the Hindi file in Hindi, including the title, description, alt text, and headings. Keep the same slug so the language switcher lands on the translation.

## Deploy on Cloudflare Pages

1. Push the project to a Git repository.
2. In Cloudflare Pages, create a project from that repository.
3. Use a static export, not the Next.js worker runtime.
   - Build command: `npm run build`
   - Build output directory: `out`
   - Node version: 20 or newer
4. Add an environment variable: `NEXT_PUBLIC_SITE_URL` = your real `https://` address.
5. Deploy, then open `/sitemap.xml` and a couple of article URLs to confirm the canonical host.

`trailingSlash` is enabled, so each route is a folder with `index.html`. That matches Cloudflare Pages.

Publishing a new article is another build. This project does not update itself on the server when you save a file.

## What this site does not do

- It does not collect newsletter addresses. The signup box is disabled.
- It does not send the contact form anywhere.
- Search runs in the browser after the search page loads. The query is only placed in the address bar.
- It does not promise search rankings or automatic indexing. The sitemap and metadata make the pages eligible for crawlers. Indexing is up to the search engine.
