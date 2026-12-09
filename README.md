# LotusPetal AI · Lead list drop and GTM control panel

Two static pages served by GitHub Pages. Neither holds data or secrets.

- **Lead list drop** (`index.html`, https://dcdaveman1.github.io/LotusPetalAI-Lead-List-Ingest/): the upload page
  the lead-list team uses to deliver CSVs. Signing in uses Supabase Auth accounts; only emails on the uploader
  allowlist (`core.list_uploaders`) can upload, and only into the `inbox/` folder of the private `lead-lists` bucket.
- **GTM control panel** (`control-panel/index.html`,
  https://dcdaveman1.github.io/LotusPetalAI-Lead-List-Ingest/control-panel/): settings, pipeline rules, Teams posts,
  health and metrics. Only Supabase logins in `core.config_admins` get in, and every read and change goes through
  the `config-api` function, which checks each value and logs who changed what.
- The key in both pages is Supabase's public (publishable) key. It's meant to be in a browser: Storage rules and
  the functions, not the key, decide what anyone can do.
- The source of truth is the private `lotuspetal-gtm-data` repo (`upload-page/index.html`,
  `config-dashboard/index.html`); copy changes here to publish.
