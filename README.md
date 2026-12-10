# ZTSA Website Access Checker

Initial Cloudflare Pages dashboard for the Trend Micro ZTSA website access audit project.

## Current scope
- Responsive web dashboard shell.
- Manual URL entry and CSV/TXT URL-list import.
- Pending browser-test queue and CSV export.
- Local-only keyword summary for imported ZTSA logs.
- No Windows background agent is required.
- No real endpoint policy decision is claimed by the cloud dashboard.

## Important testing limitation
A Cloudflare-hosted website cannot inspect the user's local ZTSA policy decision. To obtain actual endpoint results, the next integration phase must connect the Chrome extension to this dashboard/API. Until then, website entries remain **Pending**. Log keyword counts are preliminary indicators, not authoritative policy classification.

## Deploy to Cloudflare Pages
1. In Cloudflare Dashboard, open **Workers & Pages**.
2. Select **Create application** → **Pages** → **Connect to Git**.
3. Authorize GitHub and select `ajitsanehi100-svg/test-re`.
4. Select branch `feature/cloudflare-web-dashboard` for preview, or merge this branch into `main` for production.
5. Framework preset: **None**.
6. Build command: leave empty.
7. Build output directory: `/` (repository root).
8. Save and deploy.

If the Pages setup screen rejects `/`, use the repository root setting offered by the dashboard and confirm that `index.html` is at the published root. No environment variables are required for this static dashboard.

## Next engineering phases
1. Connect Chrome extension events to a secured Worker API.
2. Add Cloudflare D1 for users, organizations, test jobs and results.
3. Add secure authentication and role-based access.
4. Add R2 storage for authorized log/report uploads.
5. Validate log parsing against real Trend Micro export samples.
