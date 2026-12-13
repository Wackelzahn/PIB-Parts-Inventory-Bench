# PIB – Parts Inventory Bench

PIB is a single-file web application for managing an inventory of SMD and other electronic parts. It runs entirely in the browser: there is no server, no installation and no build step. The complete program is the file `index.html`.

Current version: **2.9.1**

## Features

- Parts list with live search, filters for type and size, low-stock view and an archive for parts that are no longer used
- Own numbering of every part (R-0001, C-0001, IC-0001 and so on). Numbers are never reused and change only when the part type changes
- DigiKey lookup (Product Information API v4) that fills in manufacturer, description, package, datasheet and the DigiKey part number
- Completion of missing DigiKey data for the whole database, followed by a DigiKey basket from the order quantities
- Label printing on A4 sheets, on an OK1000P label printer and on a Niimbot M2-H (40 x 20 mm) over Bluetooth. Every label carries the part number and a Code 128 barcode
- Barcode and 2D scanner support for DigiKey, TME and own labels (a scanner that behaves like a keyboard is sufficient)
- Complete keyboard operation, described on the Help page inside the program
- Three themes (charcoal, light and classic blue), a screen size of 1920 x 1080 or larger is assumed
- Export and restore of the whole database as a JSON file

## Which browser to use, and why

**Use Google Chrome or another Chromium browser (Microsoft Edge, Brave, Opera, Chromium).**

The Niimbot M2-H label printer is controlled through the Web Bluetooth API. This interface exists only in Chromium-based browsers. Firefox and Safari do not provide it, so printing to the Niimbot does not work there. All other functions (inventory, search, DigiKey lookup, A4 and OK1000P labels, scanner, order basket) work in any current browser, but Chrome is the tested reference.

### Open the file from a local web server, not directly from the disk

Web Bluetooth is only available in a secure context. That means the page must be served from `http://localhost` (or from an `https://` address). If the file is opened by double-clicking it (`file://...`), Chrome reports that Web Bluetooth is not available.

The simplest way is Python, started in the folder that contains `index.html`:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome. On Windows the command is usually `python -m http.server 8000`. Make sure the command is started in the correct folder, otherwise the browser shows a 404 error.

### Bluetooth on Linux

On Linux, Chrome may need the experimental web platform features switched on before Web Bluetooth works. Open `chrome://flags/#enable-experimental-web-platform-features`, set the flag to Enabled and restart the browser.

### Why not simply open the file?

Two further reasons for the local server: the data is stored in the browser per address (see below), so a fixed address such as `http://localhost:8000` keeps it in one place, and the program can load the optional local copy of the Niimbot driver (`niimbot.js`) from the same folder.

## Data storage and backups

All data is kept in the `localStorage` of the browser, under the address from which the page was opened. Consequences:

- `http://localhost:8000`, `file://` and another browser or profile each have their own, separate database
- Clearing the browser data deletes the database
- Use **Database > Export JSON** regularly to save a backup, and **Restore backup** to load it again

The DigiKey Client ID and Client Secret are entered in **Settings** and stored only in the same local storage. They are not part of the file and are never sent anywhere except to DigiKey. The Client Secret is also left out of exported JSON backups, so enter it again after moving to a new browser or computer. Restoring a backup keeps the credentials already stored in the browser.

## DigiKey API

Create an application at the DigiKey developer portal (Product Information API v4, client credentials), then enter the Client ID and Client Secret in Settings. The status indicator at the bottom left of the program shows whether the connection works.

## Internet access

The program is one file, but it loads three things from the internet when they are available:

- the fonts Nunito and Michroma from Google Fonts (without them the system font is used)
- the Niimbot driver `niimbot-web-bluetooth` from jsDelivr or unpkg, unless a `niimbot.js` file lies next to `index.html`
- the DigiKey API, for lookups

## Keyboard in short

| Key | Action |
| --- | --- |
| Tab | Switch between the search field and the parts list |
| Up / Down | Select the previous or next part |
| Enter | Open the selected part for editing |
| Space | Mark the part for label printing |
| Left / Right | Decrease or increase the order quantity |
| + | Add a new part |
| L / A / T / S | Low-stock view, archive, type filter, size filter |
| ? | Open the Help page |

The Help page inside the program lists all keys and is kept up to date with the program.

## Hardware used during development

- Niimbot M2-H label printer, 40 x 20 mm labels, over Bluetooth in Chrome
- OK1000P label printer and normal A4 printers for the other label formats
- A small Bluetooth 2D barcode scanner in keyboard mode

## License

PIB is free for personal and other non-commercial use. Commercial use, and any modification of the program, require the written consent of the author. The program may be redistributed only unchanged and together with the license. The full text is in the file [LICENSE](LICENSE). Because of these terms it is source-available but not open source in the usual sense.

Questions about consent or a commercial license can be sent through the GitHub account Wackelzahn.

See [CHANGELOG.txt](CHANGELOG.txt) for the version history.
