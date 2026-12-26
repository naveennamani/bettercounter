# BetterCounter Web

[**Open BetterCounter**](https://bettercounter-ecru.vercel.app/) · [Android backup](https://github.com/naveennamani/bettercounter/tree/android-backup)

A single-page counter app for Google and email/password accounts, backed by Supabase. All UI and counter logic run in the browser. There is no application server or framework to maintain.

## Change and deploy

Edit the files under **public/**. Push to **main** to build and publish production through the linked Vercel project. Vercel runs `node scripts/build.mjs` using `vercel.json`. The script checks JavaScript syntax, UI bindings, the public configuration and the SDK integrity declaration, then copies only four static assets to `dist/`. It never deploys the SQL or README. No npm install is needed.

For local development serve `public/` with any static HTTP server, for example `python -m http.server 8000 --directory public`. Add `http://localhost:8000/` as an additional Supabase redirect URL if you test login links locally. Any other static host can publish the contents of `public/` unchanged. Set the final location in Supabase when switching domains.

The Android project's last version is preserved on the `android-backup` branch. That branch is not production. This web implementation is based on the core experience of [the original BetterCounter for Android](https://github.com/albertvaka/bettercounter); it does not read Android local storage.

## Supabase setup

The project URL and browser publishable key in `public/config.js` are intentionally public. Never commit a service-role key, database password, Google secret or SMTP credential. A new installation requires a dedicated Supabase project: run `supabase/schema.sql` in its SQL editor, then change the two public settings in config.js. Do not apply the file to an unrelated database. Deploying the static site does not change the database. The authenticated role has row-level access only to a user's own counters and entries; anonymous clients cannot read them.

### Production URLs

| Setting | Value |
|---|---|
| [Supabase Site URL and redirect allow-list](https://supabase.com/dashboard/project/kwfqxhbwpvbwuggaxdks/auth/url-configuration) | `https://bettercounter-ecru.vercel.app/` |
| Google authorized JavaScript origin | `https://bettercounter-ecru.vercel.app` |
| Google authorized redirect URI | `https://kwfqxhbwpvbwuggaxdks.supabase.co/auth/v1/callback` |

### Once per production domain

1. In Supabase **Authentication → URL Configuration**, set the Site URL and add an allowed redirect matching the stable production URL, including the final slash. Do not use a deployment-specific preview URL or a wildcard covering unrelated sites.
2. Under **Authentication → Providers** enable Email and allow new users. Keep email confirmation enabled. Use the standard confirmation and recovery templates. The confirmation and password reset links return to the root of this single-page app. When testing with accounts outside the project team, set up [custom SMTP](https://supabase.com/docs/guides/auth/auth-smtp). The default sender is for development.
3. For Google, create a Web application OAuth client in [Google Cloud](https://console.cloud.google.com/auth/clients). Use the production origin (without path) for authorized JavaScript origins. For the authorized redirect URI use the exact callback shown by Supabase's Google provider, not the Vercel URL. Save the client ID and secret **only** in Supabase's provider settings and enable Google. See [Supabase's Google guide](https://supabase.com/docs/guides/auth/social-sign-in/auth-google).
4. Confirm an email registration, sign out, sign in, add a counter, increase it, and reload. Test Forgot password, saving a new password and signing back in. Try Google with a different email to verify data separation between accounts.

## Usage

The plus/minus buttons record dated entries. Choose an hourly, daily, weekly, monthly, yearly or lifetime interval and an optional goal. Select a counter to view charts and statistics, edit it, reset it or delete it. Drag to reorder, filter by name or import/export CSV using the menu. Password changes and sign-out are also in the menu.

The Supabase JS client is version-pinned on jsDelivr with a SHA-384 integrity check in `index.html`. When upgrading, update both the URL and the verified integrity hash. Authentication and synchronization require internet access.
