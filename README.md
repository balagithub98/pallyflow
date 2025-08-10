# Pallyflo — About (Static Site)

This is a ready-to-deploy static site for an **About Pallyflo** page.

## Structure
- `index.html` — Semantic content with sections for Who We Are, What We Do, Mission, Vision, Values, Contact.
- `assets/css/styles.css` — Responsive, accessible styles (mobile-first).
- `assets/img/` — Placeholder SVG illustrations. Replace with brand assets as needed.
- `netlify.toml` — Pretty URLs and basic security headers.

## Quick Start (Local Preview)
Just open `index.html` in your browser.

## Deploy to Netlify (Drag-and-Drop)
1. Zip the folder (already provided as `pallyflo-about.zip`).
2. In Netlify App, go to **Sites** → **Add new site** → **Deploy manually**.
3. Drag-and-drop the ZIP — Netlify will publish instantly with a random URL you can rename.

## Deploy to Netlify (Git + Continuous Deploy)
1. Create a new Git repository and push this folder to it (GitHub, GitLab, or Bitbucket).
2. In Netlify App, **Add new site** → **Import an existing project** → choose your repository.
3. Build settings:
   - **Build command**: _none_ (this is a static site)
   - **Publish directory**: `/` (root)
4. Click **Deploy site**.

## Deploy with Netlify CLI (Command Line Interface)
1. Install: `npm install -g netlify-cli`
2. Authenticate: `netlify login`
3. From the project root:
   - First-time setup: `netlify init` (choose **Deploy a site** → connect to your team)
   - Deploy a draft (preview): `netlify deploy --dir .`
   - Deploy production: `netlify deploy --dir . --prod`

## Custom Domain & HTTPS
- In Netlify: **Site settings** → **Domain management** → **Add custom domain**.
- Follow the DNS (Domain Name System) instructions to point your domain (usually a CNAME to `your-site.netlify.app`).
- Netlify automatically provisions HTTPS (Hypertext Transfer Protocol Secure) certificates via Let’s Encrypt.

## Replace Content & Images
- Edit text in `index.html`.
- Replace placeholder SVGs in `assets/img/` with your own images (keep the same filenames or update the `src` paths).

## Notes
- No build pipeline required. Pure HTML (HyperText Markup Language), CSS (Cascading Style Sheets), and SVG (Scalable Vector Graphics).
- Lighthouse-friendly: semantic elements, skip link, proper contrast, responsive layout.
