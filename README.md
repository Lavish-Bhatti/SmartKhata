# SmartKhata

A local-first business finance manager built with HTML, CSS, vanilla JavaScript and IndexedDB. Designed for static hosting on GitHub Pages; there is no backend or cloud database.

## Run locally

Because the app registers a service worker, run it from a local static server rather than opening `index.html` as a `file://` URL. For example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a GitHub repository (for example `smartkhata`).
2. Upload all files in this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the published HTTPS URL. IndexedDB and browser notifications work on localhost and secure HTTPS origins.

## Data and privacy

- Records are stored in IndexedDB in the current browser profile on the current device.
- The app keeps up to five automatic local snapshots inside the same IndexedDB database, plus a manual JSON export/import option. These snapshots do not protect against clearing all site data or device loss.
- Transactions and salary payments include a user-entered conversion rate to the business base currency; use `1` when the transaction currency matches the base currency.
- GitHub Pages only serves the static app files; it does not receive your business records.
- Clearing site data, using private browsing, browser profile reset, or device failure can remove local records. Export JSON backups regularly and keep a copy somewhere safe.
- Multiple businesses are separated inside the same browser database.
- Currency amounts are stored with their original currency. For accurate base-currency totals, enter the conversion rate to the business base currency for each transaction and salary payment; use `1` when both currencies match.

## Reminder limitations

The daily reminder checks while the app is open. Browser notification permission is requested only after the user saves an enabled reminder. If the browser or device is fully closed, a static website cannot guarantee a scheduled notification without a server-based push service or an installed native app. When the app is reopened, the user can see the reminder and mark the day's entry complete.
