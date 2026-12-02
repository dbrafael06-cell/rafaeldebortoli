# Rafael De Bortoli — Artist Website

A responsive, static artist website inspired by the structure of modern DJ/producer websites: upcoming dates with ticket links, DJ sets, artist bio, booking contact and social links. It uses no paid CMS, database, API or build step.

## Preview locally

Because the page fetches `events.json` and `sets.json`, open it through a local web server rather than double-clicking `index.html`:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish for free

1. Create a GitHub repository and upload all files in this folder to its root.
2. Import the repository into Vercel (or use another static host such as Netlify).
3. Keep the framework preset as **Other** / static site; no build command is needed. The output/root directory is the repository root.
4. After deployment, the site is live. Connect a custom domain whenever you have one.

## Add show dates and DJ sets

1. Open `/admin.html` on the deployed website or locally through the server.
2. Fill in an event or mix and click **Add**.
3. Download the updated `events.json` or `sets.json` file.
4. Replace the matching file in your GitHub repository and commit the change. Hosting will redeploy automatically.

This simple workflow avoids paid CMS credits and does not expose a public write endpoint. The manager generates files; it does not directly write to the deployed site. Use real ticket links and real set links only.

## Personalize before publishing

- Replace `booking@rafaeldebortoli.com` with the email you want to use for bookings.
- Confirm social links and add your official SoundCloud/YouTube/Mixcloud profile links in `index.html`.
- Add only confirmed dates in `events.json`. It is intentionally empty instead of displaying invented events.
- Add real DJ sets in `sets.json`. It is intentionally empty instead of showing fake recordings.
- Add your own approved press photos if desired; the current visual identity is typography-led and does not rely on stock photos.

## JSON examples

`events.json`:

```json
[
  {
    "date": "2027-02-14",
    "displayDate": "SAT 14 FEB",
    "event": "Event name",
    "venue": "Venue name",
    "city": "Milan",
    "country": "Italy",
    "ticketUrl": "https://official-ticket-link.example",
    "status": "COMING SOON"
  }
]
```

`sets.json`:

```json
[
  {
    "title": "Rafael De Bortoli — Club Set",
    "platform": "SoundCloud",
    "year": "2026",
    "type": "DJ SET",
    "url": "https://soundcloud.com/your-profile/your-set",
    "description": "Recorded live."
  }
]
```

The sample values above are examples only; do not publish them as real dates or sets.
