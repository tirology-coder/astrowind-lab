# AstroWind — technical dossier

**Checked:** 2027-01-01  
**Repository:** tirology-coder/astrowind-lab  
**Branch:** work/astrowind-demo  
**Upstream:** https://github.com/arthelokyo/astrowind  
**Demo:** https://astrowind.vercel.app/

## Executive summary

AstroWind is a free, MIT-licensed Astro/Tailwind website starter, not a hosted website builder and not a CMS. This checkout is the v1 code line: static-first, Markdown/MDX content, file-based routes and reusable Astro widgets. A developer or coding agent edits files and the site is rebuilt.

For a small content-led site, content management is straightforward once the file conventions are understood. For a non-technical editor who expects a browser dashboard, a separate CMS and authentication/backend must be added. None is currently installed or active in this Cloudflare demo.

## Exact state of this checkout

| Item | Observed value |
|---|---|
| Package | `@arthelokyo/astrowind` |
| Package version | `1.0.0-beta.66` |
| Astro | `^7.3.1` |
| Styling | Tailwind CSS v4 |
| Content | Markdown / MDX |
| Rendering | `output: 'static'` |
| Node | `>=22.22.3` |
| Deployment | Cloudflare Worker serving static `dist/` assets |
| Worker | `astrowind-lab` |
| Demo URL | `https://astrowind-lab.tirology.workers.dev` |
| CMS / database | None |

### Framework and integration details

- Astro Content Layer API with a glob loader; articles are read at build time.
- MDX for component-embedded posts.
- Tailwind CSS v4 through the Vite plugin; CSS-first theme tokens and light/dark CSS variables.
- Astro sitemap integration, icon integration, compression integration and the template's custom config integration.
- Astro Fonts API for self-hosted/subset font delivery.
- Local images use Astro Assets/Sharp; remote images can use Unpic/CDN providers.
- Partytown is present as an opt-in but external-script offloading is disabled by default.
- Google Analytics is an optional config integration; no upstream verification IDs or analytics account should be copied into a production site.

**Security limitation:** the upstream v1 agent instructions explicitly say Astro's native CSP is not enabled because it conflicts with the default ClientRouter/view-transition setup and arbitrary third-party scripts. CSP is deferred to v2. This means v1 does not provide the same strict CSP posture as current Velocity; add security headers and a carefully tested CSP only as a separate task, not by blindly enabling the Astro CSP flag. The current demo's §public/_headers§ contains only immutable cache-control for §/_astro/*§; it does not define HSTS, X-Frame-Options, Referrer-Policy, Permissions-Policy or nosniff. Treat response-header hardening as an open production task and verify actual Worker responses before launch.

The repository license is MIT. Keep the copyright and license notice when distributing. MIT permits commercial use, modification, distribution and sublicensing subject to its notice/permission conditions; it is supplied without warranty. This applies to licensed repository code, not automatically to third-party assets, fonts, images or external services.\n\n### Official template price\n\n- AstroWind v1: **$0**; the upstream maintainer distributes it as a free MIT open-source template. No official paid AstroWind v1 theme, CMS subscription or premium template bundle from the maintainer was found in the checked upstream repository/product references.\n- AstroWind v2: price and license terms were not verified in public source material at the research date. Do not assume it will have the same license as v1 until the actual v2 repository and LICENSE are published.

## Upstream status and roadmap

The upstream README describes Astro v7 + Tailwind v4, 30+ page-section widgets, blog, RSS, categories/tags, image optimization, sitemap, Open Graph, analytics support and AI agent instructions.

The maintainer's pinned AstroWind v2 announcement (#736, 2026-09-23) confirms v1 is frozen for dependency updates and significant bug fixes; new development moves to v2. The v2 plan is a rebuild on the separate Parche framework (currently alpha), not a routine in-place template update. The announced direction includes SSR/static output, i18n, more widgets, a new token system, installable widget packages, JSON page content, a page builder and remote-content/CMS integration.

The public v1 repository remains available and MIT-licensed. At the time checked, the latest visible upstream commit was dated 2026-09-12; the release page showed beta releases with v1.0.0-beta.65 as the latest listed release while this checkout's package metadata says beta.66. Treat this as a version/release metadata difference and verify upstream before upgrading. No production AstroWind v2 release or v2 source repository was verified by 2027-01-01. The announcement had targeted end-October 2026, but a Dec-12-2026 comment still asked for progress; the announced foundation Parche remains alpha. No definitive v2 price or license terms were verified. Do not assume v2 is free or that v1 upgrade paths carry over. The maintainer explicitly says v1-to-v2 is a migration, not an upgrade.

Sources:
- https://github.com/arthelokyo/astrowind
- https://github.com/arthelokyo/astrowind/releases
- https://github.com/arthelokyo/astrowind/discussions/392

## Architecture and file ownership

```text
src/
  assets/                  local images, favicons, styles
  components/
    common/                metadata, analytics, images, theme utilities
    ui/                    low-level primitives
    widgets/               composable page sections
    blog/                  blog display components
  data/post/               Markdown and MDX articles
  content.config.ts        Zod schema and glob loader for post collection
  layouts/                 shared page shells
  pages/                   file-based routes
  utils/                   content, permalink and image helpers
  config.yaml              site URL, metadata, blog options, analytics, theme
  navigation.ts            header/footer navigation
vendor/integration/        Astro integration loading config.yaml
public/                    static public assets and robots.txt
wrangler.jsonc             Cloudflare static asset deployment
```

Important boundaries:
- `src/pages/` controls URL routes. A new `.astro` file becomes a route.
- `src/data/post/` contains blog entries, not ordinary pages.
- `src/components/widgets/` contains page sections. Compose these from page files.
- `src/config.yaml` is the primary site/blog/SEO configuration.
- `src/navigation.ts` controls menu links; it does not create routes.
- `src/components/CustomStyles.astro` and `src/assets/styles/tailwind.css` control theme variables and Tailwind tokens.
- `astro.config.ts` controls integrations, fonts, sitemap, build and rendering.
- `vendor/integration/` is part of the template's configuration mechanism; do not casually edit it.

## Content editing and moderation

### Blog posts

Create `.md` or `.mdx` files in `src/data/post/`. Filename determines the slug. The collection schema is in `src/content.config.ts`.

Example frontmatter:

```yaml
---
title: "Article title"
publishDate: 2027-01-01T00:00:00Z
updateDate: 2027-01-01T00:00:00Z
draft: false
excerpt: "Concise unique summary for the listing and description."
image: "~/assets/images/article-cover.webp"
imageAlt: "Accurate description of the image"
category: "guides"
tags:
  - astro
author: "Site author"
---
```

- `title` is required.
- `excerpt` supplies the article summary and SEO description.
- `draft: true` hides a draft from production listings.
- `metadata` can override page SEO metadata.
- Use MDX only when embedding a component is necessary; prefer Markdown for ordinary articles.
- Keep image paths and alt text accurate; don't invent author identities, dates, claims or reviews.

### Static pages

Create a route in `src/pages/<slug>.astro`; use `PageLayout` for standard pages and compose widgets from `src/components/widgets/`. Page title, description, canonical/robots and Open Graph settings must be explicit and truthful.

### Moderation

There is no editorial dashboard, role system, scheduled publishing UI or approval workflow. Git history is the audit trail. Use a pull request or dedicated working branch for review, then merge and rebuild. Draft frontmatter is a visibility switch, not a full editorial approval system.

## CMS options and actual costs

### Current installation state

No CMS is installed. The old upstream admin files were removed from this Cloudflare demo because they were configured for Netlify Git Gateway and were not connected to a supported authentication service here. `/decapcms/` is not a working editor.

### Decap CMS

https://decapcms.org/ is an open-source Git-based CMS. It commits edited Markdown/configuration files back to a Git provider; a successful save normally triggers the site's deployment/build pipeline. Decap itself is free.

Authentication is separate:
- GitHub/GitLab backends need a secure authentication flow and suitable permissions.
- Astro's current Decap guide says non-Netlify hosts need custom OAuth routes.
- Netlify Git Gateway is deprecated by Netlify; new configurations are not recommended. Do not follow old `git-gateway` setup instructions for a new production integration.

### Decap Turbo (managed service)

Decap Turbo is an optional managed layer on top of Decap CMS, not a replacement CMS. As of the official October 2026 general-availability announcement, Turbo backends are part of Decap CMS 3.17.0+. Turbo supplies hosted sign-in, access control, GitHub/GitLab request proxying, a content cache and activity log; content still remains in Git and each save is a commit on the selected branch. The Free plan is a real permanent plan, not a trial. Self-hosted Decap remains free but requires the site owner to operate authentication and backend infrastructure.\n\nDecap Turbo is an optional paid service layered over Decap CMS. Official pricing checked 2027-01-01:

| Plan | Price | Sites / seats | Main limits/features |
|---|---:|---|---|
| Free | €0/month | 1 / 1 | 100 CMS saves/month, 5 GB monthly content/media |
| Starter | €6.90/month | 2 / 1 | 500 saves/month, 20 GB; deploy notifications |
| Pro | €24/month | 3 / 5 | Unlimited saves, 50 GB; custom roles, secrets, S3 media |
| Agency | €129/month | 20 / 30 | 250 GB; client-org features |

Pro adds sites at €10/site/month and seats at €6/seat/month. Priority support is listed as a €99/month add-on. Prices are EUR/month, billed monthly, tax included. Verify the current plan page before subscribing.

Sources:
- https://decapcms.org/turbo/
- https://decapcms.org/blog/decap-turbo-generally-available/
- https://decapcms.org/docs/backends-overview/
- https://docs.astro.build/en/guides/cms/decap-cms/
- https://docs.netlify.com/manage/security/secure-access-to-sites/git-gateway/

Other headless/Git-based CMS products are possible, but each requires integration work, authentication, schema mapping and a deployment strategy. First decide whether content remains Git files or moves to a database/API, who edits it, and how preview/publish/rollback work. Do not buy or install one merely because a template mentions CMS compatibility.

## SEO implementation

AstroWind includes technical SEO building blocks, not an SEO strategy or guaranteed rankings:
- Site-wide title/description, robots, Open Graph and Twitter metadata in `src/config.yaml`.
- Per-page metadata through layout props and the common metadata component.
- Sitemap generated by `@astrojs/sitemap`.
- `robots.txt` under `public/`.
- RSS route and blog post metadata.
- BlogPosting/BreadcrumbList on posts; WebSite/Organization on home; FAQPage from FAQ widget when schema is enabled.
- Canonical URL depends on correct `site.site`.
- Google/Bing verification IDs must belong to the actual site owner; never copy upstream verification values.

Do not put noindex pages in sitemap. Check canonical host, robots meta, sitemap URL, hreflang (not enabled in this single-language setup), duplicate titles, broken links, image alt, OG image and JSON-LD. Avoid unsupported structured-data claims (ratings, business address, phone, sameAs profiles).

## Hosting and deployment

This checkout uses **static assets on Cloudflare Workers**. `wrangler.jsonc` points to built `dist/`. No Astro Cloudflare adapter or server-side database is required for the current static build.

Expected flow:
1. Install dependencies with the supported Node version.
2. Run `npm run check`.
3. Run `npm run build`.
4. Inspect generated `dist/`.
5. Deploy with Wrangler only after explicit approval and a verified Cloudflare target.

Cloudflare account, domain, DNS, Workers paid usage, D1/R2 and other services may have separate terms/pricing. Current AstroWind static deployment does not require D1 or R2. Never create paid resources or change billing without approval.

### Indicative Cloudflare hosting cost

The static Worker can start on Cloudflare Workers Free: $0/month, with a published allowance of 100,000 requests/day across Worker scripts. Workers Paid starts at $5/month/account with larger included allowances and metered overage. This AstroWind static build does not need D1, R2 or an email provider. Domain registration, any paid plan and usage beyond allowances are separate. Verify current pricing and account limits before deployment.


## Agent safety and verification

- Work on `work/astrowind-demo`; do not push demo edits to `main`.
- Never run the upstream import workflow from the demo branch; it is restricted to `main`.
- Preserve the MIT license and third-party asset licenses.
- Do not restore the removed Decap admin until a backend, OAuth/auth, permissions and publishing flow are designed and tested.
- Do not add a form unless a real endpoint exists and production delivery is tested.
- Do not invent contacts, testimonials, metrics, prices, business facts or Google verification IDs.
- Before a structural change, read the matching `.agents/skills/*.md` and this dossier.
- Validate `npm run check` and `npm run build`; inspect homepage, blog list, article, tags/categories, mobile navigation, dark mode, 404, sitemap and robots.
- Keep changes reversible; no deletion of repositories, branches, secrets or production resources without explicit approval.

## Primary references

- https://github.com/arthelokyo/astrowind
- https://github.com/arthelokyo/astrowind/releases
- https://github.com/arthelokyo/astrowind/discussions/392
- https://docs.astro.build/
- https://docs.astro.build/en/guides/content-collections/
- https://docs.astro.build/en/guides/seo/
- https://docs.astro.build/en/guides/cms/decap-cms/
- https://decapcms.org/docs/
- https://decapcms.org/turbo/
- https://developers.cloudflare.com/workers/static-assets/
- https://developers.cloudflare.com/workers/platform/pricing/

**Last checked:** 2027-01-01. Pricing, product maturity, upstream maintenance and CMS compatibility can change; verify primary sources before acting.
