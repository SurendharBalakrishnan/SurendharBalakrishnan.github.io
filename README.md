# Surendhar Balakrishnan — Portfolio Website

A single-file, static personal portfolio site. No build step, no dependencies — just open `index.html` in a browser, or publish it to GitHub Pages for a shareable link.

## What's inside `index.html`

Hero intro · About · Skills (Backend/Web, Data/BI, Tools) · Experience timeline · Projects · Education & certification · Contact. Fully responsive (works on mobile).

## Preview it now

Double-click `index.html` — it opens in your browser. That's the whole site.

## Publish to GitHub Pages (your shareable link)

**Option A — as your main site (cleanest URL):**

1. On github.com, create a repo named exactly `SurendharBalakrishnan.github.io` (use your GitHub username).
2. In this folder:

   ```bash
   cd portfolio-website
   git init
   git add .
   git commit -m "Portfolio website"
   git branch -M main
   git remote add origin https://github.com/SurendharBalakrishnan/SurendharBalakrishnan.github.io.git
   git push -u origin main
   ```

3. Your site is live in ~1 minute at **https://SurendharBalakrishnan.github.io** — that's the link to put on Naukri, LinkedIn and your resume.

**Option B — as a project repo:**

Push to any repo (e.g. `portfolio`), then Settings → Pages → Source: `main` / root. URL becomes `https://SurendharBalakrishnan.github.io/portfolio`.

## Before you publish — update these

- **Profile photo:** the site uses an "SB" monogram. To use your real photo, add `me.jpg` to this folder and replace the `<div class="avatar">SB</div>` block with `<img src="me.jpg" alt="Surendhar" style="width:220px;height:220px;border-radius:28px;object-fit:cover">`.
- **MailFlow links:** they point to `github.com/SurendharBalakrishnan/mailflow-laravel`. Push that repo (from the `mailflow-laravel` folder) so the links work, or update them.
- **Email/phone:** currently `surendharkrishnanece@gmail.com` / `+91 97901 82718` — change if you'd prefer different contact details.

## Editing

Everything (content + styling) is in `index.html`. Text lives in the sections; colors are CSS variables at the top (`--brand`, `--accent`). Ask me to tweak the design, add projects, or change the wording anytime.
