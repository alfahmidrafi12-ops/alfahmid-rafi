# Repo notes

## What this is
A single-file static portfolio site: `index.html` contains all markup, CSS and
vanilla JS. There is **no build step, package manager, or framework** — do not
add one unless the work actually requires it.

## Running it in the sandbox
`docker-compose.base44.yml` serves the bind-mounted `index.html` with stock
`nginx:alpine` on host port 3000. Because the file is mounted read-only rather
than baked into an image, edits to `index.html` are live after a page reload —
no rebuild or service restart needed.

```
docker compose -f docker-compose.base44.yml up -d
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/
```

## Why it failed to start before
There was no server and no compose file, so nothing ever listened on port 3000.
The repo's only commit renamed `rafi-portfolio_7.html` to `index.html`; the file
itself was always a valid standalone page. No application code needed changing.

## Verification
- `index.html` has one inline `<script>`; syntax-check it with
  `node -e "new Function(require('fs').readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1])"`.
- Interactions to exercise: the `✉ Contact` dropdown, the three nav modal
  buttons (`About AI` / `About Robotics` / `About Mechatronics`), and the
  scroll-triggered card reveal plus stat count-up.
- The nav buttons are intentionally hidden below 700px (`.nav-btns{display:none}`),
  so the modals are desktop-only by design.
