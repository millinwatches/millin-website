# SITE AUDIT REPORT

Date: 2026-12-11 (Europe/Moscow)
Repository: millinwatches/millin-website
Branch: qa/maisonmillin-remediation
Scope: QA branch files, Cloudflare Pages project/build configuration, published Preview routes and browser rendering at desktop, tablet and mobile sizes.

## Executive summary

The QA branch already contained a real Cloudflare Pages build blocker. The Pages build failed while parsing scripts/optimize-pages-preview.py. Two earlier Preview attempts also had a redirect-loop warning for the Journal routes. Both issues have been corrected and the QA Preview now builds and deploys successfully.

The Pages project deploys the v5 static archive from the repository root. The React/Vite source tree is not what the configured Pages build publishes. The published page declares the requested Canela Display, Neue Haas Grotesk and Tiempos Text families, but their three referenced WOFF2 URLs return HTML rather than font files. This remains an open brand-typography issue because licensed font files are not present in the published deployment.

## Findings

| Severity | Finding | Evidence | Status |
| --- | --- | --- | --- |
| High | Preview build stopped on a Python SyntaxError in the image attribute optimizer. | Cloudflare build log for prior QA commit d585144 reports SyntaxError at line 76. | Fixed in ab5ace1. |
| Medium | The optimizer added /journal and /journal/* rewrites that Cloudflare Pages logged as an infinite redirect loop. | Prior Pages build log emitted the loop warning. | Fixed in 409c700. |
| Medium | Mobile navigation toggle had no accessible name. | Browser accessibility tree showed an unnamed button before remediation. | Fixed in 7de2165; verified as “Navigation menu”. |
| High | Three official font URLs return text/html, not WOFF2. | HTTPS HEAD requests to CanelaDisplay-Regular.woff2, NeueHaasGrotesk-Roman.woff2 and TiemposText-Regular.woff2 returned 200 with Content-Type text/html. Deployment manifest contains no font files. | Open; approved licensed font assets are needed. |
| Medium | The published artifact and source tree are separate inputs. | README identifies the root v5 ZIP as the Pages artifact; Pages command unpacks that ZIP. package.json exposes Vite build/dev scripts, which are not used by the configured Pages build command. | Documented; architecture preserved. |
| Low | Preview project root hostname returns 404 while Production deployments are disabled. | HTTPS HEAD to the project pages.dev root returned 404; the QA branch alias returned 200. | Expected configuration; use the branch alias below. |

## Visual and responsive review

Rendered and inspected the homepage at 1440×900, 768×1024 and 390×844, the Creations page at 1440×900, and the opened mobile navigation at 390×844. The House-first editorial hierarchy, dark museum palette, gold seal, horological imagery and House Phrase remain visible. At these captured viewport sizes the hero text and navigation fit within the screenshot. The mobile menu opens and its links are visible.

Excoluit is Creavit is present in the published page accessibility tree. No prices or purchase-first treatment appear in the inspected homepage or Creations hero.

## Scope limits

Visual review covers the captured first viewport and opened mobile menu. The whole site was not manually explored, and the browser console, all form submissions, and all interaction paths were not tested. See QA_REPORT.md for checks that were not run.

## Preview

Branch Preview: https://qa-maisonmillin-remediation.maison-millin-remediation-preview.pages.dev/
Requested project root: https://maison-millin-remediation-preview.pages.dev/ (currently returns 404 because the Pages project has Production deployments disabled).