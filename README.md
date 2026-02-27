
# EGS NewCo — static site

A lightweight, no‑build static website generated from your pitch deck content. Host it free on GitHub Pages.

## Quick start (GitHub Pages)

1. Create a new **public** repo on GitHub named `egs-newco-site` (or any name).
2. Upload the contents of this folder to the repo root (or push via git).
3. In the repo, go to **Settings → Pages**.
4. Under **Source**, select `Deploy from a branch` → `main` branch → `/ (root)` and **Save**.
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute.

### Custom domain (still free if you own a domain)
- In **Settings → Pages**, add your domain, then create a `CNAME` record pointing to `<your-username>.github.io` with your DNS provider.

## Editing content
- Update any of the `.html` files or `assets/styles.css`.
- Replace placeholder images with your own in `/assets` and update `<img src>` paths.

## Contact form options (free)
- Replace the placeholder `<form action>` with:
  - `mailto:info@yourdomain.com` (opens user’s email client), or
  - A free form backend like Formspree’s free tier.

## Local preview
Just open `index.html` in your browser. No build tools required.
