# Gosia Henderson – Sustainability Consultancy website

A simple static website (plain HTML and CSS, no build step).

- `public/index.html` – Home
- `public/about.html` – About
- `public/services.html` – Services
- `public/contact.html` – Contact
- `public/styles.css` – shared styling

The site files live in `public/`. Hosted on Cloudflare Workers as static assets (see `wrangler.jsonc`).
Cloudflare settings: build command **empty**, deploy command **npx wrangler deploy**.

Text highlighted in yellow on the site is placeholder text still to be replaced.
