# Elpazio Limited — Website Rebuild

A lightweight, responsive multi-page corporate website built with semantic HTML, CSS and vanilla JavaScript. It is designed for static hosting and avoids a build-time dependency chain.

## Pages

- Home (`index.html`)
- About Elpazio (`about.html`)
- Products (`products.html`)
- Solutions (`solutions.html`)
- Industries (`industries.html`)
- Technology brands (`partners.html`)
- Projects & experience (`projects.html`)
- Contact (`contact.html`)
- Editorial verification notes (`content-notes.html`)

## Local preview

From this directory run:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`. The site uses external Google Fonts and remote image URLs; local preview requires internet access for those assets.

## Deployment

The repository is configured for static deployment to Netlify (`netlify.toml`). Import the repository into Netlify and set the publish directory to `.`. The enquiry form uses Netlify Forms markup; after deployment, enable form detection and configure notification recipients. The form will not collect submissions from a generic static host without a form backend.

GitHub Pages is also possible, but the contact form must be connected to a supported form backend before production use.

## Before go-live

Read `CONTENT-VERIFICATION.md` and `ASSET-CREDITS.md`. The existing Elpazio domain could not be retrieved during this audit. Contact details, approved partner roster, exact product catalogue, current service scope, project evidence and image usage permissions remain sign-off items.

## Technology

- HTML5 semantic pages
- CSS3 responsive design system
- Vanilla JavaScript interactions and product filtering
- Netlify Forms-ready enquiry form
- XML sitemap, robots.txt, canonical and Open Graph metadata
- JSON-LD company schema pending official contact/address confirmation (not included to avoid inventing details)
