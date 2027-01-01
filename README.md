# JWorld Creations project hub

A framework-free central website for https://jworldcreations.com, showcasing existing public projects: EV Revival Local, Silent Hello, Darts Master, Overrun and Message Media Space.

## Content and navigation

- `index.html`: overview and all five public project cards.
- `projects.html`: public project directory.
- `about.html`, `contact.html`: creator information and necessary administrative, privacy and legal contact details.
- `help-legal.html`, `privacy.html`, `terms.html`, `business-information.html`: existing legal and contact routes.
- `style.css`, `script.js`: responsive navigation, keyboard support and shared appearance. No framework, remote font, advertising tracker or new paid dependency.

Future media output belongs in the existing project-card pattern **only after it has a public release and a working public URL**. Then update the homepage and project directory together, check metadata and links, and add a sitemap entry only if there is a real new page. Do not publish empty media navigation, placeholders or unreleased projects.

## Build without disclosing personal details

```sh
node tools/build-public.mjs /absolute/path/to/an-empty-output-directory-outside-this-repo
```

The review build omits private business details. The existing approved release build uses repository secrets `JWORLD_OPERATOR_NAME`, `JWORLD_BUSINESS_ADDRESS` and `JWORLD_PUBLISH_DISCLOSURE=1`. Never commit their values or put them in screenshots, logs or PR descriptions. Business Information and privacy/contact routes remain available.

## Coordinated release — approval required

Archive branch: `archive/pre-cloud-retirement-2027-01-01`, preserving the exact original site tree from `005caf170dde07acc6b8cce65fea576f3006e50f`.

GitHub Pages currently reports branch-based publication from `main`, while `.github/workflows/deploy-public-pages.yml` defines an artifact build that injects approved business disclosure. HTTPS enforcement is reported off. These settings have **not** been changed. The owner must approve a coherent release configuration and verify HTTPS and any existing advertising-verification URLs before publishing. Retain CNAME, domain and approved private disclosure settings.

The coordinated EV website PR targets `xstajayx/ev-revival-web`. Its existing ESP32 installer URL remains unchanged. Local browser regression is documented in that repository's `tools/website-regression.py` and `docs/WEBSITE-REORGANISATION.md`.

No automatic deployment is authorised. Feature/archive commits skip hosted CI; local builds and focused browser/link checks provide review evidence. Do not merge or deploy without explicit owner approval.
