# Ledger Helper (free version)

Take a photo of a ledger page, a receipt or a label, and hear it read out loud.

This version needs **no AWS, no server, no account and no card**. It is one web page that runs entirely in your browser, so your photo never leaves your device.

## Architecture
![Architecture](architecture.png)

## How it works
1. You choose a photo.
2. The page tidies the photo (resize, grey, stronger contrast) so it is easier to read.
3. **Tesseract.js** (open-source text recognition) finds the text in the browser.
4. The browser's built-in **Web Speech API** reads the lines out loud, highlighting each line as it speaks.

```
Photo -> tidy up -> Tesseract.js (finds text) -> Web Speech API (speaks) -> you hear it
```

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app: page, style and code |
| `architecture.png` | The system diagram shown above |
| `LICENSE` | MIT license |

## Host it free on Render
1. Put these files at the top level of a public GitHub repository.
2. Sign in at **render.com** (you can use your GitHub login).
3. Click **New +**, then **Static Site**, and connect your repository.
4. Fill in:
   - **Name:** `ledger-helper`
   - **Branch:** `main`
   - **Build Command:** leave empty (or type `echo ok` if it insists on a value)
   - **Publish Directory:** `.`
5. Click **Create Static Site**. After a minute or two, your link appears at the top, like `https://ledger-helper.onrender.com`.

Any later change you commit to GitHub is published automatically.

You can also host it on **GitHub Pages**: repository Settings, then Pages, then deploy from the `main` branch.

## Limits
- Works best on printed text and neat capital letters in good light. Cursive handwriting is often misread.
- The first photo takes longer, because the reading tool and its English data download once from a public CDN. An internet connection is needed.
- The voice depends on your device and browser, so it sounds different on each one.
- English text only.

## Built with
Tesseract.js (Apache 2.0) and the browser's Web Speech API.

## License
MIT. See `LICENSE`.
