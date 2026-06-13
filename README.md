# ELUNE Hair B2B Website

A clean static B2B WhatsApp quotation landing page for ELUNE Hair.

## Project Type

- Pure HTML
- CSS
- Small JavaScript
- No React
- No Next.js
- No Astro
- No cart
- No payment
- No login
- No database

## File Structure

```text
index.html
css/style.css
js/main.js
assets/logo/
assets/images/
README.md
```

## Local Preview

Open `index.html` directly in a browser, or run a simple local server:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Deploy To Cloudflare Pages

1. Push this folder to GitHub as `fengfeiyang365-web/elunehair-b2b-website`.
2. Open Cloudflare Pages.
3. Create a new project from the GitHub repository.
4. Build command: leave empty.
5. Build output directory: `.`.
6. Deploy.

## Push To GitHub

If this folder is already the repository root:

```bash
git init
git add .
git commit -m "Create ELUNE Hair B2B landing page"
git branch -M main
git remote add origin git@github.com:fengfeiyang365-web/elunehair-b2b-website.git
git push -u origin main
```

If this folder is inside a larger workspace, copy or move only this website folder into the GitHub repository before running the commands above.

## Maintenance Notes

- Website-ready product images are stored in `assets/images/`.
- Website logo assets are stored in `assets/logo/`.
- Keep buyer-facing copy focused on B2B quotation and WhatsApp communication.
- Do not add unconfirmed claims such as lowest price, factory direct, stock guarantee or company history.
