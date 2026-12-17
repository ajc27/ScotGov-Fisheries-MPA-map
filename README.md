# Scotland's inshore MPA and PMF fisheries consultation: site map

<a href="https://www.smru.st-andrews.ac.uk/"><img src="icons/smru-logo.png" alt="Sea Mammal Research Unit" height="60"></a>

**[Open the interactive map →](https://ajc27.github.io/ScotGov-Fisheries-MPA-map/)**

An interactive map of every site in the Scottish Government's 2026 consultation on fisheries management measures for inshore Marine Protected Areas (MPAs) and proposed Priority Marine Feature (PMF) management areas. For each site it shows the protected features, the proposed measures, NatureScot's advice and links to the source documents. You can filter the map by species or habitat.

Responses to the consultation are due by **18 January 2027** ([how to respond](https://www.gov.scot/publications/proposed-fisheries-management-measures-inshore-marine-protected-areas-mpas-proposed-priority-marine-feature-pmf-management-areas-consultation-paper/pages/respond/)).

## What's on the map

| Site type | On the map | Colour |
| --- | --- | --- |
| Nature Conservation MPAs (NCMPA) | 11 | Magenta |
| Special Areas of Conservation (SAC) | 19 | Brown |
| Special Protection Areas (SPA) | 44 | Blue, dashed |
| Proposed PMF management areas | 90 | Green |

The 71 MPA proposals are shown as the consultation groups them, so a few records combine two designations (for example, Monach Isles NCMPA and Monach Islands SAC). These count once for each designation in the table above.

## How to use it

- **Hover** over the map to see the names of the sites at that point. Many sites overlap, so every site under the pointer is listed.
- **Click or tap** a site for its details:
  - its protected features, with their condition and conservation objective,
  - the proposed measures, including both options where two are proposed,
  - NatureScot's advice summary and a site description,
  - links to the site's sections of the High-level Site Summary and Site and Area Proposal Document, NatureScot's Conservation and Management Advice, the draft Fisheries Assessment and SiteLink.
- **Filter by species or habitat** to show only sites that protect it, for example harbour porpoise, all seabirds or maerl beds. The feature buttons in a site's details do the same.
- **Turn site types on or off** with the coloured buttons, and **search** by name.
- **Resize the panel and map** by dragging the bar between them (on a phone, the bar under the map), or select it and use the arrow keys. Double-click it to reset. Your size is remembered on that device.
- **PMF management areas** would prohibit all demersal mobile fishing gear inside the boundary. Where two boundary options are proposed, Option 1 is shaded and Option 2 is a dashed outline.
- **Share a link** to a site or a filter. Every view has its own address, for example:
  - [`#site-10508`](https://ajc27.github.io/ScotGov-Fisheries-MPA-map/#site-10508) for the Inner Hebrides and the Minches SAC;
  - [`#f-g-seabird`](https://ajc27.github.io/ScotGov-Fisheries-MPA-map/#f-g-seabird) for all sites with seabird features;
  - [`#f-maerl-beds`](https://ajc27.github.io/ScotGov-Fisheries-MPA-map/#f-maerl-beds) for sites with maerl beds.
- **On a phone**, use *Add to Home Screen* (iPhone) or *Install app* (Android Chrome) to open it full-screen like an app.

## Caveats

- Produced by the Sea Mammal Research Unit (SMRU), University of St Andrews. This is not an official Scottish Government product. Text is taken from the consultation documents, but check the originals before quoting them.
- Boundaries are simplified for display, so edges are approximate when zoomed in.
- Seabird colony SPAs include their land areas. The Berwickshire and North Northumberland Coast SAC is drawn in full, although only its Scottish part is in the consultation. Only the marine part of Loch Moidart and Loch Shiel Woods SAC is drawn.
- The Option 2 boundary for the Little Minch PMF area is not published on NMPi, so only its Option 1 boundary is drawn.

## Visitor counts

Visits are counted anonymously with [GoatCounter](https://www.goatcounter.com/), which uses no cookies and doesn't track individual visitors. It also counts which sites and filters are opened.

## Sources and licences

- **Consultation:** [Proposed Fisheries Management Measures for Inshore MPAs and Proposed PMF Management Areas – Consultation Paper](https://www.gov.scot/publications/proposed-fisheries-management-measures-inshore-marine-protected-areas-mpas-proposed-priority-marine-feature-pmf-management-areas-consultation-paper/), with its High-level Site Summary, Site and Area Proposal Document and draft Fisheries Assessments.
- **Advice:** NatureScot's Conservation and Management Advice for each site, and its [advice on PMF management areas](https://www.nature.scot/doc/summary-naturescots-advice-pmf-management-areas-2018).
- **MPA boundaries:** [NatureScot open data](https://opendata.nature.scot/). Contains NatureScot information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- **PMF management area boundaries:** the proposed PMF management area layers on the Scottish Government's [National Marine Plan interactive (NMPi)](https://marinescotland.atkinsgeospatial.com/nmpi/).
- **Coastline:** ONS boundaries via [martinjc/UK-GeoJSON](https://github.com/martinjc/UK-GeoJSON) (contains OS data © Crown copyright and database right) and [Natural Earth](https://www.naturalearthdata.com/) (public domain).
- **Map library:** [Leaflet](https://leafletjs.com/) 1.9.4, BSD 2-Clause licence.

## Running it yourself

It's a static site (`index.html` plus the `data/`, `vendor/` and `icons/` folders) and must be served from a web host; opening `index.html` directly from disk won't load the data. It is published here with GitHub Pages from the `main` branch root.
