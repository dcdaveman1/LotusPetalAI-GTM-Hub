# LotusPetal AI · GTM Hub

The sales team's web tools, as static pages served by GitHub Pages. No page holds data or secrets; each one signs
the user in with a Supabase login and asks a Supabase function or Storage for everything it shows.

| Page | Address | Who gets in |
|---|---|---|
| Home (`index.html`) | https://dcdaveman1.github.io/LotusPetalAI-GTM-Hub/ | anyone (it's only links) |
| Dashboards (`dashboards/`) | https://dcdaveman1.github.io/LotusPetalAI-GTM-Hub/dashboards/ | anyone with the link (no login) while the `dashboards_public` switch is on; else `core.dashboard_viewers` + admins |
| Lead list drop (`list-drop/`) | https://dcdaveman1.github.io/LotusPetalAI-GTM-Hub/list-drop/ | `core.list_uploaders` |
| Control panel (`control-panel/`) | https://dcdaveman1.github.io/LotusPetalAI-GTM-Hub/control-panel/ | `core.config_admins` |

- **Dashboards** replace the Metabase dashboard: SDRs (any date range: presets or a calendar), Lists, and Pipeline
  with stage-to-stage conversion. Read-only, through the `dashboard-api` function.
- **Lead list drop**: the lead-list team uploads CSVs into the `inbox/` folder of the private `lead-lists` bucket.
- **Control panel**: settings, pipeline rules, Teams posts, health, metrics, and who has access (admins and dashboard
  viewers). Every change goes through the `config-api` function, which checks each value and logs who changed what.
- The key in the pages is Supabase's public (publishable) key. It's meant to be in a browser: Storage rules and the
  functions, not the key, decide what anyone can do.
- Giving someone access: add their email on the control panel (Access tab), then create their Supabase login
  (Supabase → Authentication → Add user, with Auto Confirm).

## Changing a page

The source of truth is the private `lotuspetal-gtm-data` repo: `hub-home/`, `dashboards/`, `upload-page/` (this
repo's `list-drop/`) and `config-dashboard/` (this repo's `control-panel/`). Change it there, then copy the file
here to publish. GitHub Pages updates a minute or so after a merge to `main`.
