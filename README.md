# MDZ Lotto — GitHub Pages build

This is a fully static build of the Vault Draw app. Drop the contents of this
folder into any static host. The build uses **relative asset paths** (`./assets/…`),
so it works whether your site is served from the root domain or a project
sub-path like `https://you.github.io/mdz-lotto/`.

## Deploy (easiest — drag & drop)

1. Create a new GitHub repo (e.g. `mdz-lotto`).
2. Upload **the contents of this folder** (not the folder itself) to the repo's
   default branch. Make sure `.nojekyll`, `index.html`, `404.html`, and the
   `assets/` folder are all at the repo root.
3. In the repo: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main` / `(root)`
4. Wait ~1 minute. Your site is live at
   `https://<your-username>.github.io/<repo-name>/`.

## Why `.nojekyll`?

GitHub Pages runs Jekyll by default, which ignores files/folders starting with
`_`. The empty `.nojekyll` file disables that so all assets are served as-is.

## Why `404.html`?

It's a copy of `index.html` so any deep-link / refresh on a sub-route still
loads the app (this app is single-page, so there are no real sub-routes, but
this keeps things robust).

## Need to rebuild from source?

The original Lovable project is the source of truth. This folder is just the
compiled output. Re-export from Lovable any time you change the app.
