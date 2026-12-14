# DESZO API Lab — legal website

Static English-language legal website for the existing Meta developer application `research-app`. This repository is public. Do not store personal data, access tokens, cookies, app secrets, private research evidence or deletion requests here.

## Status: REVIEW REQUIRED

The site files are drafts, not effective legal documents. Draft banners and a noindex meta tag are intentional. Do not provide these draft URLs to Meta until the owner completes the review. This is not a claim of legal compliance or an approved Meta application.

Files: `index.html`, `privacy.html`, `data-deletion.html`, `terms.html`, `style.css`, `icon.png` (original 512 × 512 icon). No backend or JavaScript is required. No third-party scripts or fonts. GitHub Pages itself logs visitor IP addresses for security; see its privacy notice.

## Complete before publication

- Confirm the actual legal operator (individual or organization), applicable jurisdiction, and one approved private, monitored contact address. Do not infer the operator's identity from a GitHub commit, account email or project name.
- Review the processing scope and actual data inventory of the research-app, Explorer, MCP/Codex, local files, logs, GitHub and any other storage/provider, including data recipients, processing locations/transfers and applicable lawful grounds.
- Confirm real security controls and retention periods for identifiable information and backups. Do not claim immediate or universal deletion without checking.
- Set up and test private deletion-request handling: receipt, proportionate verification, finding and deleting information, provider/backup handling, response and any applicable deadline. Never use public issues for personal data.
- Finalize and approve the privacy policy, instructions and terms; fill the operator/contact and retention details; set a real effective date; remove the draft banners and noindex tags.
- Choose the truthful category and verify the app icon and required settings in Meta Dashboard. A successful site deployment is not Meta approval.

## GitHub Pages

In the repository, open Settings → Pages. Select **Deploy from a branch**, branch `main`, folder `/(root)`, then Save. Check the build/deployment and test the final pages in a browser without signing in. The connector used to create these files does not expose a Pages enable/configure action.

Expected site (not verified deployed): https://deszo-dev.github.io/deszo_api_lab_legal/

After review and successful deployment, expected settings:
- Privacy Policy URL: https://deszo-dev.github.io/deszo_api_lab_legal/privacy.html
- User Data Deletion: Instructions URL → https://deszo-dev.github.io/deszo_api_lab_legal/data-deletion.html
- Terms (if required): https://deszo-dev.github.io/deszo_api_lab_legal/terms.html

Check HTTPS access, content, navigation, absence of authentication/geoblocking, and Meta's actual acceptance. Publication of the Meta app is a separate owner decision; no ad activation or API experiment is authorized by these files.

## References

- [Meta Marketing API Use Cases — Publish](https://developers.facebook.com/documentation/development/create-an-app/marketing-api-use-cases#publish)
- [Meta Data Deletion Request Callback and instructions](https://developers.facebook.com/docs/development/create-an-app/app-dashboard/data-deletion-callback/)
- [GitHub Pages source configuration](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Pages data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- APP-PUBLISH-01, report at f156812b4e3d5e332176c1fa68356a38a9611c4f in the separate research repository (14 December 2026). No private report contents or real identifiers are included here.
