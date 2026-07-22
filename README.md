[README.md](https://github.com/user-attachments/files/30248828/README.md)
# Jyutping Highlight

Chrome extension that shows **Cantonese Jyutping** romanization whenever you highlight Chinese characters on a webpage.

## Features

- Highlight any Chinese text (Simplified or Traditional) → a tooltip appears with Jyutping
- **Phrase grouping** (v1.2): compounds stay together when possible (e.g. 香港, 圖書館, 唔該, 上堂)
  - Unicode word segmentation (zh-HK)
  - Jyutping dictionary multi-character matches
  - Extra Cantonese/HK common phrases
- **Spoken pronunciation** (v1.3): ▶ Speak uses the system Web Speech API (prefers Cantonese / zh-HK)
  - Play the full selection
  - Click a phrase chip to hear just that part
  - Optional auto-speak on select (popup toggle)
- **English definitions** (v1.3.2): hover a chip → definition row (CC-CEDICT)
  - Exact phrase match when available, else per-character
- Phrase chips + single-character chips
- **Copy** button for the full romanization string
- Toggle on/off from the extension popup
- Works offline for romanization (TTS uses your OS/Chrome voices)

## Install (developer mode)

1. Build the extension (one-time, or after code changes):

   ```bash
   cd jyutping-highlight
   npm install
   npm run icons
   npm run build
   ```

2. Open Chrome and go to `chrome://extensions`
3. Turn on **Developer mode** (top right)
4. Click **Load unpacked**
5. Select the **`dist`** folder inside `jyutping-highlight`

## Usage

1. Browse any page with Chinese text
2. Select / highlight Chinese characters with your mouse
3. A dark tooltip shows:
   - Original text
   - Full Jyutping line (e.g. `nei5 hou2`)
   - Per-character chips
4. Press **Esc** or click away to dismiss; use **Copy** to copy the reading

## Project layout

```
jyutping-highlight/
  src/
    content.js    # selection listener + tooltip
    content.css   # tooltip styles
    popup.html    # on/off UI
    popup.js
  icons/          # extension icons
  dist/           # load this folder in Chrome
  build.mjs
  manifest.json
```

## Notes

- Conversion uses the open-source [`to-jyutping`](https://www.npmjs.com/package/to-jyutping) library (CanCLID).
- Readings use tone numbers (1–6), e.g. `gwong2 zau1` for 廣州.
- Multi-character words may share context-aware readings from the library’s dictionary.
- Selections longer than 200 characters are truncated in the tooltip.

## License

MIT — conversion library is BSD-2-Clause (CanCLID/to-jyutping).
