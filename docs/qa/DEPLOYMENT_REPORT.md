# DEPLOYMENT REPORT

Date: 2026-12-11
Project: maison-millin-remediation-preview
Account: Millinwatchesgeneva.com’s Cloudflare account

## Preview project configuration

- GitHub: millinwatches/millin-website
- Configured Production branch: main
- Preview branch include: qa/maisonmillin-remediation
- Preview deployment setting: custom
- Production deployments enabled: false
- Preview build command: extracts the v5 ZIP, runs scripts/optimize-pages-preview.py and copies Pages Functions to the project-root functions directory.
- Preview destination directory: dist

## Successful code deployment

- Deployment ID: bdff99ec-c9ad-4309-b270-0996f7fd7470
- Source commit: 7de21657a7286441398d051ef92c07ec45faba3a
- Source branch: qa/maisonmillin-remediation
- Build: success
- Deploy: success
- Branch alias: https://qa-maisonmillin-remediation.maison-millin-remediation-preview.pages.dev/
- Hashed deployment URL: https://bdff99ec.maison-millin-remediation-preview.pages.dev/

The aliases above returned HTTP 200. The project root https://maison-millin-remediation-preview.pages.dev/ returned HTTP 404. Cloudflare reports Production deployments disabled, so the QA branch alias is the working Preview URL and no Production setting was changed.

The QA documentation and screenshot commit is added after this code deployment and may trigger an identical follow-up Preview build. The final deployment ID for that documentation commit is recorded in the chat’s acceptance summary.