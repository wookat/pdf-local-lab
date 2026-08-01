# pdf-local-lab

Small, self-contained examples of processing PDFs **entirely in the browser** — no server, no upload, no build step. Open any example as a plain HTML file and drop a PDF on it.

Why this exists: most "free PDF tools" websites upload your file to a server. The browser can already do the work locally via WebAssembly and JavaScript, which is faster for the user and strictly better for privacy. These examples show the minimal code for each task using well-known open-source engines:

| Example | Engine | What it shows |
|---|---|---|
| [`examples/merge.html`](examples/merge.html) | [pdf-lib](https://pdf-lib.js.org/) | Merge several PDFs into one, preserving page sizes |
| [`examples/split.html`](examples/split.html) | pdf-lib | Extract a page range into a new PDF |
| [`examples/render-to-png.html`](examples/render-to-png.html) | [pdf.js](https://mozilla.github.io/pdf.js/) | Render each page to a PNG at chosen resolution |
| [`examples/encrypt.html`](examples/encrypt.html) | [qpdf](https://github.com/qpdf/qpdf) (wasm) | Password-protect a PDF with AES-256, fully client-side |

## Running

No install, no bundler. Either open the files directly, or serve the folder (some browsers restrict wasm from `file://`):

```sh
npx serve .
# or
python3 -m http.server
```

Engines are loaded from public CDNs in each example, so each HTML file is a complete, copy-pasteable reference.

## How to verify nothing is uploaded

1. Open your browser DevTools → Network tab.
2. Drop a PDF on any example and run it.
3. You will see the engine script/wasm downloads — and **no request containing your file**. Load the page first and switch to airplane mode if you want a stronger proof.

## Notes

- `pdf-lib` handles document assembly (merge/split/reorder). It cannot decrypt encrypted PDFs.
- `pdf.js` is the rendering engine Firefox uses for its built-in PDF viewer.
- `qpdf` compiled to WebAssembly gives you real AES-256 encryption/decryption and structural compression in the browser sandbox.
- For OCR, [tesseract.js](https://github.com/naptha/tesseract.js) follows the same pattern (download the engine, process locally); it's omitted here only because language data files are large.

## Who maintains this

Extracted from the code behind [HonestPDF](https://pdf.zalize.com) — a free, no-subscription PDF toolbox built on exactly these techniques (all local tools free, only metered AI features are paid). The examples are MIT-licensed; use them however you like.

## License

MIT
