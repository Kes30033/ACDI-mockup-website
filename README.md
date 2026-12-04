# ACDI website

**Live site: https://theacdi.com**

The public website for the Advanced Clinical Design Institute. Plain HTML, CSS, and JavaScript with no build step, published with GitHub Pages.

## Edit on a computer

For people working on the site's code. To view the site, use the live link above.

```bash
python3 -m http.server 4173
```

This starts a private preview at `localhost:4173`, which only opens on the computer running it. Changes pushed to `main` go live on theacdi.com within a few minutes.

## Pages

- `index.html`: home
- `institute.html`: mission, principles, leadership, growth approach
- `pathway.html`: the four tiers, clinical reality gallery, credential, Fellowship, common questions
- `who-we-serve.html`: participants, sponsors, validators, partners, affiliates
- `get-involved.html`: interest form (not connected to a service yet)
- `404.html`: page not found

## Search and sharing

- `robots.txt` and `sitemap.xml` tell search engines what to index. Update the `lastmod` dates in the sitemap when pages change.
- Each page has a canonical link and link-preview tags. The preview image is `assets/img/share-card.jpg` (1200 × 630).

## Fonts and photos

- Newsreader and Hanken Grotesk are served from `assets/fonts` under the SIL Open Font License (license files alongside).
- Stock photos come from Shutterstock and Unsplash. Patient photos are used with consent and have identifying details blurred.

## Still to do

- Connect the interest form and add a privacy policy, since the form collects personal details.
