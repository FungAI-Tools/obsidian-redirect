# Obsidian Redirect for Porter

A single static HTML file that bounces `https://<yoursite>/?vault=X&file=Y` to
`obsidian://open?vault=X&file=Y`. Host it on any free static-hosting service
(GitHub Pages recommended) and Porter's Telegram status links become tappable
on mobile without exposing your local network.

## Why this exists

Telegram clients do not render `obsidian://` URLs as clickable links (neither
in plain text nor inside `<a href>` anchors), so the raw Obsidian deep link
never becomes tappable. Porter bounces through an `http(s)://` URL that
Telegram *does* render as a link. On your machine Porter serves that
redirector from `127.0.0.1:42874`; for mobile you need a public https URL,
which is what this file is for.

## One-time setup (GitHub Pages, ~5 minutes)

1. **Create a new public GitHub repo.** Name it anything, e.g. `obsidian-redirect`.
2. **Add `index.html`.** Copy the file in this directory (`scripts/obsidian-redirect/index.html`)
   into the root of your new repo. Commit to `main`.
3. **Enable GitHub Pages.** In the repo, go to Settings → Pages → Source:
   "Deploy from a branch", Branch: `main`, Folder: `/` (root), Save. Wait
   ~30 seconds for the first deploy. The settings page will show a URL like
   `https://YOUR_USERNAME.github.io/obsidian-redirect/`.
4. **Point Porter at it.** Edit Porter's `.env`:

   ```
   PORTER_REDIRECT_BASE=https://YOUR_USERNAME.github.io/obsidian-redirect
   ```

   (No trailing slash required; Porter strips it either way.)
5. **Restart Porter** so the new env takes effect:

   ```
   pm2 restart claudeclaw-porter-tg --update-env
   ```

That's it. Next time you share a YouTube link or any capture, the threaded
Telegram reply's "Go to Transcript" link will point at
`https://YOUR_USERNAME.github.io/obsidian-redirect?vault=CoreTech&file=…`.
Tapping it from phone or desktop opens the redirect page, which immediately
hands off to Obsidian.

## Privacy notes

- The redirector only sees `?vault=…&file=…` query strings. It never sees the
  content of your notes. Your actual vault stays local.
- GitHub's web server logs include URL query strings for requests. If your
  file names contain sensitive keywords, they may be logged by GitHub's
  infrastructure. For most note paths (e.g. `00_Inbox/sources/videos/<slug>.md`)
  this is fine. If not, host the same HTML on a platform whose logging
  posture you prefer (Cloudflare Pages, Vercel, Netlify, self-hosted, etc).
- The redirector is public — anyone with the URL can redirect *their own*
  browser to an obsidian URL of their choosing. That does nothing except
  open their own Obsidian app with the parameters they chose, so there is
  no meaningful attack surface.

## Alternative hosts

Any static host works. Paste `index.html` at the URL you want; the script
reads its own location.search for the `vault` and `file` params. Examples:

- **Cloudflare Pages**: `wrangler pages deploy .` then set `PORTER_REDIRECT_BASE`
  to the pages.dev URL
- **Vercel**: `vercel deploy` with the HTML in `public/index.html`
- **Netlify**: drag-drop upload to a new site
- **Self-hosted**: behind any HTTPS-terminating reverse proxy

## Local use only

If you never use Porter from mobile and only click links in Telegram Desktop
on the same machine where Porter runs, you can skip this entirely. Porter
already runs a local redirector at `http://127.0.0.1:42874/o` and the default
`PORTER_REDIRECT_BASE` points there.
