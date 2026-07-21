# Deploying the landing page (free — GitHub + Cloudflare Pages)

This folder is a complete static site: `index.html` + an `images/` folder. No build step needed.

## Option A — fastest (Cloudflare Pages direct upload, no GitHub needed)

1. Go to https://dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Give it a project name (e.g. `brook-n-bob`).
3. Drag the whole `site` folder (containing `index.html` and `images/`) into the upload box.
4. Click **Deploy**. Cloudflare gives you a live URL in under a minute, like `brook-n-bob.pages.dev`.
5. Optional: under the project's **Custom domains** tab, connect a domain you own if you have one.

This option needs no GitHub account at all — good if you want it live in the next 10 minutes.

## Option B — GitHub + Cloudflare Pages (auto-updates when you edit later)

1. On https://github.com, click **New repository**. Name it `brook-n-bob-site`, keep it public, don't add a README (we already have files).
2. On the new repo's page, click **uploading an existing file** and drag in `index.html`, `marketing-plan.md`, and the `images` folder.
3. Commit the files.
4. In Cloudflare dash → **Workers & Pages** → **Create** → **Pages** → **Connect to Git** → pick the `brook-n-bob-site` repo.
5. Build settings: leave **Build command** blank and **Build output directory** as `/` (this is a static site, nothing to build).
6. Click **Save and Deploy**.

With this option, any future edit you push to GitHub automatically redeploys the live site.

## After it's live

- Put the live URL in your bio on TikTok, Instagram, Reddit, and Goodreads.
- Double check the Amazon buy button on the deployed page actually opens the right listing.
- The page is mobile-responsive already — check it once on your phone after deploying.
