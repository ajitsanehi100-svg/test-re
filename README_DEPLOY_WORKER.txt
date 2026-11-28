ZTSA Live Website Access Auditor — Cloudflare Workers deployment package

THIS PACKAGE IS CONFIGURED FOR YOUR EXISTING CLOUDFLARE WORKER SERVICE:
websitelive-chcker

Repository layout:
- wrangler.toml       Cloudflare Worker configuration
- public/             Static website files (index.html, JS, CSS, inventory)
- chrome-extension/   Chrome extension source files

GITHUB SETUP:
1. Extract this ZIP.
2. Upload/commit the CONTENTS of this ZIP to the ROOT of your GitHub repository.
   Important: wrangler.toml must be at the repository root, not inside a subfolder.
3. Ensure public/index.html exists in the repository.
4. Push to the main branch.

CLOUDFLARE WORKERS BUILDS SETTINGS:
- Root directory: /
- Build command: None / leave blank
- Deploy command: npx wrangler deploy

The build environment must have a valid CLOUDFLARE_API_TOKEN with Workers Scripts Edit
(or the current Cloudflare permission required to deploy Workers) and the correct account.
Do not use `npx wrangler pages deploy` for this Worker package.

EXPECTED STATIC SITE ROOT: public/index.html
After successful deployment, open the Worker URL shown in Cloudflare > Workers & Pages >
websitelive-chcker > Settings/Domains & Routes. The URL depends on your account's workers.dev
subdomain or configured custom domain.

IMPORTANT:
- This is a static frontend. Browser localStorage data remains local to each visitor/device.
- The website cannot independently inspect ZTSA gateway verdicts or cross-origin page contents.
- The Chrome extension is included separately in chrome-extension/ and as a ZIP in public/.
- Do not commit API tokens, passwords, or other secrets to GitHub.
