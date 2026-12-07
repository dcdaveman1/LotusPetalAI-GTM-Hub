# LotusPetal AI · Lead list drop

The upload page the lead-list team uses to deliver CSVs. It's one static file (`index.html`), served by
GitHub Pages.

- Signing in uses Supabase Auth accounts; only emails on the uploader allowlist (`core.list_uploaders`)
  can upload, and only into the `inbox/` folder of the private `lead-lists` bucket.
- The key in `index.html` is Supabase's public (publishable) key. It's meant to be in a browser: Storage
  rules, not the key, decide what anyone can do.
- The source of truth is `upload-page/index.html` in `lotuspetal-gtm-data`; copy changes here to publish.


https://dcdaveman1.github.io/LotusPetalAI-Lead-List-Ingest/
