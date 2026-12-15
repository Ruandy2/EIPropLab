# Electroimpact Propulsion Lab — R4

An interactive 3D explainer of four propulsion systems. It covers the Direct-Drive Turbofan, Geared Turbofan, Unducted Turbofan and Turbine Powered Helicopter, and shows where Automated Fiber Placement (AFP) fits on each one. R4 adds voice narration.

## Run it

1. Unzip the whole folder. Keep the files together, because the page finds them with relative paths.
2. Double-click **EI.Propulsion.Lab.R4.html**. It opens in Chrome, Edge, Firefox or Safari.
3. Pick a machine on the start screen.

You need an internet connection the first time, because the page loads its 3D library (Three.js 0.186.1) from cdn.jsdelivr.net.

## Voice narration

- To turn narration on or off, use the **Narration On / Off** button at the bottom left, or press **N**.
- Narration starts **off** on a PC or phone and **on** in VR and passthrough. Inside the headset, use the **Narration** button at the top of the floating panel.
- The voice reads the explainer box you are looking at: each guided step's title and caption, or the part you clicked in free-explore mode.
- It stops and restarts cleanly when you use Next or Previous, choose another part, change the engine type or turn narration off. During auto-play, the tour waits for the voice to finish before it moves on.
- Recorded clips use the Cora neural voice. They are in `audio/`, and each file is named with a short code for its line of text.
- Any line without a clip is read by the browser's built-in voice. The app picks Cora if the device has it; otherwise it picks the closest natural-sounding English female voice.
- The first time narration plays, the browser may ask for one click to allow sound.

## What's in the folder

| Path | Contents |
|---|---|
| `EI.Propulsion.Lab.R4.html` | The application. Open this file. |
| `audio/` | Recorded Cora narration clips (MP3). |
| `assets/INVERSER.TTF` | Title font. Loaded by relative path; a backup copy is embedded in the page. |
| `assets/ei-logo-white.png`, `assets/ei-mark-white.png`, `assets/EI_Sharp_Logo_White_On_Black.jpg` | Electroimpact logo and hammer-and-bolt mark. Copies are embedded in the page, because the VR panel draws them on a canvas, which a browser does not allow from local files. |
| `assets/icon-32.png`, `assets/icon-192.png`, `assets/apple-touch-icon.png` | App and browser-tab icons. |

## VR on Meta Quest 3 / 3S

WebXR needs a secure web address (https). A file opened from disk cannot start VR. Host this folder on any https web server, such as GitHub Pages, and open it in the Quest Browser. Then choose **Enter VR** or **Passthrough**.

## Notes

- Figures labelled *illustrative* or *approximate* are simplified for teaching.
- Before you share this outside Electroimpact, check the INVERSER font licence and get Marketing approval for the logo.
