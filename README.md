# modern-school-prompter
Modern School Immersive Teacher Prompter for iPad

A standalone, offline-capable classroom teleprompter with five winter experiences and 80 built-in teaching cues. No login, backend, paid hosting or external runtime dependencies.

## Website

https://lynaldahr0.github.io/modern-school-prompter/

Enable GitHub Pages in this repository's Settings > Pages: Deploy from a branch, main, / (root), then Save. Enable HTTPS if available. The app is designed for the repository subdirectory and uses relative asset URLs.

## iPad installation

1. Open the website in Safari while online.
2. Wait for the page to finish loading.
3. Tap Share > Add to Home Screen.
4. Enable Open as Web App if offered, and tap Add.
5. Open the app from the Home Screen. While still online, confirm Offline ready.
6. Turn on Airplane Mode, reopen the app and test all five scenes before teaching.

## Teaching and customization

Choose a scene, then use Next and Back to navigate cues. Timers and counters are local teaching aids only; displayed Unity keyboard commands must be entered on the room computer. Use Edit scripts to customize cues and save. Use Export scripts to export an individual scene or the complete library as JSON. Use Customize with ChatGPT for the reusable editing prompt, then Import scripts to preview and apply revised JSON. Export a full backup regularly. Settings, session progress and customized scripts are saved in the browser on the device, not synchronized across devices. Safari may clear local data or caches; retain a backup and verify offline readiness before each session.

The five default scripts are embedded in index.html. The manifest and service worker support installation and offline use. No original school PDFs or private records are hosted here.

## V2 — Winter editorial redesign

The premium interface uses original inline SVG winter illustrations, a redesigned reading workspace, a compact teaching-tools menu and scene-specific manual progress guides. It preserves the original 80 cues, JSON format and local-storage key. No external assets are required.

To update an installed iPad app, export a full backup first, connect to the internet, use Operator help > Check for app update, then close all open copies of the app and reopen from the Home Screen. When the Update available button appears in V2 or later, save or discard edits before accepting it. Confirm Offline ready and test all five scenes in Airplane Mode. Do not remove the app or clear browser website data to force a refresh.

Rollback checkpoint: `backup/v1-before-premium-redesign` (original production commit).
