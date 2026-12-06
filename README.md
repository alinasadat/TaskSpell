# TaskSpell

A mobile-friendly AI task breakdown tool. Type a big task, tap the wand, and it splits into small steps. Pick how small with the 1–5 star scale. Tasks are saved in the browser.

It's one static page (`index.html`). There's no build step and nothing to install.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript |
| `manifest.webmanifest`, `icon.svg` | Let people "Add to Home Screen" on a phone so it opens like an app |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `worker/` | Optional: a small server that keeps your API key secret (Option B) |

## Publish on GitHub Pages

1. Create a new **public** repository on GitHub, for example `taskspell`.
2. Upload every file in this folder (or `git push` it).
3. In the repo, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/taskspell/`.

Or from a terminal:

```bash
cd taskspell
git init && git add . && git commit -m "TaskSpell"
gh repo create taskspell --public --source=. --push
gh api -X POST repos/{owner}/taskspell/pages -f "source[branch]=main" -f "source[path]=/"
```

## Turn on the AI: pick one option

GitHub Pages only serves files. It can't keep a secret, so **never put your API key in `index.html`**: anyone could read it there.

### Option A: each person uses their own key (simplest)

Do nothing more. Each person taps the **gear** in the app and pastes their own Anthropic API key from [console.anthropic.com](https://console.anthropic.com). The key is stored in their browser only and sent straight to Anthropic. This suits personal use or a small group.

### Option B: you pay, nobody needs a key (a free Cloudflare Worker)

1. Make a free account at [cloudflare.com](https://dash.cloudflare.com/sign-up).
2. In `worker/worker.js`, change `YOUR-USERNAME` in `ALLOWED_ORIGINS` to your GitHub username.
3. Deploy:
   ```bash
   cd worker
   npx wrangler login
   npx wrangler secret put ANTHROPIC_API_KEY   # paste your key when asked
   npx wrangler deploy
   ```
   It prints a URL like `https://taskspell-proxy.YOUR-NAME.workers.dev`.
4. In `index.html`, find `const CONFIG=` and set the proxy URL:
   ```js
   const CONFIG={proxyUrl:'https://taskspell-proxy.YOUR-NAME.workers.dev',model:'claude-haiku-5-5'};
   ```
5. Push the change. The gear now says AI is already connected.

The Worker fixes the model and the length cap and accepts only requests from your site. That limits misuse but can't stop it. Set a monthly spend limit in the Anthropic Console as well.

## Try it on your computer

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Customize

- **Colours:** the `:root{...}` line near the top of `index.html` (`--bg`, `--indigo`, `--lilac`, `--gold`).
- **AI model:** `CONFIG.model` (and `MODEL` in the Worker).
- **What the AI is asked:** the `prompt` text inside `breakdown()`.
