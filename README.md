ADMIN PANEL PASSWORD: gmc

Users can create individual accounts from the Sign In / Sign Up page. Each new bot group is tagged with its owner username, and member dashboard APIs only return that owner's groups and activity. Set ADMIN_PASSWORD in the hosting environment to override the default admin password.

## Ad placement (added)
- Ad banner 320x50 (key c26e45f5a396e175e6ee524a7245af00) and the social bar script are added to the player-facing pages (`login.html`, `index.html`, `dashboard.html`) in both `templates/` and `assets/`. The banner sits at the bottom of each page (`id="ad-banner-slot"`).
- `admin.html` is intentionally left without ads.
