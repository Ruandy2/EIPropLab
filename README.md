# Electroimpact Propulsion Lab — R4

An interactive 3D explainer of four propulsion systems: the Direct-Drive Turbofan, Geared Turbofan, Unducted Turbofan and Turbine Powered Helicopter. It shows where Automated Fiber Placement (AFP) fits on each one. R4 adds voice narration.

This folder is complete. Everything the app needs is inside it, so you can put it straight back on GitHub (or any web server) after the old files were removed.

## Option 1: run it from your PC

1. Unzip the whole folder. Keep the files together; the page finds them by relative paths.
2. Double-click **EI.Propulsion.Lab.R4.html**. It opens in Chrome, Edge, Firefox or Safari.

Opened from disk, the page loads its 3D library from the internet (cdn.jsdelivr.net), because browsers block local module files. VR, installing and offline use need Option 2.

## Option 2: host it on GitHub Pages (needed for VR on Quest, installing and offline use)

1. Upload **everything inside** the `EI-Propulsion-Lab-R4` folder to the root of your repository, including the hidden `.nojekyll` file and the `vendor`, `audio`, `assets` and `icons` folders. (On github.com: **Add file → Upload files**, drag the folder contents in, then **Commit changes**. Uploading the folder contents keeps the subfolders.)
2. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute or two the site is at `https://<your-user-name>.github.io/<repository-name>/`. That address opens the app (`index.html` forwards to the main page).

On a web address the app uses its own copy of the 3D library in `vendor/` and makes no calls to outside websites, so it works offline after the first visit.

### Install it as an app

| Device | How |
|---|---|
| Windows (Edge or Chrome) | Open the site → **Install app** icon in the address bar. It appears in the Start menu as **EI Prop Lab**. |
| Android (Chrome) | Menu ⋮ → **Install app** / **Add to Home screen**. |
| iPhone / iPad (Safari) | **Share → Add to Home Screen**. |
| Meta Quest 3 / 3S | Open the site in the Quest Browser, then choose **Enter VR** or **Passthrough**. |

### Updating later

Replace the files in the repository with the new folder. Each package uses its own offline-cache name in `sw.js`, so installed copies pick up the new version the next time they open while online.

## Voice narration

- Turn it on or off with the **Narration On / Off** button, or press **N**. In the headset, use the **Narration** button at the top of the floating panel.
- It starts **off** on a PC or phone and **on** in VR and passthrough.
- It reads the explainer box you are looking at: each guided step's title and caption, or the part you clicked in free-explore mode. It stops and restarts cleanly on Next / Previous, a new part, a new engine type, or when turned off. During auto-play, the tour waits for the voice to finish.
- This package holds 171 recorded clips in the Cora neural voice (`audio/`, each file named by a short code for its line). Any line without a clip is read by the browser's built-in voice, choosing Cora if available, otherwise the closest natural-sounding English female voice.
- The first time narration plays, the browser may need one click to allow sound.

## What's in the folder

| Path | Contents |
|---|---|
| `EI.Propulsion.Lab.R4.html` | The application. |
| `index.html` | Start page for a web host; forwards to the application. |
| `audio/` | Recorded Cora narration clips (MP3). |
| `assets/` | INVERSER title font, Electroimpact logo and mark, browser-tab icons. Font and logos are also embedded in the page as a backup. |
| `icons/` | App icons used when installed (32 to 512 pixels, plus a maskable icon for Android). |
| `vendor/three/` | Three.js 0.186.1 (MIT licence), the 3D library, for hosted and offline use. |
| `manifest.webmanifest`, `sw.js` | App install details and offline cache. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Notes

- Figures labelled *illustrative* or *approximate* are simplified for teaching.
- Before sharing outside Electroimpact, check the INVERSER font licence and get Marketing approval for the logo.
