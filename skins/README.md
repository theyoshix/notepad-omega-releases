# Notepad Omega community skins

Skins listed in `index.json` show up in **Settings → Theme → Community** inside Notepad Omega.

A skin is a single `.omegaskin` file: plain JSON (animated background family + parameters, colors,
optional layout, editor palette; images embedded as data URIs). It is data only — never code — and
the app sanitizes every value when it loads it.

## Adding a skin

1. Make it in Notepad Omega (Skin Studio, or start from any skin), then hover it in
   Settings → Theme and click **Export** to get `your-skin.omegaskin`.
2. Open a pull request here adding:
   - `skins/your-skin.omegaskin`
   - an entry in `skins/index.json`:
     `{ "file": "your-skin.omegaskin", "id": "your-skin", "name": "Your Skin", "author": "you", "description": "one line", "accent": "#rrggbb", "accent2": "#rrggbb" }`
3. Keep files under 6 MB (big background images make everyone wait).

Curation is just review of the pull request — there is no marketplace.
