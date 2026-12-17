# nbapps

The landing page for nbapps.ca: one place that links to every free New Brunswick map app, with a short description and source link for each.

**Live:** [nbapps.ca](https://nbapps.ca) · **Source:** [github.com/jtgis/nbapps](https://github.com/jtgis/nbapps) · Part of [nbapps.ca](https://nbapps.ca)

> **Disclaimer:** These are unofficial community projects. For emergencies and official information, check [GNB Fire Watch](https://www.gnb.ca/en/topic/laws-safety/emergency-preparedness-alerts/fire-watch.html), [GeoNB River Watch](https://geonb.snb.ca/rwm/#en) and [gnb.ca](https://www.gnb.ca/).

---

## Features

- **One entry per app**, with what it shows, a link to the live map and a link to its source.
- **Plain and light**: one column of text on a white page with a small line logo for each app. No scripts, web fonts or image files (the logos are inline SVG).

## Apps

| App | Address | What it shows | Source |
|-----|---------|---------------|--------|
| nbmap | [map.nbapps.ca](https://map.nbapps.ca) | Reference map: roads, water, Crown land, parcels, trails, tools | [jtgis/nbmap](https://github.com/jtgis/nbmap) |
| nbfiremap | [fire.nbapps.ca](https://fire.nbapps.ca) | Live wildfires, smoke, fire weather, burn bans, history | [jtgis/nbfiremap](https://github.com/jtgis/nbfiremap) |
| nbfloodmap | [flood.nbapps.ca](https://flood.nbapps.ca) | River levels, forecasts, flood risk, historical floods | [jtgis/nbfloodmap](https://github.com/jtgis/nbfloodmap) |
| nbtimbermap | [timber.nbapps.ca](https://timber.nbapps.ca) | Timber volume, species mix and stand averages for any parcel or drawn area | [jtgis/nbtimbermap](https://github.com/jtgis/nbtimbermap) |

## How it works

A single static HTML page on GitHub Pages, with its few styles inline and no JavaScript. Each app is a separate repository with its own GitHub Pages site on a subdomain of nbapps.ca.

`fire.nbapps.ca` forwards to the fire map's own domain, [www.nbfiremap.ca](https://www.nbfiremap.ca), which is set up at the DNS provider, not in this repository.

## Project structure

```
├── index.html     # the whole page (markup and styles)
├── favicon.svg    # tab icon: New Brunswick outline (black, white in dark mode)
├── CNAME          # custom domain: nbapps.ca
└── LICENSE
```

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

### Adding an app

1. Copy one `<section class="app">` block in `index.html` and change the name, description, links and logo. Logo colours are the `.fire`, `.flood`, `.timber` and `.map` classes in the `<style>` block; add one for a new app.
2. Add a row to the **Apps** table above.

### Shared style and README format

Every nbapps.ca map uses the same look: Open Sans, a white wordmark centred at the top, frosted white panels with 14–16 px corners and soft shadows, and a link back to nbapps.ca in its About, Help or Credits panel. The design tokens are the `:root` variables at the top of each app's stylesheet.

Every README uses this outline, in this order: title and one-line summary; **Live / Source / Part of nbapps.ca** line; disclaimer; Features; Data sources; How it works; Project structure; Running locally (with any maintenance notes); Acknowledgements; License.

## Acknowledgements

- **Government of New Brunswick** and **Government of Canada**, for the open data every app is built on.

## License

[MIT](LICENSE).
