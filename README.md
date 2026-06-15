# Chameleon Dancer — Legal (public)

These files are meant for a **separate public GitHub repo**, not your private app repo.

GitHub Pages on a **private** repo does not give you a free public URL. Create a new **public** repo and publish only these files.

## Your public URLs (after setup)

| Page | URL |
|------|-----|
| **Privacy policy** (use this in App Store / Play Console) | https://apongos.github.io/chameleon-dancer-legal/privacy.html |
| Terms of use | https://apongos.github.io/chameleon-dancer-legal/terms.html |
| Index | https://apongos.github.io/chameleon-dancer-legal/ |

## Setup (about 3 minutes)

### 1. Create a public repo on GitHub

1. Go to https://github.com/new
2. Repository name: `chameleon-dancer-legal`
3. Visibility: **Public**
4. Do **not** add a README (you already have one)
5. Click **Create repository**

### 2. Push these files

In Terminal:

```bash
cd /Users/alvincepongos/Personal/Cursor_Projects/who-is-the-chameleon-dancer/legal-site-public
git init
git add .
git commit -m "Add privacy policy and terms pages."
git branch -M main
git remote add origin git@github.com:apongos/chameleon-dancer-legal.git
git push -u origin main
```

(Use HTTPS remote if you prefer: `https://github.com/apongos/chameleon-dancer-legal.git`)

### 3. Turn on GitHub Pages

1. Open https://github.com/apongos/chameleon-dancer-legal/settings/pages
2. **Build and deployment → Source:** Deploy from a branch
3. **Branch:** `main` → folder **`/ (root)`** → Save

Wait 1–2 minutes, then open the privacy URL above.

## What to paste in store listings

**Privacy policy URL:**

```
https://apongos.github.io/chameleon-dancer-legal/privacy.html
```

**Terms of use URL (if asked):**

```
https://apongos.github.io/chameleon-dancer-legal/terms.html
```

## Updating later

Edit the HTML here, commit, and push to the public `chameleon-dancer-legal` repo. Pages updates automatically.
