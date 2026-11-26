# Bycatch-sensitive sites in Scotland's inshore MPA consultation

**[Open the interactive map →](https://ajc27.github.io/ScotGov-Fisheries-MPA-map/)**

An interactive map of the 66 inshore Marine Protected Areas in the Scottish Government's 2026 consultation on fisheries management measures whose protected features include species at risk of fishing bycatch. For each site it shows the proposed bycatch-relevant measures, NatureScot's advice and the evidence behind it, with links to the source documents.

Responses to the consultation are due by **18 January 2027** ([how to respond](https://www.gov.scot/publications/proposed-fisheries-management-measures-inshore-marine-protected-areas-mpas-proposed-priority-marine-feature-pmf-management-areas-consultation-paper/pages/respond/)).

## What's on the map

| Group | Sites | Example protected features |
| --- | --- | --- |
| Cetaceans and basking shark | 5 | Harbour porpoise, bottlenose dolphin, Risso's dolphin, minke whale, basking shark |
| Seals | 13 | Harbour seal, grey seal |
| Seabirds | 48 | Guillemot, shag, eider, divers, black guillemot and other diving seabirds |

## How to use it

- **Hover** over the map to see the names of the sites at that point. Many sites overlap, so every site under the pointer is listed.
- **Click or tap** a site for its protected features, the Option 1 and Option 2 measures, NatureScot's advice and evidence (cetacean sites), and links to:
  - its section of the consultation's Site and Area Proposal Document,
  - NatureScot's Conservation and Management Advice and, for SPAs, its fishing advice and evidence,
  - the site's draft Fisheries Assessment.
- **Filter** by group and **search** by name in the side panel. The **Points to raise** tab lists where the proposals depart from NatureScot's advice or where the evidence is thin; **Sources** lists the key documents.
- **Link to one site** by adding its NatureScot site code to the address, e.g. [`#site-10508`](https://ajc27.github.io/ScotGov-Fisheries-MPA-map/#site-10508) for the Inner Hebrides and the Minches SAC.
- **On a phone**, use *Add to Home Screen* (iPhone) or *Install app* (Android Chrome) to open it full-screen like an app.

## Scope and caveats

- PMF management areas are not included: they only restrict bottom-contacting mobile gear to protect seabed habitats.
- Measures are summarised from the consultation documents. Check the original documents before quoting them.
- Boundaries are simplified for display, so edges are approximate when zoomed in. Seabird colony SPAs include their land areas, and the Berwickshire and North Northumberland Coast SAC is drawn in full although only its Scottish part is covered by the consultation.

## Sources and licences

- **Consultation:** [Proposed Fisheries Management Measures for Inshore MPAs and Proposed PMF Management Areas – Consultation Paper](https://www.gov.scot/publications/proposed-fisheries-management-measures-inshore-marine-protected-areas-mpas-proposed-priority-marine-feature-pmf-management-areas-consultation-paper/), with its High-level Site Summary, Site and Area Proposal Document and draft Fisheries Assessments.
- **Advice and evidence:** NatureScot's site Conservation and Management Advice and its 2024 advice papers on marine mammals, cetacean and basking shark distribution, and fishing in SPAs (linked in the map).
- **Site boundaries:** [NatureScot open data](https://opendata.nature.scot/). Contains NatureScot information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- **Coastline:** ONS boundaries via [martinjc/UK-GeoJSON](https://github.com/martinjc/UK-GeoJSON) (contains OS data © Crown copyright and database right) and [Natural Earth](https://www.naturalearthdata.com/) (public domain).
- **Map library:** [Leaflet](https://leafletjs.com/) 1.9.4, BSD 2-Clause licence.

## Running it yourself

It's a static site (`index.html` plus the `data/`, `vendor/` and `icons/` folders) and must be served from a web host; opening `index.html` directly from disk won't load the data. It is published here with GitHub Pages from the `main` branch root.
