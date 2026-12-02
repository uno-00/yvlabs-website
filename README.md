# YV Labs Website

Official website for **YV Labs**, a web development agency in Nueva Ecija, Philippines.

Live: **https://yvlabs.online**

## What's inside

A single-page static site (plain HTML, CSS and JavaScript, no build step):

- Hero with a live demo showcase that rotates through client sites in a laptop / tablet / phone frame
- Tech stack marquee, services, portfolio with live previews, about and stats
- Testimonials, consultation booking calendar, FAQ, newsletter sign-up
- Smooth scrolling ([Lenis](https://github.com/darkroomengineering/lenis)) and scroll-reveal animations

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The whole site (markup, styles and scripts) |
| `assets/` | Logo, favicon, Apple touch icon, social share image |
| `.htaccess` | Forces HTTPS / non-www, caching and compression on Hostinger |
| `robots.txt`, `sitemap.xml` | Search engine indexing |

## Editing content

Most content lives in the config block near the top of the `<script>` in `index.html`:

- `CONTACT_EMAIL`: where booking requests are sent
- `SERVICES`, `PROJECTS`, `TESTIMONIALS`, `FAQS`, `STACK`, `SLOTS`

## Run locally

Open `index.html` in a browser, or serve the folder with any static server, for example:

```bash
npx serve .
```

## Deploy to Hostinger

1. hPanel → **Websites** → yvlabs.online → **Manage** → make sure **SSL** is active.
2. **File Manager** → `public_html` → upload `index.html`, `.htaccess`, `robots.txt`, `sitemap.xml` and the `assets/` folder.
3. Visit https://yvlabs.online.
