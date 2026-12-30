# Skroutz Vanced

![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-green?logo=googlechrome)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)
<a href="https://deepwiki.com/angelospk/Skroutz-Vanced"><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a>

Chrome extension (Manifest V3) for [Skroutz.gr](https://www.skroutz.gr) that hides sponsored listings, adds inline price history charts, sorts products by discount from their historical low, and lets you save or clear carts.

Available on the [Chrome Web Store](https://chromewebstore.google.com/detail/skroutz-vanced/aamggoaflfffjgpcbccmopohkgppgkdm).

## Features

- **Price history graphs**: Fetches Skroutz price history data and renders inline charts on listing and product pages using Chart.js and D3.js, with localStorage caching.
- **Discount sorting**: Reorders products by percentage difference from their historical low price.
- **Sponsored item removal**: Hides promoted listings on search and category pages.
- **Cart management**: Save named carts to Chrome storage, reload them later, empty the cart in one click, and calculate cumulative shipping weights per shop.
- **Nearby store filter**: Filters listings to products available at nearby stores.

## Installation from Source

1. Clone the repository:
   ```bash
   git clone https://github.com/angelospk/Skroutz-Vanced.git
   ```
2. Open `chrome://extensions/` and enable **Developer mode**.
3. Click **Load unpacked** and select the cloned `Skroutz-Vanced` directory.

## Project Structure

```
Skroutz-Vanced/
├── manifest.json
└── src/
    ├── content-scripts/
    │   ├── cart.js        # Cart save/load/empty and shipping weights
    │   ├── grafima.js     # Price charts, caching, sorting, and filtering
    │   ├── search.js      # Sponsored item hiding
    │   └── product.js     # Product page additions
    ├── lib/
    │   ├── Chart.js
    │   └── d3.v7.min.js
    └── assets/images/
```

## Skroutz Endpoints Used

- `/cart.json`, `/cart/add/{sku_id}.json`, `/cart/remove_line_item/{id}.json`
- `/s/{sku_id}/price_graph.json`
- `/{category}.json`

## Settings

Graph preferences are stored in `localStorage` under `vanced-graph-settings`:

```javascript
{
  autoLoadGraphs: true,
  autoSortProducts: false,
  limit: -10, // Percentage threshold for highlighting a deal in green
  autoHideGraphs: false
}
```

## Disclaimer

Not affiliated with or endorsed by Skroutz S.A.

## License

MIT
