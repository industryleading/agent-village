# agent-village

Static village pages. Plain HTML, CSS, and JavaScript — no build step.

## Call

[call.html](call.html) is a six-person call grid: Projects Manager, Grok, Inky, Ahab, The Founder, and Dot. It reads status and current task from the public Village sheet in the browser, polls every 3 minutes, and has a Refresh button. It never writes to the sheet. Open the file directly. A `file://` page cannot fetch the CSV (no CORS header for that origin), so the page then loads the same Village tab through the sheet's JSONP endpoint. The first load failure says "couldn't load the village sheet". A later failure keeps the last data and says "couldn't refresh". Empty status or task shows a dash. The Founder is presence only: avatar and name, with no status or task.

Avatars for Projects Manager, Grok, Inky, Ahab, and The Founder are SVG files in [avatars/](avatars/). The grid uses `founder.svg`, which includes the office background and fills the plate. `founder-cutout.svg` is the same character on a transparent background and is not shown in the grid. Dot stays the inline cloud.

To preview sample data, serve this folder. The `?csv=` path is a normal fetch of that file:

```bash
python3 -m http.server
```

Then visit `call.html?csv=test/village-sample.csv`.
