# Project hub release review

This is a coordinated change with `xstajayx/ev-revival-web` branch `feature/local-only-cloud-retirement`. The full evidence and release assessment is in that branch's `docs/WEBSITE-REORGANISATION.md`.

- The five cards link only to existing public projects. No unfinished media section or new product claim is published.
- Archive: `archive/pre-cloud-retirement-2027-01-01` (original file tree from main `005caf170dde07acc6b8cce65fea576f3006e50f`). No old page path is deleted.
- Responsive layouts and navigation are checked locally at 360, 768 and 1440 pixels, including keyboard/Escape and JavaScript-disabled navigation. Existing privacy, ICO, terms, business disclosure and support contact are retained.
- No new analytics, advertising scripts, remote fonts, paid services or dependencies are introduced. No other project/domain or retired cloud infrastructure is modified.
- Current Pages configuration is branch-based from main, although an existing Actions workflow builds approved private business disclosure. HTTPS enforcement is reported off. No deployment setting or secret was changed. The owner must approve coherent publication/HTTPS settings before release.
- Live custom-domain, store-link and advertising-verification checks were blocked by the development network. This is not a production availability finding. Existing external advertising verification must be checked by the owner before publishing.
- Feature/archive commits skip CI to avoid duplicate hosted builds; no workflow was dispatched. The owner must explicitly arrange any required release checks and deployment.

**GO for review; NO-GO for deployment until both coordinated PRs and outstanding live/configuration checks are approved.** Do not merge or deploy automatically. Preserve CNAME and private disclosure settings; do not expose private names/addresses in source, screenshots or PR descriptions.
