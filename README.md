# Still — iPhone productivity PWA

A free, static, installable web app. It has no application server, user accounts, analytics, or paid services. Habits, check-ins, tasks, Canvas settings, and cached calendar/assignment data are stored in the current browser's local storage.

## Deploy free with GitHub Pages

1. Create a free GitHub account (if needed) and a new **public** repository, e.g. `still-iphone-app`.
2. Upload the *contents* of this folder to the repository root (`index.html`, `app.js`, `styles.css`, `sw.js`, manifest, icons).
3. In the repository, open **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site. Its URL will look like `https://YOUR-USERNAME.github.io/still-iphone-app/`.
5. On your iPhone, open that URL in **Safari**, tap Share, then **Add to Home Screen**.

A public GitHub Pages repository means the app's source code is public. It does **not** publish data saved in your iPhone's browser. Never put personal API tokens in the source files.

## Canvas setup

1. In Canvas, open **Account → Settings → Approved Integrations / New Access Token** (labels can vary by institution) and create a personal access token.
2. Copy your Canvas base URL, e.g. `https://your-school.instructure.com`.
3. Open Still → Settings → Canvas LMS. Enter the URL and token, then choose **Save & sync assignments**.
4. The app reads active courses and assignments with due dates. The token is saved in this browser's local storage. Treat it like a password. Revoke it in Canvas if you lose your phone or no longer want the connection.

Some institutions restrict API access or third-party integrations. If the sync is blocked, ask your Canvas administrator whether personal access tokens and API access are enabled.

## Google Calendar setup (read-only)

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and create/select a project.
2. Enable **Google Calendar API** for the project.
3. Configure the OAuth consent screen. Add your Google account as a test user if the app remains in Testing.
4. Create an OAuth client ID of type **Web application**.
5. Add the exact GitHub Pages origin as an **Authorized JavaScript origin**, e.g. `https://YOUR-USERNAME.github.io` (no path).
6. Copy the client ID into Still → Settings → Google Calendar and choose **Save & connect Google Calendar**.
7. Approve the read-only Calendar events permission. Use **Refresh calendar events** to update the next 90 days.

Only `calendar.events.readonly` is requested. No event creation, editing, or deletion is implemented. Google may show an unverified-app warning during personal testing; only proceed if the OAuth project and client ID are yours and the requested scope is the read-only one described above.

## Important privacy and device notes

- The app is designed for one person on one iPhone. It does not synchronize local data between devices.
- Browser storage is not encrypted by this app. Use a device passcode and do not share the Canvas token.
- Safari website-data cleanup, private browsing sessions, or removing browser data can erase local habits and tasks. Use **Settings → Export my data** for a JSON backup.
- Google sign-in is performed by Google's identity service. The short-lived access token stays in page memory; fetched events are cached locally.
- Canvas and Google sync require an internet connection. The app shell and local habit/task features can work offline after the first visit and service-worker installation.
- The app is free; GitHub Pages offers free static hosting for public repositories. Hosting terms and quotas are controlled by GitHub.

## Files

- `index.html` — app shell
- `styles.css` — dark minimalist interface
- `app.js` — habits, tasks, calendar, Canvas and Google integrations
- `manifest.webmanifest`, `sw.js`, `icon-*.png` — installability and offline shell
