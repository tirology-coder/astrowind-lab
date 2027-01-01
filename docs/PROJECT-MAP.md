# AstroWind v1 — practical project map

**Repository:** `tirology-coder/astrowind-lab`  
**Branch:** `work/astrowind-demo`  
**Demo:** https://astrowind-lab.tirology.workers.dev  
**Snapshot:** 2027-01-01  
**Purpose:** operational index for the current checkout. This file complements, rather than replaces, [AGENTS.md](../AGENTS.md), [AGENT-RUNBOOK.md](./AGENT-RUNBOOK.md) and [TECHNICAL-DOSSIER.md](./TECHNICAL-DOSSIER.md).

> Read the preservation-first rules before editing. This is the AstroWind v1 demo, not AstroWind v2 and not АВТОПОДБОР HU. Do not remove, disable, replace or restructure existing capabilities as part of routine content/design work.

## 1. Quick control map

| What you want to change | Main control point | Notes |
|---|---|---|
| Site name, canonical site URL, default title/description, global robots, OG defaults | `src/config.yaml` | Keep `site.site` aligned with the actual public host. |
| Header/footer navigation | `src/navigation.ts` | Menu links do not create routes. |
| Homepage sections and order | `src/pages/index.astro` | This is the current demo homepage composition. |
| Add/edit an ordinary page | `src/pages/<slug>.astro` | Use the existing layout/widgets; inspect neighboring routes first. |
| Blog article | `src/data/post/<slug>.md` or `.mdx` | Filename determines slug; frontmatter schema is in `src/content.config.ts`. |
| Blog/category/tag behavior and paths | `src/config.yaml` | Includes enable flags, pathnames, pagination and robots settings. |
| Shared page shell/layout | `src/layouts/` | Inspect the actual layout before changing shared structure. |
| Reusable page sections | `src/components/widgets/` | Compose existing widgets before inventing new structures. |
| Shared title/description/canonical/robots/OG/Twitter tags | `src/components/common/Metadata.astro` | Page props can override global metadata. |
| Structured data (JSON-LD) | `src/components/common/StructuredData.astro` plus the page/layout using it | Only publish facts visible on the page. |
| Colors and theme variables | `src/components/CustomStyles.astro`, `src/assets/styles/tailwind.css` | Follow the existing CSS variable/Tailwind token system. |
| Font provider, font family and subsets | `astro.config.ts` | Current Inter registration declares the `latin` subset only. Verify Cyrillic coverage before Russian-language production content. |
| Logo | `src/components/Logo.astro` | Inspect its current markup before replacing; do not assume it is an image asset. |
| Favicon and static files | `public/` | Preserve existing assets unless replacement is explicitly requested. |
| Content schema | `src/content.config.ts` | Change only when the content model itself must change. |
| Cloudflare static asset deployment | `wrangler.jsonc` | Deployment/configuration changes require separate authorization. |
| Build, integrations, sitemap, fonts and rendering | `astro.config.ts` | Do not remove integrations because they are not currently visible on the homepage. |

## 2. Content model and editing

### Blog content

- Collection source: `src/data/post/`.
- Supported files: Markdown `.md` and MDX `.mdx`.
- Schema: `src/content.config.ts`.
- Required frontmatter: `title`.
- Common optional fields: `publishDate`, `updateDate`, `draft`, `excerpt`, `image`, `imageAlt`, `category`, `tags`, `author`, `metadata`.
- `excerpt` is used as the article summary and can serve as the SEO description.
- `draft: true` keeps unfinished content out of the published collection.
- Use MDX only when a component must be embedded; otherwise use Markdown.
- Do not invent authors, publication dates, customer stories, reviews, metrics or business claims.

### Ordinary pages

A file under `src/pages/` creates a route. Ordinary pages are not blog posts. Reuse the existing page layout and widgets. Set page title, description, canonical/robots and social metadata deliberately rather than relying on generic demo defaults.

### Editorial workflow

There is no active CMS, browser editor, author-role system, scheduling UI or approval queue in this checkout. GitHub files/commits are the content source and audit trail. Use a separate working branch or pull request for review. The old Decap CMS shell is not an active editor; do not attempt to use it as one.

## 3. Visual design controls

1. **Global identity:** `src/config.yaml` — site name and global metadata.
2. **Theme variables:** `src/components/CustomStyles.astro` and `src/assets/styles/tailwind.css`.
3. **Fonts:** `astro.config.ts` — Astro Fonts API registration; current Inter subset is `latin`.
4. **Logo:** `src/components/Logo.astro`.
5. **Homepage layout:** `src/pages/index.astro`.
6. **Section content/appearance:** relevant widget in `src/components/widgets/`.
7. **Navigation:** `src/navigation.ts`.

The Hero widget supports title, subtitle, tagline, badge, body content, actions, optional image and background slot. Do not add a decorative stock-car image by default; use only imagery that serves the brief and has accurate alt text.

The configured theme mode is `system`. Preserve the existing light/dark behavior unless a theme change is requested.

## 4. SEO and discoverability controls

| SEO concern | Source control | Required review |
|---|---|---|
| Site-wide title template and description | `src/config.yaml` → `metadata` | Replace demo copy; use a truthful, useful description. |
| Global index/follow defaults | `src/config.yaml` → `metadata.robots` | Review separately from route-specific rules. |
| Per-page/article metadata | Page props or post frontmatter `metadata` | Confirm title, description, canonical and robots. |
| Canonical URL generation | `src/components/common/Metadata.astro`, `src/utils/permalinks` | Confirm the configured site URL and final path. |
| Open Graph/Twitter | `src/config.yaml` defaults and page/post metadata | Confirm image URL, dimensions, type and social title. |
| JSON-LD | `src/components/common/StructuredData.astro` and caller | Ensure structured data matches visible page facts. |
| XML sitemap | `@astrojs/sitemap` configuration in `astro.config.ts` | Current filter excludes `/contact` and `/tag/*`; verify final generated sitemap. |
| Robots | `public/robots.txt` | Current file disallows `/decapcms/`; verify whether this remains appropriate for the deployed site. |
| RSS | `src/pages/rss.xml.ts` | Build-time feed; check article metadata and canonical host. |
| URL routes | `src/pages/`, blog permalink settings in `src/config.yaml` | Avoid changing established slugs without redirects. |

Important implementation details:
- `Metadata.astro` delegates tag rendering to `astro-seo` and merges global config with page-level props.
- Blog tag pages are configured `noindex` and are also filtered from the sitemap. Contact is filtered from the sitemap.
- Sitemap source configuration is not proof of the final deployed XML. Inspect the built `dist/sitemap-index.xml` and referenced sitemap files.
- The current site config still contains AstroWind demo branding/copy. Do not treat those defaults as production-ready.
- Do not copy upstream Google Analytics or verification identifiers. Configure owner-supplied values only.

## 5. Build and verification

Node requirement from the current runbook: `>=22.22.3`.

```bash
npm install
npm run check
npm run build
```

After a successful build, inspect generated output (not source alone):

- homepage and every changed route;
- title, description, canonical and robots;
- OG/Twitter metadata and image responses;
- JSON-LD validity and factual consistency;
- `sitemap-index.xml` and child sitemap files;
- `robots.txt` and RSS;
- blog index, one article, categories, tags and 404;
- internal links, mobile navigation, light/dark mode;
- Cyrillic rendering and actual downloaded font subset if Russian copy is introduced.

A successful local build is not a deployment. Cloudflare publication requires explicit approval and a separate verification of the live Worker.

## 6. Known limitations and open checks

- No CMS or browser-based content editor is active.
- Current site identity, metadata and homepage are demo content.
- Font registration currently lists Inter's `latin` subset. Cyrillic support is not established by that setting; verify before using Russian as the primary language.
- The sitemap filter and robots file are source-level settings; generated output and live HTTP responses have not been verified by this document.
- `public/_headers` currently contains cache-control for Astro assets only; broader HTTP security headers are an open production review item.
- AstroWind v1 is a static-first code template, not a hosted site builder. See the technical dossier before considering CMS integration or an upstream migration.

## 7. Safe task procedure

1. Read `AGENTS.md`, this map and `AGENT-RUNBOOK.md`.
2. Inspect the exact target file and current Git diff.
3. Identify the template's intended configuration point; consult official AstroWind/Astro documentation if behavior is unclear.
4. Change only the files needed for the explicitly requested task.
5. Preserve all unrelated features, integrations, dependencies and architecture.
6. Run the relevant checks/build and inspect generated output.
7. Report exact files changed, checks actually run, unresolved issues and whether deployment occurred.
8. Do not deploy, alter secrets/DNS/billing/repository settings or delete resources without separate explicit approval.
