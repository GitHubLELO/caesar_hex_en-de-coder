# Caesar + Hex Encoder

A lightweight, single-file web tool for encoding and decoding text using a two-step **Caesar cipher + Hexadecimal** pipeline. Built with plain HTML, CSS, and vanilla JavaScript—no frameworks or build steps required.

## Features
- **Live Encode & Decode:** Updates instantly as you type or adjust the shift slider.
- **Adjustable Shift:** Supports Caesar shifts from `+1` to `+25`.
- **Step-by-Step Preview:** Shows both the intermediate Caesar-shifted text and the final hex output while encoding.
- **One-Click Copy:** Copy encoded or decoded results straight to your clipboard.
- **Zero Setup:** Runs completely client-side in any modern browser.

## How It Works
- **Encode:** Shifts standard English letters (`A–Z`, `a–z`) forward by the selected shift value (leaving numbers, spaces, and punctuation unchanged), then converts every character into its 2-digit lowercase hex code.
- **Decode:** Converts the hex pairs back into characters and reverses the Caesar shift to recover the original message.

> **Note:** Designed for standard ASCII/Latin-1 text (emojis and multi-byte Unicode characters won't round-trip cleanly). This is a fun cipher tool and not intended for real cryptographic security.

## Usage
1. Download or clone the repository.
2. Open the `caesar_hex_encoder.html` in any web browser.
3. And et voila, it works

Or if you just want to use it directly, I've set up a website with it directly:
https://githublelo.github.io/caesar_hex_en-de-coder

## License
This project is licensed under the [MIT License](LICENSE).
