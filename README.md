# Wild Symbiosis Tours

Dreamweaver-friendly static website for Wild Symbiosis Tours. No React, Node.js, or build process is required.

## Open in Dreamweaver

1. Download or clone this repository.
2. In Dreamweaver, choose **Site > New Site**.
3. Name it `Wild Symbiosis Tours` and select this repository folder as the local site folder.
4. Open `index.html` in Live View or Design View.

## Edit text

Visible text is in `index.html`. Section comments label the hero, tours, about, FAQ, and booking areas.

## Replace photographs

The easiest method is to replace the relevant file in `assets` while preserving its filename:

- `michelle-forest.png` — main hero image; portrait orientation works best.
- `michelle-professional.png` — Meet Michelle image; 4:5 portrait works best.
- `brand-artwork.png` — Wild Symbiosis brand artwork; wide landscape format works best.

If you change a filename, also update the corresponding `src="assets/..."` reference in `index.html`.

## Colors and typography

Site colors appear at the top of `styles.css` under `:root`. Change those six values to update the palette consistently. The site uses Italiana for headings and DM Sans for body text through Google Fonts.

## Contact links

Search `index.html` for:

- `mailto:` to update the booking email.
- `tel:` to update the phone number.
- `https://symbiosisconsult.com` to update the consulting-site link.

## Publishing

The `CNAME` file assigns the GitHub Pages custom domain `wild.symbiosisconsult.com`. After GitHub Pages is enabled for the repository, the domain DNS must point to GitHub Pages rather than the current Sites host. Do not change DNS until GitHub Pages reports a successful deployment.
