# Deploying the Invite Landing Page on Vercel

This repository is a monorepo (Flutter app + Firebase). If you deploy it on Vercel,
you usually want to serve only the invite landing page located at:

`firebase/hosting/public/index.html`

## Option A (recommended): deploy using the included `vercel.json`

This repo includes a root-level `vercel.json` that:

- Uses the "Other" preset (`"framework": null`)
- Skips the build step (`"buildCommand": null`)
- Serves static files from `firebase/hosting/public`
- Adds an SPA rewrite fallback to `/index.html`

### Vercel Project Settings

When importing the repository in Vercel Dashboard:

1. **Root Directory**: leave empty (repo root)
2. **Framework Preset**: leave as detected (or set to **Other**)
3. **Build Command**: no build needed (the config sets this)
4. Deploy

## Option B: deploy by setting the Root Directory to the landing page folder

If you prefer no `vercel.json`, set:

- **Root Directory**: `firebase/hosting/public`
- **Framework Preset**: Other
- **Build Command**: empty (skip build)

Then deploy.
