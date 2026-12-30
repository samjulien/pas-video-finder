# PAS video finder

A faster way to browse the 826 videos in the PAS.org library. Titles open on pas.org, where you need to be signed in to watch.

Live at https://pas-video-finder.netlify.app

## Run it

It's a static site with no build step:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly won't work, because browsers block the data files.

## Data files

| File | What it holds |
| --- | --- |
| `catalog.json` | One video per line: PAS id, year (0 for oral histories), area codes, name, description, session type, virtual (0 or 1), topics |
| `images.json` | Optional pictures, `{"44523": "https://..."}`. Videos without one show a drawn tile |
| `lengths.json` | Running times in seconds, `{"44523": 3071}`. The length filter appears once this has data |
| `views.json` | View counts, `{"44523": 18}`. The "Popular" sort appears once this has data |

The PAS id is also the link: `https://pas.org/?p=44523`.

## Good to know

- The catalog was copied on December 29, 2026.
- Topics and session types come from matching words in titles and descriptions. They cover about a third of the videos; many of the rest are concerts or have no description on PAS.
- Saved and watched marks live in the browser (`localStorage`), so they don't sync between devices.
- This is an unofficial project, not run by PAS.
