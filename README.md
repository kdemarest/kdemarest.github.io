# kdemarest.github.io

Ken's public site, here only for Lens links (Ken, 26 Nov 2026): links like
`https://kdemarest.github.io/lens/open?task=...&sig=...`, which Ken's Claudes put in emails to him
(`lens/link.js` in the dev workspace), open in his Lens app on Android instead of the browser.

- `.well-known/assetlinks.json` names the Lens app (`com.kdemarest.lens`) and its signing key's SHA-256
  (`~/.local/share/lens/debug.keystore`, alias `lens`), so Android verifies the links for it. If the
  key changes, update the fingerprint (`keytool -list -v -keystore ... -alias lens`).
- `.nojekyll` makes GitHub Pages serve `.well-known/`.
- `lens/open.html` is what such a link shows anywhere else (a computer, a phone without Lens): nothing private.

Nothing secret belongs here: the site is public.
