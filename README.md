# Skill Paths app: Today screen (pilot)

The first screen only, built from `../discovery/Decisions.md`. It is plain HTML, CSS and JS with no dependencies and no network calls.

- `index.html`: the Today screen, path rules, logging sheet, feedback (synthesized sound, particles, haptics), and backup export/import
- `manifest.webmanifest`, `icon.svg`, `sw.js`: what makes it an installable, offline-capable web app

Data lives in the browser's localStorage on each device. Use the ••• menu to export or import a backup file to move it between iPhone and Mac.

## Tested (2026-12-06, in-app browser, 390×844 and 1280×800)
Pull-up and handstand flows from the first log up to Goal completed; one mastery goal per attempt, including a clean attempt confirmed by video later; the pending-video lock-in; Undo; personal-best detection; reload persistence; backup export, re-import and bad-file rejection; mute; desktop two-column layout and the centered logging dialog.

Added 2026-12-06 after the first iPhone test: PNG app icons (`icon-180/192/512.png`, made by `../tools/make_icon.py`), a visible press state and a light haptic on every button, and a results history (tap the last-result line) where any result can be removed.

## Not yet verified
- On a real iPhone: sound, the haptic fallback, safe areas, Add to Home Screen.
- Reduced-motion emulation. The code paths exist but were not emulated.
- Screens smaller than 390×844, e.g. iPhone SE.
- The service worker and the home-screen install both need the app served over HTTPS. Hosting has not been set up or approved.
