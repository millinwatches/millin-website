# QA REPORT

Date: 2026-12-11
Repository: millinwatches/millin-website
Branch tested: qa/maisonmillin-remediation
Code commit tested: 7de21657a7286441398d051ef92c07ec45faba3a

## Results

| Check | Result | Evidence / limit |
| --- | --- | --- |
| Cloudflare Pages build | PASS | Build stage succeeded for the QA branch commit. Optimizer processed 7 HTML files, externalized 69 embedded references into 21 assets, and reported HTML size reduction from 16,189,427 to 1,148,505 bytes. |
| Cloudflare Pages deploy | PASS | Deploy stage succeeded; 28 published files; Functions worker compiled successfully. |
| Branch and commit | PASS | Deployment trigger identifies qa/maisonmillin-remediation and the tested code commit. |
| HTTPS Preview availability | PASS | Branch alias responds 200. Project-root pages.dev hostname responds 404 while Production deployments are disabled. |
| Navigation URL response | PASS, limited | Ten distinct homepage navigation destinations and the Graceful Crane correspondence query returned HTTP 200. HTTP status alone does not confirm the intended page content or interaction. |
| Browser visual review | PASS, limited | Desktop homepage 1440×900, Creations 1440×900, tablet homepage 768×1024, mobile homepage 390×844, and mobile menu 390×844 were rendered and inspected. Screenshots are in screenshots/. |
| Mobile menu accessibility name | PASS | Final accessibility tree exposes the menu control as “Navigation menu”; mobile links are present. |
| House Phrase | PASS | “Excoluit is Creavit” appears in the published page accessibility tree. |
| Font loading | FAIL | Three requested WOFF2 URLs return text/html. Official font assets are absent from the Pages deployment manifest. |
| Local production build | NOT RUN | The specified local checkout path was unavailable in the execution environment; access to its parent directory was denied. Cloudflare’s configured remote Pages build was run instead. |
| TypeScript check | NOT RUN | No typecheck script was configured, and the Pages deployment builds the ZIP archive rather than the Vite source tree. |
| ESLint | NOT RUN | No lint script was configured in package.json. |
| Unit tests | NOT RUN | No test script or test suite was found in the repository package configuration/tree. |
| Browser console and form submissions | NOT RUN | Cloudflare Browser Rendering provided rendered screenshots and accessibility data, but no console capture or form submission was performed. |
| Desktop/tablet/mobile overflow measurement | NOT RUN | Visual fit was inspected in screenshots; a numeric scroll-width assertion was not completed because Browser Rendering rate-limited the additional requests. |

## Tested route responses

HTTP HEAD returned 200 for: /, /the-house, /the-atelier, /metiers-d-art, /bespoke, /creations, /journal, /correspondence, /service, and /correspondence?creation=graceful-crane. The deployment has seven static HTML route files; some paths may be served by Pages fallback, so these status checks are not a substitute for validating each route’s unique content.

## Open acceptance items

1. Add the House-approved, licensed font files to the artifact and verify actual font loading. Do not substitute fonts without brand approval.
2. Run local Vite build, TypeScript, lint and unit tests after a repository checkout is available; none are configured as npm scripts today.
3. Capture browser console/network errors, check form behavior and verify all interactive destinations.
4. Confirm whether the project root URL should remain unavailable while Production deployments are disabled; the QA branch alias is the working Preview URL.