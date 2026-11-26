# Bycatch-sensitive sites in the inshore MPA consultation

Interactive map of the inshore MPAs in the Scottish Government's 2026 consultation on fisheries management measures whose protected features include species at risk of fishing bycatch (cetaceans and basking shark, seals, seabirds). Hover to see site names; click or tap for the proposed measures, NatureScot advice and links to source documents.

## Publish on GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `bycatch-mpa-map`).
2. Upload everything in this folder to the root of the repository (Add file > Upload files, drag in the contents, Commit). Keep the folder structure (`data/`, `vendor/`, `icons/`).
3. In the repository, go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and Save.
4. After a minute or two the map is live at `https://<your-username>.github.io/bycatch-mpa-map/`.

On a phone, open that address and use "Add to Home Screen" (iOS Share menu, or Android Chrome menu > Install app) to get it as an app icon.

Link straight to a site with `#site-<code>`, e.g. `.../#site-10508` for the Inner Hebrides and the Minches SAC.

## Notes

- The page must be served from a web host. Opening `index.html` directly from disk won't load the data files.
- Leaflet 1.9.4 loads from cdnjs and the Overpass font from Google Fonts, so viewers need an internet connection.

## Data and licences

- Site boundaries: NatureScot open data (SAC, SPA and Nature Conservation MPA layers), simplified for display. Contains NatureScot information licensed under the Open Government Licence v3.0.
- Coastline: ONS boundaries via martinjc/UK-GeoJSON (contains OS data © Crown copyright and database right) and Natural Earth (public domain).
- Measures, advice and evidence: the consultation's High-level Site Summary and Site and Area Proposal Document, and NatureScot's advice papers, as linked in the map.
- Leaflet © Vladimir Agafonkin and contributors, BSD 2-Clause licence.
