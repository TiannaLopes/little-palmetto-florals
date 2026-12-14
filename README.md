# Little Palmetto Florals website

A one-page site for Little Palmetto Florals, handmade flower gifts delivered around Boca Raton, FL.

## How to change things

Everything you'll want to change is in `index.html`, in the block marked **EDIT HERE** near the bottom:

- `EMAIL`: the address customers email their orders to.
- `PRODUCTS`: each gift's name, price and description.
- `ADDONS`: the card and ribbon add-ons and their prices.

### Using your own photos

1. Upload a photo into the `images` folder (on GitHub: open `images`, then **Add file > Upload files**). Portrait photos look best.
2. In `index.html`, set that gift's `img`, for example `img:"images/tote.jpg"`.

Until a gift has a photo, it shows a drawn placeholder.

## Putting the site live (GitHub Pages)

1. **Settings > General > Danger Zone > Change visibility**: make the repo public (free GitHub Pages needs a public repo).
2. **Settings > Pages**: under "Build and deployment", pick **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
3. After a minute or two the site is at https://tiannalopes.github.io/little-palmetto-florals/
