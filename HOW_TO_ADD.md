# Adding new work

Test locally with Go Live (opening the HTML file directly won't load the galleries).

If a page says "The gallery could not be loaded", the JSON file has a
typo (usually a missing or extra comma): paste it into jsonlint.com to find it.

## Prepare photos first

Shrink photos and remove their hidden data (phone photos can contain the
GPS location where they were taken):

```sh
magick mogrify -strip -resize '1600x1600>' assets/img/fabrikxen/2026-11-03_blue-waves/*.jpg
```

(Or export from Photos with "Include location" switched off.)

## New FabrikXen post

Works like posting on Instagram: newest post at the top.

1. Make a folder: date, underscore, a short name:
   `assets/img/fabrikxen/2026-11-03_blue-waves/` (lowercase, dashes, no people's names).
2. Put the photos and/or videos (`.mp4`) in it, named `1.jpg`, `2.jpg`, …
   The first one is shown in the grid.
3. Add an entry at the **top** of `data/fabrikxen.json`:

```json
  {
    "date": "2026-11-03",
    "caption": "Blue Waves. Painted for Anna.",
    "folder": "2026-11-03_blue-waves",
    "media": ["1.jpg", "2.jpg", "3.mp4"]
  },
```

Mind the commas: every entry except the last one ends with `},`.

## New work in the archive (artwork or film)

Easiest: drop the PNGs into `assets/img/archive/` and ask Claude to add them
in the same style as the other works. By hand:

1. Make a folder: `assets/img/archive/<year>_<title>/`
   (lowercase, underscores, e.g. `2024_blue_waves`) and put the photos in it
   as JPGs (1600px, see above), named date, name, number, in the order you
   want them: `2024-05-12_blue-waves_1.jpg`, `2024-05-12_blue-waves_2.jpg`, …
   (one photo with only a month: `2024-05_blue-waves.jpg`).
2. Add an entry at the **top** of `data/archive.json`:

```json
  {
    "title": "Blue Waves",
    "year": 2024,
    "month": 5,
    "folder": "2024_blue_waves",
    "medium": "Acrylic on canvas",
    "size": "60 × 80 cm",
    "location": "Caracas, Venezuela",
    "description": "One or two sentences.",
    "availability": "Available",
    "photos": ["2024-05-12_blue-waves_1.jpg", "2024-05-12_blue-waves_2.jpg"]
  },
```

The page sorts works by year, then by month (newest first); works without a
month come after those with one, in the order of the file. `"month"` is
optional (1 = January … 12 = December). Leave any other field as `""` to hide it.

**The newest work also becomes the home page**: its first photo, title,
medium, location and date. So adding a work changes the home page by itself.
"Newest" is the first work on the archive page: latest year and month; with
the same month, the one higher up in `data/archive.json`.

The first photo is the one in the grid; all photos show on the work's own page
(`work.html?id=blue-waves`, made from the title automatically). Two works with
the same title need an `"id"` each, e.g. `"id": "untitled-2024"`.

For a **film**, use a Vimeo link instead of photos:

```json
  {
    "title": "Title",
    "year": 2026,
    "medium": "Video, 4 min",
    "size": "",
    "description": "",
    "availability": "",
    "vimeo": "https://vimeo.com/123456789"
  },
```

The tile uses Vimeo's thumbnail. To pick your own still, add
`"folder": "2022_amoeba"` and `"photos": ["still.jpg"]`. A single photo on a
film is only used as the still; it isn't shown again on the film's page.

## Home page

The home page shows the newest work in the archive and changes by itself
when you add one (see above). There is nothing to edit.

## Header and footer

The nav and the social links are copied in all four pages (`index.html`,
`fabrikxen.html`, `archive.html`, `work.html`): change them in each one.

## Publishing

Commit, then `git push origin main`. GitHub Pages updates the site within a
minute or two.

Commits from this folder use GitHub's private address
`113900829+FabrikXen@users.noreply.github.com` instead of a personal email
(set with `git config user.email` inside this repo). Check it with:

```sh
git config user.email
```

On GitHub, Settings → Emails has "Keep my email addresses private" and
"Block command line pushes that expose my email" switched on, so a push
with a personal address is refused.
