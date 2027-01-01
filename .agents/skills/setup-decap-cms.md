# CMS integration status and safe options

## Current state

This Cloudflare demo does not include an active CMS. The old upstream admin shell/config has been removed from this branch. Do not recreate `/decapcms/` based on old instructions or assume Netlify Git Gateway works.

The upstream starter's former configuration used Netlify Identity + Git Gateway. Netlify now marks Git Gateway deprecated and does not recommend new configurations. Astro's current Decap guide says non-Netlify hosts need custom OAuth routes.

## Options to evaluate

1. **Keep Git/Markdown editing** — no CMS runtime or CMS subscription. Use branches/PRs for editorial review. This is the simplest option.
2. **Decap CMS self-hosted** — open-source/free CMS, but authentication and backend must be configured securely. GitHub/GitLab backends require a supported OAuth flow and repository permissions.
3. **Decap Turbo** — optional managed auth/proxy layer. Current public plans include Free (1 site/1 seat), Starter (€6.90/month), Pro (€24/month) and Agency (€129/month). Recheck https://decapcms.org/turbo/ before purchase.
4. **Another headless CMS** — only after deciding database/API, auth, preview, publish, rollback, media and hosting requirements.

## Mandatory preconditions before implementation

- User explicitly approves CMS installation and any recurring service.
- Choose Git-based versus database/API content storage.
- Verify current product documentation, license, price and hosting compatibility.
- Design and test authentication/OAuth, role/permission model and secret storage.
- Define draft, review, publish, rollback and backup workflows.
- Test save → Git commit/build → production publish end-to-end.
- Ensure sitemap, canonical URLs, robots, image paths and content schema remain correct.
- Keep a reversible branch and backup; do not touch production without approval.

## Primary references

- Decap CMS: https://decapcms.org/docs/
- Decap backends: https://decapcms.org/docs/backends-overview/
- Decap Turbo pricing: https://decapcms.org/turbo/
- Astro + Decap guide: https://docs.astro.build/en/guides/cms/decap-cms/
- Netlify Git Gateway deprecation: https://docs.netlify.com/manage/security/secure-access-to-sites/git-gateway/
- Project research: docs/TECHNICAL-DOSSIER.md

Do not claim a CMS is installed or working until production editor login and a real content publish have been tested.
