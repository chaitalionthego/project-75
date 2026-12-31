PROJECT 75 — iPhone Home Screen App

This is an installable Progressive Web App (PWA). Workout checks, run logs and recovery logs are stored in localStorage on the device/browser. No account or server-side database is used.

INSTALLATION:
1. Upload the contents of this folder (not the enclosing folder) to a static HTTPS host such as GitHub Pages or Netlify.
2. Open the resulting HTTPS URL in Safari on your iPhone.
3. Tap Share -> Add to Home Screen -> Add.
4. Launch from the new PROJECT 75 icon.

IMPORTANT:
- Local logs are tied to Safari website storage on this device. Clearing website data, changing browsers, or some private-browsing modes may erase them.
- Use Progress -> Export my data to download a JSON backup periodically.
- For offline use, open the hosted app once while online so the service worker can cache the app.
- The race date and training schedule are prefilled for 17 January 2027. Confirm the event date before relying on the countdown.
