# NetSurge: support site

The public support, privacy and terms pages for the NetSurge app (iPhone and iPad), published with GitHub Pages. The app's code is in a separate, private repository; nothing here comes from it except the icon.

- `index.html`: support, common questions, data sources and credits
- `privacy.html`: privacy policy (the App Store answer is "Data Not Collected")
- `terms.html`: terms of use (Apple's standard EULA, plus notes on live data and words)
- `style.css`: the app's colors; no web fonts, scripts, cookies or analytics

Contact on every page: netsurge.support@icloud.com (an iCloud alias kept for NetSurge).

**Publishing:** in the repository's Settings, go to Pages and choose "Deploy from a branch", `main`, `/ (root)`. The site is then at `https://<account>.github.io/netsurge-site/`. That URL goes:
- in the App Store listing: Support URL `…/`, Privacy Policy URL `…/privacy.html`
- in the app: `src/core/contact.ts` (the support, privacy and terms links, and the User-Agent contact)
