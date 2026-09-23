# shahnawazzafarsiddiquee-bit.github.io

Root of the GitHub Pages domain. It exists for one file:

- `.well-known/assetlinks.json` — Android looks for this at the **domain root**
  (`https://shahnawazzafarsiddiquee-bit.github.io/.well-known/assetlinks.json`)
  to verify the Karakhana Manager app (`com.brotherscreation.karkhanamanager`)
  owns the site. Without it the app opens with a browser address bar.
  Keep its fingerprints in sync with the app's signing keys (upload key and,
  after publishing, the Play App Signing key from Play Console → App signing).
- `.nojekyll` — lets GitHub Pages serve the `.well-known` folder.
- `index.html` — redirects the bare domain to the app at `/KarkhanaManager-/`.
