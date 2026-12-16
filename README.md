# My-Portfolio

A single-page front-end portfolio: one HTML file with its CSS and JavaScript inline, plus a small `assets/` folder. No build step, no framework.

## Sections

- **Hero** — name, role, stack icons, and a small code card.
- **About** — a short bio and a photo.
- **Experience** — freelance front-end work, front-end training, military service.
- **Formation** — the courses and training behind the work.
- **Projects** — six real projects with screenshots taken from the live sites.
- **Contact** — LinkedIn, GitHub, email, Instagram.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The whole page: markup, styles, and behaviour |
| `assets/ahmed.jpg` | Photo used in the About block (1086×1448) |
| `assets/shots/` | Project screenshots (800×500) |
| `assets/favicon.svg` | Favicon |

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Notes

Dates and course durations that are not yet confirmed are marked in Arabic in the page, e.g. `[اكتب التواريخ]`. Replace them with the real ones when known.
