# Build City — Judge & Mentor Interest Form

Single-page application form for judging and mentoring at Build City hackathons (one-day/night, NYC).
Live at: **https://buildcity.github.io/hackathon-judging**

## Where submissions go

Form POSTs to a Google Apps Script Web App, which appends a row to the
**BuildCity- Judging Application** Google Sheet → **Responses** tab (newest at the bottom,
16 columns). The endpoint is set once in `index.html`:

```js
const SUBMIT_ENDPOINT = "https://script.google.com/macros/s/<DEPLOYMENT-ID>/exec"; // line ~736
```

The Apps Script also lives in that sheet (**Extensions → Apps script**) and pins the target
file by ID via `SpreadsheetApp.openById(...)`. If you edit the script: Deploy → Manage
deployments → pencil → **New version** → Deploy (URL stays the same).

## Editing the site

Everything is one file, `index.html` — no build step. Common tweaks:

- **Event copy** — hero schedule panel and availability notes
- **Expertise options** — the `<select>` and chip labels in section 02
- **Theme** — CSS variables at the top (`--paper`, `--blue`, `--ink`, …)

## Deploy

Push to `main` → GitHub Pages (Settings → Pages → main / root) redeploys automatically in ~1 minute.

## Maintenance notes

- Spam: honeypot field (`_honey`) + server-side length caps; rotate the deployment if ever needed
- Privacy: applicant data stays in the sheet — share only by email, delete rows after each panel is chosen
