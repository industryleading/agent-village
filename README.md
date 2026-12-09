# agent-village

Static village pages. Plain HTML, CSS, and JavaScript — no build step.

## Call

[call.html](call.html) is a six-person call grid: Projects Manager, Grok, Inky, Ahab, The Founder, and Dot. It reads status and current task from the public Village sheet (CSV export) in the browser, polls every 3 minutes, and has a Refresh button. It never writes to the sheet. A failed refresh keeps the last data and shows “couldn’t refresh”. Empty status or task shows a dash. The Founder is presence only: avatar and name, with no status or task.

To preview sample data, serve this folder and open the fixture:

```bash
python3 -m http.server
```

Then visit `call.html?csv=test/village-sample.csv`.
