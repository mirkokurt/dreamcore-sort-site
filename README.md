# Support site

Static pages for the Play Store (spec 07, section 5): privacy policy and support, English and Italian. They are published from the separate **public** repository `dreamcore-sort-site` with GitHub Pages: copy the content of this folder there. Add `app-ads.txt` (the line AdMob shows) at the root of that site.

The app button "Privacy policy" opens the page whose address is passed at build time with `--dart-define=PRIVACY_URL=...` (the `PRIVACY_URL` variable of `release.yml`).
