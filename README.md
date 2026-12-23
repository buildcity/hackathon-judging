# Build City — Judge & Mentor Interest Form

Single-page application form for judging and mentoring at Build City hackathons (one-day/night, NYC).
Live at: **https://buildcity.github.io/hackathon-judging**

## Where submissions go

Form POSTs to a Google Apps Script Web App, which appends a row to the
**BuildCity- Judging Application** Google Sheet → **Responses** tab (newest at the bottom,
16 columns). The endpoint is set once in `index.html`:

```js
const SUBMIT_ENDPOINT = "https://script.google.com/macros/s/<DEPLOYMENT-ID>/exec";
```

The Apps Script also lives in that sheet (**Extensions → Apps script**) and pins the target
file by ID via `SpreadsheetApp.openById(...)`. If you edit the script: Deploy → Manage
deployments → pencil → **New version** → Deploy (URL stays the same).

## Editing the site

Everything is one file, `index.html` — no build step. Common tweaks:

- **Next event** — search `data-until`: the line in the hero and the date option in the form. Change the date, text and link for each new event; both hide themselves once that date passes
- **Video** — `video/hackathon-recap.mp4`, with its still image in `img/hackathon-recap-poster.jpg`
- **Expertise options** — the `<select>` and chip labels in the form
- **Theme** — CSS variables at the top (`--paper`, `--blue`, `--ink`, …)

## Deploy

Push to `main` → GitHub Pages (Settings → Pages → main / root) redeploys automatically in ~1 minute.

## Maintenance notes

- Spam: honeypot field (`_honey`) + server-side length caps; rotate the deployment if ever needed
- Privacy: applicant data stays in the sheet — share only by email, delete rows after each panel is chosen
