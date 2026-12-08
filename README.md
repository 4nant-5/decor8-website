# Decor8 website — self-hosting guide

This is a plain static website: one HTML file plus an `img` folder. No server,
database or build step is required.

## Files
- `index.html` — the whole site (catalogue, quote drawer, gallery)
- `img/` — your project photos (full-size + thumbnails)

## Easiest ways to put it online (free)
1. **Netlify Drop** — go to https://app.netlify.com/drop and drag this whole
   folder in. You get a live link in seconds; add a custom domain later from
   its settings.
2. **GitHub Pages** — create a repository, upload these files, then turn on
   Pages (Settings → Pages → Deploy from branch). Free, and works well with a
   custom domain.
3. **Any regular web hosting** (GoDaddy, Hostinger, etc.) — upload `index.html`
   and the `img` folder via their File Manager or FTP to the site's root.

Whichever you choose, once it's live:
- Point your domain (e.g. `decor8.in`) at it if you have one — a QR code
  should point at a permanent link, so pick the address first and keep it.
- Generate a QR code for that final URL (e.g. at https://www.qr-code-generator.com)
  and print it on your visiting card.

## Editing the catalogue
Open `index.html` in any text editor and find the `CATALOGUE` array near the
bottom (inside the `<script>` tag). Each entry is one category card:

    {
      id:'modular-kitchen', label:'Modular Kitchen',
      desc:'...a short description...',
      images:[
        {file:'kitchen-yellow-brown', caption:'...'},
        {file:'kitchen-mauve-glass', caption:'...'}
      ]
    }

To add another photo to an existing category (so it does NOT create a new
card, just adds to "View More"):
1. Put the image file in `img/` — ideally two sizes: `name.jpg` (full size)
   and `name-thumb.jpg` (smaller, used for the grid cover/thumbnails).
2. Add `{file:'name', caption:'...'}` to that category's `images` array.

To add a whole new category, copy one of the objects in `CATALOGUE`, give it a
new `id`, and fill in its own images.

## Contact details
Phone and WhatsApp number (+91 94539 79477) and email (decor8lko@gmail.com)
appear in a few places — search for them in `index.html` to change them
everywhere at once.

## The quote form
There is no backend: submitting the form opens a pre-filled WhatsApp chat and
an email draft addressed to decor8lko@gmail.com, and the visitor sends it
themselves. If you want enquiries to land automatically in your inbox or a
spreadsheet with no tap needed, the usual free options are:
- A Google Form linked to a Google Sheet, with an email notification add-on
- A service like Formspree or Web3Forms (free tier), pointing the form's
  `action` at their endpoint
Ask if you'd like help wiring either of these in.
