# Electroimpact Propulsion Lab — installable app

An interactive 3D explainer of direct-drive, geared and unducted (open-fan) turbofan engines and a
turbine-powered helicopter drivetrain (UH-60 Black Hawk class, with a composite airframe), viewable in VR and passthrough on Meta Quest 3 / 3S,
opening on a map of where Automated Fiber Placement (AFP) is used to make them.
Built from EI.Propulsion.LabR3.html.

This folder is a self-contained Progressive Web App (PWA): no server code, no database, and no internet
needed to run it after the first visit.

## For IT: hosting
1. Copy this whole folder, unchanged, to any static web host served over **HTTPS**
   (Azure Static Web Apps, Azure Storage static website, IIS, an intranet web server, GitHub Pages, Netlify).
   `index.html` must sit at the top level of the site (or of the sub-folder you publish).
2. Make sure the server sends `.webmanifest` files as `application/manifest+json`
   and `.js` files as `application/javascript` (most hosts already do).
3. Open the address in a browser and confirm the engine loads.

The empty `.nojekyll` file is needed on GitHub Pages: without it, GitHub's site builder (Jekyll) skips the `vendor` folder
and the 3D view cannot load. Keep it with the other files (other hosts simply ignore it).

Nothing else is needed. The 3D library (Three.js 0.186.1, MIT licence) is included under `vendor/`,
and the title font and Electroimpact logo are built into `index.html`, so the app itself makes no calls to outside websites.
The only outside addresses are the two links in the "Manufacturing with AFP" window (the Electroimpact AFP page
and the AFP video); they open in the browser and need an internet connection.

## Installing it
| Device | How |
|---|---|
| Windows (Edge or Chrome) | Open the address → click the **Install app** icon in the address bar (or menu → Apps → Install). It appears in the Start menu as **Electroimpact Propulsion Lab** and can be pinned to the taskbar. |
| Android (Chrome) | Open the address → menu ⋮ → **Install app** / **Add to Home screen**. The home-screen label is **EI Prop Lab**. |
| iPhone / iPad (Safari) | Open the address → **Share** → **Add to Home Screen**. The home-screen label is **EI Prop Lab**. |

After the first visit the app works offline.

## Meta Quest 3 / 3S (VR, tabletop, life-size and passthrough)
1. Host this folder over **HTTPS** (GitHub Pages is fine). VR does not start from a file opened on the headset.
2. On the headset, open the address in **Meta Quest Browser** and bookmark it.
3. Press **Enter VR** (headset icon in the top-right toolbar, or on the start screen), or **Passthrough** to see the model in your room.
   In passthrough, look at a table or the floor until a ring appears, then pull the trigger (or pinch) to place the model.
4. Use the floating panel to change machine, step through the tour, switch Tabletop / Life-size, and use the tools.

| Control | Does |
|---|---|
| Trigger or pinch | Press a panel button; select a part (pointing at a part shows its name) |
| Trigger-drag on the model, or grip | Move the model (grip and twist also turns it) |
| Both grips | Scale and turn the model |
| Left thumbstick | Walk · Right thumbstick: snap turn left / right, up / down |
| A / X | Next / previous tour step · B / Y: bring the panel back / show or hide it |

The headset view leaves out the desktop glow (bloom) effect to keep the frame rate up.

## Updating an earlier install
If an earlier version (Turbofan, EI Turbo or the first Propulsion Lab) is already hosted, replace the files at the same address with this folder.
Installed copies pick up the new version the next time they are opened while online
(this version uses the offline cache name `ei-propulsion-lab-v4`; the old cache is deleted automatically).
Some devices keep showing the old app name or icon until the app is removed and installed again.
For future updates, replace `index.html` and change `CACHE` in `sw.js` to a new value (for example `ei-propulsion-lab-v5`).

## Notes
- The app icon (design A2) and the mark in the top-left corner use the Electroimpact hammer-and-bolt mark without its lettering.
- Opening `index.html` directly from a disk or OneDrive will not offer installation and will not load the 3D view
  (browsers block local module files). It must be served from a web address.
- The model opens at 50% Model Luminosity; drag the slider (bottom left) up to 100% for full reflections and glow.
- The embedded INVERSER title font is marked by its maker as restricted for embedding.
  Confirm the font licence before publishing the app outside the company.
