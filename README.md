# CrewTasks — Cosmic Product Website V3 - SPA Stability Update
A product of Akaora Technologies. Responsive static single-page marketing website, based on the supplied app designs, Android screenshots and approved cosmic mockups. No build step or npm dependencies.

## GitHub Pages deployment
1. Verify ownership of the domain in GitHub Pages settings where possible. Extract this ZIP and upload its contents directly to the publishing branch root (including `CNAME` and `.nojekyll`). No build step is required.
2. In repository Settings > Pages, select Deploy from a branch, main (or the actual publishing branch), and /(root).
3. Under Custom domain, enter `crewtasks.akaoratechnologies.in` and save. Confirm the CNAME file is retained.
4. In the DNS provider for akaoratechnologies.in, create a CNAME record with name `crewtasks` and target `YOUR-GITHUB-OWNER.github.io` (replace with the actual GitHub username or organization; do not include a repository path or https://). Remove conflicting records for this subdomain only. Do not change other Akaora subdomains.
5. After DNS verification and certificate provisioning, enable Enforce HTTPS in Pages settings.
6. Add the official Android APK URL to `window.CREWTASKS_CONFIG.android` in `config.js` when available. Windows and web releases stay disabled until official HTTPS URLs are configured.

## Social sharing and SEO
- Canonical and Open Graph URL: https://crewtasks.akaoratechnologies.in/
- Share image: https://crewtasks.akaoratechnologies.in/assets/whatsapp-preview-v2.jpg
- The 1200 x 630 JPEG is linked in static HTML metadata, including Open Graph and Twitter Card tags. It is publicly accessible after deployment and requires no JavaScript.
- `robots.txt` permits crawling; `sitemap.xml` lists the canonical homepage. The SPA uses hash routing, so fragment-only pages are not included as distinct sitemap URLs.
- Once deployed, open the HTTPS image URL directly and share the root website URL in WhatsApp. WhatsApp may cache previous previews; live preview generation is controlled by WhatsApp and cannot be guaranteed by source code. A temporary query string such as `?v=2` may help request a fresh URL preview.
- This package was checked locally for valid metadata, asset paths, JavaScript syntax, and archive integrity. DNS, GitHub publishing, SSL issuance, WhatsApp crawler behavior and actual APK downloads have not been verified live.

## Website
Home, Features, How it works, App screens (12 supplied screenshots), interactive browser demo, About, Download. Both light and cosmic dark themes. A fixed-on-scroll glass navigation bar, responsive layouts, original space artwork, character animations and a full screenshot carousel. Reduced-motion preference is respected. Phone screen artwork is derived from the supplied screenshots, with private codes, emails, and personal content replaced by sample data. The hero laptop is an illustrative web demo, not a released desktop app. The logo is extracted from the app profile screenshot, not a separately supplied official icon.

## Demo
Local, browser-persisted interactions for sample missions, XP, notes, equal expense splitting, timer, water log, progress comparison, habits, room selection and suit selection. Sample chat is illustrative. No real Firebase, multiplayer synchronization, payments, push notifications, installation, or login are implemented in the marketing website. Theme preference and demo state use localStorage when permitted. The focus timer stores an absolute end timestamp and resumes on a later visit while time remains. No account or server-side storage is introduced. All hydration data is illustrative, not medical guidance or a recommendation to drink a particular amount.

## SPA stability update
- Internal links use same-document history navigation, with hash routes compatible with GitHub Pages and browser Back/Forward.
- Each main page is mounted once and cached. Demo tabs update only the demo panel; same-tab actions reconcile existing DOM elements rather than rebuilding the page.
- Screenshot navigation updates images and labels in place. Tab and gallery changes do not force the scroll position back to the top.
- Sample tasks, habits, notes, split values, water log, suit selection and timer state persist in browser-local storage when available. No cloud synchronization is added.
- CSS and app.js references include a new version query to avoid stale cached files. Existing theme, assets, CNAME and SPA behavior are preserved. The sharing thumbnail is updated to a dedicated 1200 x 630 JPEG with a versioned filename.

## Verification
JavaScript syntax, source/asset integrity and ZIP integrity checked. Isolated Chromium fixture tests verified same-document navigation with zero document requests, retained page and demo-control elements, Back/Forward, screenshot switching, task completion, notes, water log, calculator and timer across tabs. A fresh fixture with simulated localStorage verified state restoration. Seven routes tested at 390, 768 and 1440px with one active page and no horizontal overflow or JavaScript errors. Direct localhost navigation was blocked by browser policy, so actual origin storage behavior, deployed network requests, and live GitHub Pages/WhatsApp behavior remain unverified. Official release links remain configurable.

## Rights
Confirm rights to use the supplied game-inspired characters, names and artwork in a public commercial product. CrewTasks is an independent Akaora product and is not presented as affiliated with Among Us. No Google Play, Apple App Store, Windows or web availability is claimed without official release links.
