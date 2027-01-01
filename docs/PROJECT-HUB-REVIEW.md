# Project hub release review

This is a coordinated change with `xstajayx/ev-revival-web` branch `feature/local-only-cloud-retirement`. The full evidence and release assessment is in that branch's `docs/WEBSITE-REORGANISATION.md`.

- The four cards link only to existing public projects. No unfinished media section or new product claim is published.
- Archive: `archive/pre-cloud-retirement-2027-01-01` (original file tree from main `005caf170dde07acc6b8cce65fea576f3006e50f`). No old page path is deleted.
- Responsive layouts and navigation are checked locally at 360, 768 and 1440 pixels, including keyboard/Escape and JavaScript-disabled navigation. Existing privacy, ICO, terms, business disclosure and support contact are retained.
- No new analytics, advertising scripts, remote fonts, paid services or dependencies are introduced. No other project/domain or retired cloud infrastructure is modified.
- Current Pages configuration is branch-based from main, although an existing Actions workflow builds approved private business disclosure. HTTPS enforcement is reported off. No deployment setting or secret was changed. The owner must approve coherent publication/HTTPS settings before release.
- Live custom-domain, store-link and advertising-verification checks were blocked by the development network. This is not a production availability finding. Existing external advertising verification must be checked by the owner before publishing.
- Feature/archive commits skip CI to avoid duplicate hosted builds; no workflow was dispatched. The owner must explicitly arrange any required release checks and deployment.

**GO for review; NO-GO for deployment until both coordinated PRs and outstanding live/configuration checks are approved.** Do not merge or deploy automatically. Preserve CNAME and private disclosure settings; do not expose private names/addresses in source, screenshots or PR descriptions.

## Owner visual-review refinement

The approved layout, stylesheet and navigation JavaScript are unchanged. The homepage contact CTA and primary-navigation Contact item are removed; footer/legal contact details remain, with neutral administrative/privacy/legal wording. Homepage and About wording position the site as an independent creative project portfolio. No enquiry, commission, partnership or development-request invitation is added.

Message Media Space uses the owner's exact description and the button **Explore Message Media Space**, alongside mini-games, fun/pranks, seasonal activities and Christmas calendars, creative experiments, interactive tools and small projects. Its existing destination matches GitHub Pages' published URL, is marked built and has HTTPS enforcement enabled. A direct live probe remains blocked by the development network; this is not a finding that the destination is unavailable. No Message Media Space content or setting was changed.

Focused browser checks passed on seven pages at 360 and 1440 pixels, covering the exact description/button, category wording, footer contact, navigation and absence of overflow/page errors. Only the JWorld review artifact/screenshots were refreshed. EV website files, its protected installer/firmware/compliance materials and PR #45 remain unchanged. No full firmware suite or hosted Actions run was needed.

## Current owner decision: project link removed

Message Media Space has been removed from the homepage, project directory and public metadata for now. Its own site/content is untouched. Earlier visual-refinement evidence describes the previous five-card version; the current portfolio has four cards. Necessary footer/legal contact information remains.

Both coordinated sitemaps were refreshed and checked against their canonical, indexable pages. The valid seven URLs in each were retained: external project destinations were never sitemap entries. No fabricated last-modified dates, retired Cloud URLs or archived pages were added.
