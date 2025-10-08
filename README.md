# NewsDOT-web
# adfrontend

Small front-end project. This README explains what this folder contains and how to run it locally.

## What this is
- JavaScript entry: `src/js/main.js` — uses jQuery, WOW.js, counterup2 and Owl Carousel.
- Assumes a bundler (webpack/parcel/rollup) or simple static HTML that includes a built script.

## Prerequisites (Windows)
- Node.js (recommended v16+)
- npm (comes with Node)
- Optional dev server / bundler: parcel, webpack, vite, or live-server

## Quick start

1. Open the project folder in VS Code:
   ```powershell
   code "d:\DO NOT DELETE\SLIIT\PPA\N DES PPA\adfrontend\adfrontend"
   ```

2. Install dependencies (run in the project root where package.json lives):
   ```powershell
   npm install
   ```

3. How to run (pick one based on your setup)

- If the project already has a bundler/dev script (check `package.json` scripts):

  ```powershell
  npm run dev
  # or
  npm start
  ```

  These should start a local dev server and rebuild on changes.

- If there is no bundler and you have a plain `index.html` that expects a built bundle:
  - Build with your bundler (example):
    ```powershell
    npm run build
    ```
  - Open the resulting `dist/index.html` (or equivalent) in the browser, or serve it:
    ```powershell
    npx live-server dist
    ```

- Quick minimal option (no bundler):
  - If you only want to test `main.js` by including it directly, ensure your `index.html` includes required libraries from CDN and a script tag for `main.js`. Then open `index.html` in the browser. This is only recommended for quick tests.

## Common scripts to add (if missing)
Add these to `package.json` under "scripts" if you want simple commands (example uses parcel):
```json
"scripts": {
  "dev": "parcel src/index.html --port 1234",
  "build": "parcel build src/index.html --dist-dir dist",
  "start": "npm run dev"
}
```
Install parcel if you use this:
```powershell
npm install --save-dev parcel
```

## Notes about main.js
- Expects jQuery to be available (it imports jQuery).
- Initializes WOW.js, counterUp, Owl Carousel and a few UI behaviors (dropdown hover, back-to-top, video modal).
- When using a bundler, ensure CSS for Owl Carousel is included in your bundling pipeline.

## Troubleshooting
- "module not found" errors: run `npm install` and check package.json.
- If behaviors don't appear in the browser, open DevTools console for errors and ensure the bundled script is loaded.
- For missing CSS, include `owl.carousel/dist/assets/owl.carousel.css` in your build or link it from a CDN.

## Where to edit
- JS entry: `src/js/main.js`
- HTML: `src/index.html` or your project's HTML file
- Assets/CSS: `src/css` (if present)
