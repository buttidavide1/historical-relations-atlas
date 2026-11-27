# Historical relations atlas · Davide Butti Villa

A personal map project accompanying [Davide Butti Villa's Substack](https://davidebuttivilla.substack.com). Explore Germany and its predecessors' changing relationships using an annual timeline, historical borders and evidence available on click.

The application starts in 1850 and runs to 2025. The 2025 geography is a provisional 2024 snapshot. Relationship colors include explicitly labeled estimates; they are not an independently verified historical matrix. The later sourced spreadsheet has not been integrated into this version.

## Run

Open `index.html` in a current browser, or serve the repository as a static site. Data, styles and libraries are embedded, so the map also runs offline. Source/evidence links require internet when clicked.

GitHub Pages should publish the `main` branch from the repository root. `.nojekyll` disables Jekyll processing.

## Future article backlink

The CALASTAR logo has been removed. A link labeled **About this map on Substack** is configured but hidden until the article exists. In `index.html`, find the small JSON script with `id="publication-config"` and replace `"articleUrl": null` with the article's final HTTPS URL. Do not alter the research payload.

The editable local project has separate `source/`, `inputs/`, `config.json` and `build.py` files. Set `articleUrl` in that config and run `python3 build.py` to regenerate the published entry page. Original research and the complete earlier archive remain in the owner's local project; only the browser application and its attribution are published here.

## Attribution

Historical cartography: [Seshat / Cliopatria v0.2.1](https://github.com/Seshat-Global-History-Databank/cliopatria/tree/v0.2.1), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Map encoding uses quantized shared topology; country boundaries have not been independently certified. Italian Africa is grouped with the Kingdom of Italy in the interface.

D3 and TopoJSON client are used under their bundled ISC licenses. Research judgments and their limitations remain accessible in country details.
