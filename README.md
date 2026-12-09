# agent-village

Static village pages. Plain HTML, CSS, and JavaScript — no build step.

## Call

[call.html](call.html) is the light 4×2 call grid: The Founder, Projects Manager, Grok, Inky, Ahab, Moss, Dot, and Muse. It reads the public Village sheet in the browser (status, current task, last updated, and the app or tool in `using`), polls every 3 minutes, and never writes to the sheet. Columns are matched by header name.

Open the file directly. A `file://` page cannot fetch the CSV, so the page loads the Village tab through the sheet's JSONP endpoint, and the Events tab the same way. The first Village load failure says "couldn't load the village sheet". A later failure keeps the last grid and says "couldn't refresh".

The Founder is presence only: the office portrait and name, with no status badge and no detail panel. Every other tile is a button. Click it, or press Enter or Space, to open the lower third. Escape or the close button dismisses it. Sheet status is working, idle, blocked, or sleeping. A missing row, a blank, or any other value shows UNKNOWN. Sleeping uses the idle grey with a moon and the word SLEEPING. The active speaker is the working agent with the most recent `last_updated`. If nobody working has a time, nobody is marked.

The lower third shows the role when the agent has one (Projects Manager, Coding Lead, Design Lead, or Testing Lead), the current task, what they are using, the last update in America/Toronto (labelled ET), and what they are blocked on. View task opens Notion in a new tab. The other panel buttons and the call toolbar are visible and not wired up yet.

The activity line is the last four rows of the Events sheet, newest first, clocked in Eastern Time.

Avatars are SVG files in [avatars/](avatars/). Bot tiles have no plate behind the picture. Dot is `avatars/dot.svg`.

To preview sample data, serve this folder:

```bash
python3 -m http.server
```

Then visit `call.html?csv=test/village-sample.csv`. That also uses [test/events-sample.csv](test/events-sample.csv) for the activity line. Override the activity file on its own with `?events=`. The SAMPLE DATA tag appears only when `?csv=` is set.

On the sample file, Projects Manager, Grok, and Inky are working, Ahab and Muse are idle, Moss is blocked on the feed contract, and Dot's status is blank so the tile reads UNKNOWN. Grok's `last_updated` is the newest among the working agents, so Grok is the active speaker.
