# AstroWind agent runbook

Read this before editing. For technical background, costs, licenses and upstream status, read [TECHNICAL-DOSSIER.md](./TECHNICAL-DOSSIER.md).

## Project identity

This is **AstroWind v1 demo** in `tirology-coder/astrowind-lab`, branch `work/astrowind-demo`. It is not AstroWind v2 and not АВТОПОДБОР HU. Test URL: `https://astrowind-lab.tirology.workers.dev`.

## Before any task

1. Read root `AGENTS.md`.
2. Read this runbook and relevant skill in `.agents/skills/`.
3. Inspect the current file and Git diff before editing.
4. Work only on `work/astrowind-demo` unless explicitly authorized otherwise.
5. Choose the smallest change that satisfies the task.

## Where to make common changes

| Task | File/location |
|---|---|
| Site name, URL, metadata, blog options, theme mode | `src/config.yaml` |
| Header/footer menu | `src/navigation.ts` |
| Blog article | `src/data/post/<slug>.md` or `.mdx` |
| New route/page | `src/pages/<slug>.astro` |
| Homepage composition | `src/pages/index.astro` |
| Shared page shell | `src/layouts/PageLayout.astro`, `Layout.astro` |
| Page section/widget | `src/components/widgets/` |
| Shared metadata/SEO | `src/components/common/Metadata.astro` |
| JSON-LD | `src/components/common/StructuredData.astro` and the page that renders it |
| Colors/fonts | `src/components/CustomStyles.astro`, `src/assets/styles/tailwind.css`, `astro.config.ts` |
| Post schema | `src/content.config.ts` |
| Cloudflare static asset config | `wrangler.jsonc` |

## Content rules

- Use Markdown for normal articles; use MDX only when embedding a component is necessary.
- Keep title, excerpt, publish/update dates, category and tags accurate.
- Use `draft: true` for unfinished articles.
- Use unique SEO titles/descriptions; no keyword stuffing.
- Use alt text that describes the actual image.
- Never add fictitious people, contacts, testimonials, customer logos, metrics or case studies.
- Static pages belong in `src/pages/`, not in the blog collection.
- Do not turn the project into a knowledge base unless explicitly asked.

## CMS rules

No CMS is active in this demo. The old `/decapcms/` shell/config has been removed. The old setup skill based on Netlify Git Gateway is obsolete because Netlify deprecated Git Gateway for new setups. Read the CMS section of the technical dossier before proposing Decap Turbo or another CMS. Do not install a CMS, create OAuth routes, add credentials or change hosting without explicit approval.

## SEO rules

- Correct `site.site` before building canonical URLs.
- Never copy verification IDs from upstream.
- Ensure noindex routes are excluded from sitemap.
- Ensure sitemap and robots host is the current canonical host.
- Structured data must describe only facts visible on the page and supplied by the owner.
- Check page title, description, canonical, robots, OG image, internal links and JSON-LD after changing a route.

## Build and verification

Node must satisfy `>=22.22.3`.

```bash
npm install
npm run check
npm run build
```

After build inspect: homepage, blog index, one article, categories, tags, RSS, 404, sitemap, robots, mobile navigation and light/dark mode.

## Deployment and destructive actions

- Build verification is not deployment.
- Cloudflare deployment requires explicit approval.
- Never delete branches, repositories, assets, secrets, DNS records or production resources without explicit approval.
- Preserve the upstream MIT license and third-party licenses.
- Keep all work reversible and report exact branch/commit/run links.
