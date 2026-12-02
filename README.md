# Fajar Gustri Amanda — Portfolio

Personal portfolio of Fajar Gustri Amanda, Informatics student at UIN Sultan Maulana Hasanuddin Banten.
Live site: https://fajargustriamanda.my.id

A static site: one `index.html` with inlined CSS and JavaScript. No build step and no backend.

## Structure

```
index.html                 the whole site (content lives in the SITE_DATA object)
favicon.svg / .ico         browser tab icons
apple-touch-icon.png       iOS home-screen icon
CNAME                      custom domain for GitHub Pages
robots.txt, sitemap.xml    search engine hints
assets/
  images/                  og-image.png, profile-4x6.jpg, project screenshots
  docs/                    CV PDF
  certificates/            certificate files
```

## Updating content

Open `index.html`, find `SITE_DATA`, and edit the values:

| What | Field |
|---|---|
| Profile photo | `identity.photoUrl` |
| CV | `identity.cvUrl` (the Download CV button stays hidden while empty) |
| Email, GitHub, LinkedIn | `contactChannels.email`, `contactChannels.github`, `contactChannels.linkedin` (use full `https://` URLs) |
| Certificates | `url` on each entry in `certificates` |
| Case study details | `stack`, `decisions`, `outcome`, `screenshots` on the project |

Paths are relative to `index.html`, for example `./assets/docs/CV-Fajar-Gustri-Amanda.pdf`.
File names are case-sensitive on the server.

## Before publishing

- [ ] Fill email, GitHub and LinkedIn
- [ ] Add the CV PDF (no phone number or home address) and set `cvUrl`
- [ ] Add certificate files and set their URLs
- [ ] Add project screenshots and the case study fields
- [ ] Open every image and PDF directly by URL once the site is live

## Deploying with GitHub Pages

1. Settings → Pages → deploy from the `main` branch, root folder.
2. Set the custom domain to `fajargustriamanda.my.id`.
3. At the DNS provider, add the GitHub Pages A records for the apex domain and a `www` CNAME. Check the current values in the GitHub Pages documentation.
4. Enable "Enforce HTTPS" after DNS has propagated.

Everything in a public repository is publicly downloadable, including the CV and certificates.
