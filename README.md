# HORUS – Abu Ghuoson Port Operations

This package contains the current HORUS V2.2 front-end as a GitHub Pages-ready static site.

## Publish on GitHub Pages

1. Create a new GitHub repository (for example `horus-port-operations`).
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site and open the URL it provides.

## Important current limitations

- This is the current V2.2 browser-based app. It stores changes in the browser's `localStorage` on that device/browser.
- It does **not** yet provide cross-device cloud synchronization, Supabase write synchronization, user login, manager/employee roles, or database-enforced read-only employee access.
- The Supabase connection check in Settings is read-only and only tests whether `horus_vessels` can be read. It is not a sync feature.
- Supabase URL and key fields are intentionally blank in this package. Do not put a Supabase `secret` or `service_role` key in browser code. Use only a publishable/anon key in client code, with proper RLS policies.
- Before importing any real operational data into a database, export a backup from the app and verify the backup file.

## Use locally

Open `index.html` in a modern browser such as Microsoft Edge. Use **Settings → Export backup** regularly. Browser storage is local to the current browser profile and device.
