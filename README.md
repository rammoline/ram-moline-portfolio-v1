# Ram Moline portfolio (v1 launch)

Static site: no build step. Everything runs from `index.html`.

- `index.html`  the whole site (text, layout, links, data)
- `media/`      compressed videos (.mp4) and their cover frames (.jpg)
- `img/`        film photography, cover art, designs, Freestyle carousel, hero photos
- `resume.pdf`  public résumé (home address and phone removed)
- `404.html`    "NO SIGNAL" page for broken links

## Updating
1. Add or replace files in `media/` or `img/`.
2. Edit `index.html` (or send it to Claude with the new content).
3. Commit with a clear message, e.g. "v2: added Spider-Verse edit".

## Going back to an older version
On GitHub: open the repository > History (clock icon) > pick a commit > "Browse files",
or open any commit and use the "..." menu > "Revert". In GitHub Desktop: History tab >
right-click a commit > "Revert changes in commit".

## Keep it small
Only commit compressed copies (never the 4K originals). Keep each file under 25 MB
if uploading through the browser.
