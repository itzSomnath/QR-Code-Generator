# QR Code Generator

Turn any text or link into a downloadable QR code.

**Live demo:** https://itzsomnath.github.io/QR-Code-Generator/

## Overview

Type some text or a link, pick a size and press **Generate**. The QR code appears instantly and can be saved as a PNG with **Download**.

## Features

- Text or URL input
- Ten sizes, 100×100 to 1000×1000
- Download as PNG
- Warns when the input is empty

## How it works

The app uses the qrcodejs library to draw the code in the page. **Download** reads the generated image (or canvas) as a data URL and saves it as `QR_Code.png`.

## Controls

Type text, choose a size, press **Generate**, then **Download**.

## Built with

- HTML
- CSS
- JavaScript
- [qrcodejs](https://github.com/davidshimjs/qrcodejs)

## Run it locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

Or serve the folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Project structure

```text
QR-Code-Generator/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Credits

- Based on the QR code generator tutorial by Code Traversal.
- QR codes drawn with qrcodejs by Shim Sangmin.

## Author

**Somnath Low**

- Portfolio: https://somnathlow.vercel.app
- GitHub: [@itzSomnath](https://github.com/itzSomnath)
