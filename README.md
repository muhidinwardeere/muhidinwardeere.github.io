# muhidinwardeere.github.io

Site root for GitHub Pages. It holds:

- `.well-known/assetlinks.json`: proves the Deyn Book Android app belongs to
  this website, so it opens full screen (Trusted Web Activity). It contains
  only the public fingerprint of the signing key, never the key itself.
- `index.html`: sends visitors to the app at `/Debt_Tracking_app/`.
- `.nojekyll`: lets GitHub Pages serve the `.well-known` folder.
