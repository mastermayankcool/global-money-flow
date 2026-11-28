# Global Money Flow Dashboard

A free, installable progressive web app for end-of-day/delayed cross-asset monitoring.

## Deploy with GitHub Pages
1. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then Save.
5. Open the published HTTPS URL on Android Chrome. Use the browser menu → **Add to Home screen** / **Install app**.

## Data sources and limitations
- Indices, listed futures and dollar index: Yahoo Finance chart endpoint via a public CORS proxy (unofficial, no SLA; availability can change).
- Brent/WTI spot, USD/INR reference and US Treasury curve: Snapdata daily snapshots.
- FII/DII and India market breadth: links to NSE pages; these are not automatically scraped.
- The app does not calculate actual capital flows from price changes. Confirm flows using official FII/DII, delivery and bond-market data.
- This is not a broker terminal and is not suitable for trade execution. Free endpoints are best-effort and may be delayed, missing or revised.
