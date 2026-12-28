# hivemindhoney-web
Hive & Heather web app for www.hivemindhoney.co.uk (compiled static site)

The live site is the `gh-pages` branch, currently the Macaly-free build from `ff147cf` (bundled `assets/assets/demo-honey-bee.f6aa3fc240905fc293dff513491b6515.jpg` and `_expo/static/js/web/__common-d8714ca5324e7b78a43198ab750f3b7c.js`).

`site/` and `patches/` are an older publish recipe. They rebuild the previous bundle `__common-c6f480740a4811c97a1271e48541cbb9.js` from pinned gh-pages commit `cc4ddf38`. The publish workflow no longer applies those patches and no longer force-pushes that snapshot. A push to `main` leaves the Macaly-free `gh-pages` build unchanged, and restores `ff147cf` only if `gh-pages` contains `macaly-user-data.dev` or the old bundle.
