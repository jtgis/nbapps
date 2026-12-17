# nbapps

The landing page for nbapps.ca: one place that links to every free New Brunswick map app, with a short description and source link for each.

**Live:** [nbapps.ca](https://nbapps.ca) · **Source:** [github.com/jtgis/nbapps](https://github.com/jtgis/nbapps) · Part of [nbapps.ca](https://nbapps.ca)

> **Disclaimer:** These are unofficial community projects. For emergencies and official information, check [GNB Fire Watch](https://www.gnb.ca/en/topic/laws-safety/emergency-preparedness-alerts/fire-watch.html), [GeoNB River Watch](https://geonb.snb.ca/rwm/#en) and [gnb.ca](https://www.gnb.ca/).

---

## Features

- **One card per app**, with what it shows, a link to the live map and a link to its source.
- **The shared nbapps.ca look**: Open Sans, the white wordmark and frosted panels used on every map.
- **Works on phones**, with no scripts and nothing to load but one font.

## Apps

| App | Address | What it shows | Source |
|-----|---------|---------------|--------|
| nbfiremap | [fire.nbapps.ca](https://fire.nbapps.ca) | Live wildfires, smoke, fire weather, burn bans, history | [jtgis/nbfiremap](https://github.com/jtgis/nbfiremap) |
| nbfloodmap | [flood.nbapps.ca](https://flood.nbapps.ca) | River levels, forecasts, flood risk, historical floods | [jtgis/flood](https://github.com/jtgis/flood) |
| nbmap | [map.nbapps.ca](https://map.nbapps.ca) | Reference map: roads, water, Crown land, parcels, trails, tools | [jtgis/nbmap](https://github.com/jtgis/nbmap) |

## How it works

A single static HTML page on GitHub Pages, with its styles inline and no JavaScript. Each app is a separate repository with its own GitHub Pages site on a subdomain of nbapps.ca.

`fire.nbapps.ca` forwards to the fire map's own domain, [www.nbfiremap.ca](https://www.nbfiremap.ca), which is set up at the DNS provider, not in this repository.

## Project structure

```
├── index.html     # the whole page (markup and styles)
├── favicon.svg    # tab icon
├── CNAME          # custom domain: nbapps.ca
└── LICENSE
```

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

### Adding an app

1. Copy one `<article class="app">` block in `index.html` and change the name, address, description, tags and GitHub link.
2. Give it a colour with `style="--c: ..."` (fire is red, flood is blue, map is green).
3. Add a row to the **Apps** table above.

### Shared style and README format

Every nbapps.ca app uses the same look: Open Sans, a white wordmark centred at the top, frosted white panels with 14–16 px corners and soft shadows, and a link back to nbapps.ca in its About, Help or Credits panel. The design tokens are the `:root` variables at the top of each app's stylesheet.

Every README uses this outline, in this order: title and one-line summary; **Live / Source / Part of nbapps.ca** line; disclaimer; Features; Data sources; How it works; Project structure; Running locally (with any maintenance notes); Acknowledgements; License.

## Acknowledgements

- **Government of New Brunswick** and **Government of Canada**, for the open data every app is built on.

## License

[MIT](LICENSE).
