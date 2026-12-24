# China Rida Annual Gala Lucky Draw

[简体中文](README.md) · [About](docs/ABOUT.en.md) · [Live demo](https://yfeiwu.github.io/lucky-draw/)

A standalone lucky draw webpage branded for China Rida's annual gala and designed for large displays. It also runs offline.

![Dark theme](docs/images/preview.webp)

![Light theme](docs/images/preview-light.webp)

## Features

- Transparent China Rida SVG logo with a navy and red visual identity
- Light and dark themes with the last choice saved in the browser
- 3D participant reel, winner reveals, confetti, and sound effects
- Five configurable prize tiers, with zero-seat tiers hidden from the draw page
- Manual roster entry and local CSV or Excel `.xlsx` import
- Automatic removal of winners from the candidate pool and CSV export of results

## Getting started

1. Open the [live page](https://yfeiwu.github.io/lucky-draw/) or open `index.html` in Chrome or Edge.
2. Select **Roster & Settings** (「名单与设置」) to configure the event, participants, and prize seats.
3. Select **Import CSV / Excel** (「导入 CSV / Excel」) to preview a file. Replace or append the roster, then save the settings.
4. Select **Start Draw** (「开启幸运」) to draw a winner. Export results from the winners panel.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| F | Toggle fullscreen |
| Space | Start or continue a draw |
| M | Toggle sound effects |
| Number keys | Select a prize in the order shown on the draw page |
| Esc | Close a dialog |

## Rosters and prizes

Enter one participant per line as `name,department`, or import a file with name and department headers. The columns can appear in either order. Other columns are ignored. For workbooks with multiple sheets, choose the sheet to import. A CSV template is available in settings.

CSV files can use UTF-8, UTF-16, or GB18030. Save older `.xls` files as `.xlsx` before importing. Each import is limited to 20 MB and 50,000 rows. Duplicate name and department pairs are merged.

Set a prize tier to zero seats to hide it from the draw page. It can be enabled again in settings. A tier with recorded winners cannot be reduced below the number already drawn.

## Data and files

The roster, settings, and results are stored in the current browser's local storage. Imported files are processed in the browser. Replace the sample roster before the event.

`index.html` includes the logo, styles, and scripts. [china-rida-logo.svg](assets/china-rida-logo.svg) is the standalone transparent logo. The dark header uses a lighter wordmark for readability.

## Project structure

```text
index.html                 Draw page
README.md                  Chinese guide
README.en.md               English guide
assets/
  china-rida-logo.svg      Standalone vector logo
docs/
  ABOUT.md                 Chinese overview
  ABOUT.en.md              English overview
  images/                  Current and historical previews
```
