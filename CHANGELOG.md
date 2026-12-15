# Release notes

## 1.0 | Release Edition

- Preserved the v0.9 combat and certification rules, including Plus-only mission card confirmation and the timed-run boundary safeguard.
- Updated release branding throughout the title screen, Sound Lab, attract sequence, footer and in-game manual.
- Added a first-launch Num Lock and keypad-control reminder and audio activation guidance.
- Prevented ordinary Enter/Space from activating a focused control during gameplay in strict keypad mode, and improved Num Lock guidance on submenus.
- Prevented a hidden document from entering active play during a launch.
- Added a standalone illustrated eight-page player manual, outlined vector and PNG logos, favicon, promotional key art made from actual game assets, and genuine game screenshots.
- Packaged the game for static GitHub Pages deployment with `index.html`, `.nojekyll`, a README and setup guide.
- Preserved the existing pilot database key and backup format. A move from a local file to a website still requires export/import because storage origins differ.

### Verification performed

- Node JavaScript syntax validation.
- Chromium simulated keypad regression across all eight sectors, including wave and boss progression, bonus expiry and result-card protection.
- Six Academy drills, certification thresholds, interrupted tests, Daily Intercept, backup validation and real browser backup download/upload events.
- All twelve in-game manual pages and accessibility class toggles.
- Strict keypad focused-control protection and submenu Num Lock warning.
- Sound Lab playback, all 32 cues rendered with finite non-silent samples, demo isolation, launch flow and reduced-motion launch behavior.
- Actual rendered title, combat, boss, Academy and star chart screenshots; eight-page PDF visual review.
- Local static HTTP request returned 200 and the release HTML. Browser navigation to localhost is blocked in the test environment; Chromium rendering was tested by loading the document directly with simulated local storage. Live GitHub Pages deployment, browser-local persistence, physical keypad behavior, subjective audio and cross-browser human playtesting remain to be verified by the owner.
