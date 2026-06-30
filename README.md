# Lighting the Way Together — event calendar QR page

A tiny static website for **Sarcoma Awareness Month – Lighting the Way Together**.
A QR code shown on screens at the event takes people to a page where they tap one
button to add the event to **Outlook**, **Google Calendar**, or any calendar app
(via a downloadable `.ics` file). No backend, no accounts — perfect for GitHub Pages.

## Event details (the source of truth)

- **Wednesday 15 July 2026**
- **14:00–15:00 CEST** (Paris time) = 13:00–14:00 UK = 12:00–13:00 UTC
- **F131 Lobby**

> These match the official Merck Outlook invite. (An earlier draft said 13:00–14:00 /
> "Foyer" — that was one hour early and the wrong room. If the official invite ever
> changes, update the times/location in `index.html`, `screen.html` and `event.ics`.)

## What's in here

| File | Purpose |
|---|---|
| `index.html` | The page the QR code points to. Three "add to calendar" buttons. |
| `event.ics`  | The calendar file used by the "Add via calendar file" button (works on iPhone, Android, desktop). |
| `screen.html`| Full-screen QR code to display on event screens / project on a wall. |
| `qrcode.js`  | Offline QR generator (MIT, Kazuhiko Arase) — no internet needed at the venue. |

---

## How to publish on GitHub Pages (≈5 minutes)

1. Go to <https://github.com/new> and create a **new repository**.
   - Name it e.g. `lighting-the-way-event`
   - Set it to **Public** (Pages is free for public repos)
   - Do **not** add a README/licence (this folder already has files)
   - Click **Create repository**.

2. On the next page, click **"uploading an existing file"**, then drag in **all**
   the files from this folder (`index.html`, `screen.html`, `event.ics`, `qrcode.js`).
   Click **Commit changes**.

3. In the repo, go to **Settings → Pages** (left sidebar).
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)**. Click **Save**.

4. Wait ~1 minute, then refresh. GitHub shows your live URL, e.g.:
   `https://YOURNAME.github.io/lighting-the-way-event/`
   That URL is the **landing page** people should reach.

5. **Point the QR at it.** Open `screen.html` and paste your live URL into the
   `EVENT_PAGE_URL` line near the bottom:

   ```js
   var EVENT_PAGE_URL = "https://YOURNAME.github.io/lighting-the-way-event/";
   ```

   Re-upload `screen.html`. (If you skip this, the QR still auto-detects the
   address as long as you open `screen.html` from the live `github.io` URL — but
   setting it explicitly is the safe, foolproof option.)

6. **Show the QR at the event.** On the screen's computer, open:
   `https://YOURNAME.github.io/lighting-the-way-event/screen.html`
   and press **F11** for full screen. Done.

---

## Testing it yourself before the event

- Open the live landing-page URL on your **own phone**.
- Tap **Add to Outlook Calendar** → it should open Outlook with the event
  pre-filled for **14:00–15:00, 15 July 2026, F131 Lobby**.
- Tap **Add via calendar file** on an iPhone → Apple Calendar should offer to add it.
- Scan the QR on `screen.html` with your phone camera → it should open the landing page.

## Want a printed QR poster too?

Open `screen.html` on the live site and use your browser's **Print → Save as PDF**,
or screenshot the QR. The QR is a crisp vector (SVG), so it prints sharp at any size.
