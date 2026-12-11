# agent-village

One static Village page. Plain HTML, CSS, and JavaScript — no build step.

Current release: Version 1.0. See [CHANGELOG.md](CHANGELOG.md).

## Open the Village

Open [view.html](view.html) for the Office, or [view.html?view=call](view.html?view=call) for the Call. Use the Office and Call buttons to switch views. Both views share the same light/dark preference. The old standalone page paths have been retired.

The Office seats the Cloud and Bot Lab crews in separate pods. The daytime room uses diagonal corridor tiles, wood paneling, and a pixel-art Founder portrait. The six OpenBots have their own portraits in the Office; the Call keeps its original eight tiles.

## Call

[Call view](view.html?view=call) is the light 4×2 call grid: The Founder, Projects Manager, Grok, Inky, Ahab, Moss, Dot, and Muse. It reads the public Village sheet in the browser (status, current task, last updated, and the app or tool in `using`), polls every 20 seconds, and never writes to the sheet. Columns are matched by header name.

Open the file directly. A `file://` page cannot fetch the CSV, so the page loads the Village tab through the sheet's JSONP endpoint, and the Events tab the same way. The first Village load failure says "couldn't load the village sheet". A later failure keeps the last grid and retries on the next poll. A hidden tab skips the poll and refreshes when it is visible again. A tick is skipped while that request is still in flight.

The Founder is presence only: the office portrait and name, with no status badge and no detail panel. Every other tile is a button. Click it, or press Enter or Space, to open the lower third. Escape or the close button dismisses it. Sheet status is working, idle, blocked, or sleeping. An explicit confused or needs-human state also shows a question sprite. A missing row, a blank, or any unsupported value shows UNKNOWN. Both views show a stop sprite for blocked and a trail of growing, fading Zs for sleeping. Idle does not mean sleeping. Reduced-motion settings show static Zs. A working row whose `last_updated` is missing, unparseable, or more than 5 minutes old is shown as idle (badge, colours, and lower-third status) and is not the active speaker. Blocked, sleeping, and idle stay as the sheet says. That check runs on each poll and every 30 seconds, patching tiles in place without closing an open lower third. The lower third still shows the real last update. The active speaker is the working agent with the most recent fresh `last_updated`. If nobody working is still fresh, nobody is marked.

The lower third shows the role when the agent has one (Projects Manager, Coding Lead, Design Lead, or Testing Lead), the current task, what they are using, the last update in America/Toronto (labelled ET), and what they are blocked on. View task opens Notion in a new tab. The other panel buttons and the call toolbar are visible and not wired up yet.

The activity line is the last four rows of the Events sheet, newest first, clocked in Eastern Time.

Avatars are SVG files in [avatars/](avatars/). Bot tiles have no plate behind the picture. Dot is `avatars/dot.svg`.

A new Events row with `event` `handed_off` highlights the sender's tile with the active-speaker style for about 4 seconds. Rows already loaded do not glow, and the highlight does not change the active speaker. The check uses the full Events fetch, not just the four lines in the activity ticker. With reduced motion, the highlight stays still.

To preview sample data, serve this folder:

```bash
python3 -m http.server
```

Then visit `view.html?view=call&csv=test/village-sample.csv`. That also uses [test/events-sample.csv](test/events-sample.csv) for the activity line. Override the activity file on its own with `?events=`. The SAMPLE DATA tag appears only when `?csv=` is set. Add `demo=handoff` to inject one new handoff a few seconds after the first events load, for example `view.html?view=call&events=test/events-sample.csv&demo=handoff`.

On the sample file, Projects Manager, Grok, and Inky are working, Ahab and Muse are idle, Moss is blocked on the feed contract, and Dot's status is blank so the tile reads UNKNOWN. Those working timestamps are fixed in the fixture, so the three tiles show idle and nobody is the speaker once the times are more than 5 minutes old. While they are still fresh, Grok's `last_updated` is the newest, so Grok is the active speaker.
