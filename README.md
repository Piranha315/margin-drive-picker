# Drive picker page

A static page that shows Google's file Picker and hands the choice back to The Margin iOS app (TheMarginDev).
No build step, no server code, no third-party scripts besides `https://apis.google.com/js/api.js`.

## Contract

The app opens `https://<host>/margin-drive-picker/#access_token=...&key=...&app_id=...&return=themargin-dev`
inside `ASWebAuthenticationSession`. Everything is in the URL **fragment**, so nothing reaches the host's logs, and
the page clears the fragment with `history.replaceState` as soon as it has read it.

| fragment key   | meaning                                                         |
|----------------|-----------------------------------------------------------------|
| `access_token` | the person's Google OAuth token with the `drive.file` scope     |
| `key`          | Picker API key (restricted to the Picker API and this origin)   |
| `app_id`       | Google Cloud project number                                     |
| `return`       | URL scheme to return to: `themargin-dev` or `themargin` only    |

The page redirects to `themargin-dev://drive-picked?ids=<id,id>&mimes=<mime,mime>` (each value URL-encoded), or
`themargin-dev://drive-picked?cancel=1`. The app then downloads the files itself; the token never goes anywhere but Google.

## Publishing (GitHub Pages)

Copy `index.html` to the root of a repo named `margin-drive-picker` and enable Pages (branch `main`, root).
It is then served at `https://piranha315.github.io/margin-drive-picker/`. Then, in Google Cloud:

1. Web client: add `https://piranha315.github.io` under Authorized JavaScript origins.
2. Picker API key: if you add an HTTP-referrer restriction, use `https://piranha315.github.io/*`.

No CSP is set on purpose: the Picker loads scripts and frames from several Google domains.
