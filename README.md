# Turbofan — installable app

An interactive 3D explainer of direct-drive and geared turbofan engines.
This folder is a self-contained Progressive Web App (PWA): no server code, no database, no internet needed after the first visit.

## For IT: hosting
1. Copy this whole folder, unchanged, to any static web host served over **HTTPS**
   (Azure Static Web Apps, Azure Storage static website, IIS, an intranet web server, GitHub Pages, Netlify).
2. Make sure the server sends `.webmanifest` files as `application/manifest+json`
   and `.js` files as `application/javascript` (most hosts already do).
3. Open the address in a browser and confirm the engine loads.

Nothing else is needed. The 3D library (Three.js 0.186.1, MIT licence) is included under `vendor/`,
so the app makes no calls to outside websites.

## Installing it
| Device | How |
|---|---|
| Windows (Edge or Chrome) | Open the address → click the **Install app** icon in the address bar (or menu → Apps → Install). It appears in the Start menu and can be pinned to the taskbar. |
| Android (Chrome) | Open the address → menu ⋮ → **Install app** / **Add to Home screen**. |
| iPhone / iPad (Safari) | Open the address → **Share** → **Add to Home Screen**. |

After the first visit the app works offline.

## Updating
Replace `index.html` and change `CACHE = 'turbofan-v1'` in `sw.js` to a new value (for example `turbofan-v2`)
so installed copies pick up the change.

## Note
Opening `index.html` directly from a disk or OneDrive will not offer installation and will not load the 3D view
(browsers block local module files). It must be served from a web address.
