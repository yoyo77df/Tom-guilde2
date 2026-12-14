# GMC GLORY

## Run
Install dependencies from `requirements.txt`, then start the application with:

```bash
python app.py
```

## Accounts
- User portal: `/` — create an individual account with **Create Account**, then sign in.
- Admin panel: `/admin-panel` — default admin password: `gmc`.
- Change the admin password in production by setting the `ADMIN_PASSWORD` environment variable before starting the server.

## Updates
The admin panel includes a site-wide announcement composer. An optional `http://` or `https://` URL is displayed to users as a separate link button. The user dashboard also links to the official Telegram channel: https://t.me/gmcglorybdofficial.

Bot squad records created by registered users are tagged with their owner username; the user dashboard API filters squad and activity data by that owner. Admin accounts can view all squads.

## Deployment security
Use HTTPS behind a trusted reverse proxy, set a strong `ADMIN_PASSWORD`, restrict access to the admin route, and keep the server and dependencies updated. Session state is in-memory and will be cleared on process restart.

## Ad placement (added)
- Ad banner 320x50 (key c26e45f5a396e175e6ee524a7245af00) and the social bar script are added to the player-facing pages (`login.html`, `index.html`, `dashboard.html`) in both `templates/` and `assets/`. The banner sits at the bottom of each page (`id="ad-banner-slot"`).
- `admin.html` is intentionally left without ads.
