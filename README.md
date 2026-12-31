# kingsgrovegames.com

The Kingsgrove Games website: plain HTML and CSS, served by GitHub Pages
from the root of `main`. Push to `main` and it's live within a minute or two.

- `index.html`: home (Ballicade, coming to Android, and Crestmarch, in the making)
- `privacy.html`: the privacy policy the Play listing links to. Update it
  before any build that adds analytics, crash reporting or ads ships.
- `contact.html`: contact and the Impressum (German law, § 5 DDG).
  The pink `[...]` placeholders still need the real name, address and phone.
- `img/logo.svg`, `img/icon.svg`, `favicon.ico`: the logo and the tab icon.
- `style.css?v=...` in the three pages: change the value whenever `style.css`
  changes, or returning visitors get the new page with the old styles for up
  to 10 minutes (`shasum style.css | cut -c1-8`). A changed picture needs a
  new file name or its own `?v=` for the same reason.
- `CNAME`: the custom domain for GitHub Pages.

## DNS (Squarespace, Custom records)

The domain is registered at Squarespace and managed by Google Workspace.
Leave the Google Workspace records (MX, TXT, DKIM) alone. The site needs:

| Host | Type | Data |
|---|---|---|
| @ | A | 185.199.108.153 |
| @ | A | 185.199.109.153 |
| @ | A | 185.199.110.153 |
| @ | A | 185.199.111.153 |
| www | CNAME | auroribus.github.io |

No cookies, analytics or third-party fonts or scripts on the site: the
privacy policy says so, so keep it true.
