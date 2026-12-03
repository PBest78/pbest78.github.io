# Peter Best website

Seven responsive static pages for `PBest78/pbest78.github.io`. No build step, framework, hosting account or DNS change is required.

## Review locally

Open `index.html` in a browser and follow the navigation through Home, About, Qualifications, Research, Publications, Education and Contact. The site uses local relative links and one original headshot file in `assets/`.

The About page links to Peter's JustGiving fundraiser. Open that link to see the current total on JustGiving.

## Upload to GitHub Pages

1. Review the private `REVIEW_NOTES.md` delivered separately from this ZIP. It is intentionally excluded from the website files.
2. In the `PBest78/pbest78.github.io` repository, upload the **contents of this folder** to the repository root. Keep `assets/` as a folder and keep all seven `.html` files beside `index.html`.
3. Commit the files. In repository **Settings → Pages**, choose **Deploy from a branch**, `main`, and `/ (root)` if Pages is not already configured.
4. When GitHub reports deployment, check `https://pbest78.github.io/` on a phone and desktop. Follow all seven publication links and test the email, LinkedIn and ORCID links.

There is no `CNAME` file. This package does not alter domain or DNS settings.

## Files

- `index.html`, `about.html`, `qualifications.html`, `research.html`, `publications.html`, `education.html`, `contact.html`: the seven pages.
- `assets/styles.css`: shared responsive design and the new website banner graphic.
- `assets/peter-best-original.png`: an unmodified copy of the supplied headshot.
- `assets/peak-district-banner-original.png`: the unmodified supplied artwork. CSS shows only its landscape portion in the narrower website banner.
- `robots.txt` and `sitemap.xml`: search engine discovery for the GitHub Pages address.

The website banners are new HTML/CSS compositions using the Peak District photograph from the supplied artwork, together with its burgundy palette and financial motifs. They do not display the full LinkedIn banner or repeat its embedded text.
