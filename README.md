# Developer site (GitHub Pages)

Use this folder as the source for a **single site** that hosts privacy policies (and later support pages) for every app you publish.

## Recommended setup

1. Create a GitHub repo named **`YOUR_GITHUB_USERNAME.github.io`**  
   Example: `vittorjoao.github.io` → public URL `https://vittorjoao.github.io/`

2. Copy the contents of this `developer-site/` folder into that repo (root or `/docs` — see below).

3. Enable **GitHub Pages**  
   Repo → **Settings** → **Pages** → Source: **Deploy from branch**  
   - If files are in repo root: branch `main`, folder `/ (root)`  
   - If files are in `docs/`: branch `main`, folder `/docs`

4. In each app’s `app.json`, set:
   ```json
   "privacyPolicyUrl": "https://YOUR_GITHUB_USERNAME.github.io/plain-meditation/privacy.html"
   ```

5. Paste the same URL in **Google Play Console** → App content → Privacy policy.

## URLs for Plain Meditation

| Page | URL |
|------|-----|
| Privacy | `https://YOUR_GITHUB_USERNAME.github.io/plain-meditation/privacy.html` |
| Developer home | `https://YOUR_GITHUB_USERNAME.github.io/` |

Replace `YOUR_GITHUB_USERNAME` before release.

## Adding another app later

1. Copy `plain-meditation/privacy.html` to `your-new-app/privacy.html`
2. Edit app name and any app-specific details
3. Link from `index.html`
4. Point the new app’s Play listing to the new URL

No need to create a new repo per app.
