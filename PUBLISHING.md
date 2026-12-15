# Publish NUMBLASTER on GitHub Pages

The game is static HTML, CSS and JavaScript, and needs no build, npm install, database, web server configuration or API key. GitHub Pages serves it as a website. Visitors will not need a GitHub account or a separate download to play.

## 1. Prepare

1. Extract the release ZIP on your computer.
2. If you want to carry over pilot data from an older local game, open that game, press 7 (Settings), then + (Pilot Data), then 1 (Export). Keep that JSON privately. It is not part of the upload.
3. Sign in at https://github.com/new.
4. Repository name: `numblaster`. Description: `Retro arcade space combat powered by real 10-key skill.`
5. Select Public if using GitHub Free for Pages. Do not select a license until you decide what permission you wish to give others. Create the repository. You may initialize it with a README and replace that README with the packaged version.

## 2. Upload the release

1. From the repo's Code tab, choose Add file > Upload files (or the upload link on an empty repo).
2. Drag in the **contents** of the extracted ZIP, not the ZIP itself and not a parent folder. The top-level files must include `index.html`, `README.md`, `.nojekyll`, `Flight_Manual.pdf`, `CHANGELOG.md`, `PUBLISHING.md`, and the `assets` directory.
3. Use `Release NUMBLASTER v1.0` as the commit message. Commit to `main` if permitted; otherwise merge the pull request into `main`.
4. Confirm `index.html` appears at the top level of the Code tab. If `.nojekyll` was hidden by your file manager and not uploaded, choose Add file > Create new file, enter `.nojekyll` as its name, and commit the empty file (or a newline). It disables unnecessary Jekyll processing.

## 3. Enable GitHub Pages

1. Open the repository's Settings tab, then Pages in the sidebar.
2. Under Build and deployment, choose **Deploy from a branch** for Source.
3. Select branch `main` (or the actual default branch if different) and folder `/(root)`.
4. Save. Watch the Actions tab for the Pages deployment to finish. In Settings > Pages, use Visit site once the link appears. Enable Enforce HTTPS if offered.

The usual project URL is `https://YOUR-USERNAME.github.io/numblaster/` (replace YOUR-USERNAME with your actual GitHub account name). Use the actual displayed Pages URL if it differs. The manual will be at `https://YOUR-USERNAME.github.io/numblaster/Flight_Manual.pdf`.

## 4. Verify before sharing

- Open the Pages URL in a normal desktop Chrome or Edge window and again in a private/incognito window. The game should open at the title screen, not show HTML code. Confirm no login or download prompt.
- Turn on Num Lock. Press 2, navigate to Home Row, confirm with Enter and engage with Plus. Enter codes, and press Plus to advance the debrief.
- Press 3 from base and complete a 60-second test. Try a trailing Enter when the timer ends; verify the report stays visible until Plus is pressed. Confirm a paused test is unranked.
- Check music after the first keypad input, sound and volume controls, fullscreen, a sector mission and the bonus round.
- In the normal window, create a pilot and refresh. Verify it persists. Export a JSON backup and restore it in the hosted game if migrating from a previous version. Private browsing data may be discarded when closed.
- Check the manual link and inspect the layout on your typical screen. If you can, repeat in Firefox and Safari with a physical keypad.

## 5. Future updates

Replace the repository's `index.html` with the next standalone game file, keeping its name and Pages URL unchanged. Commit to the publishing branch. Update the README, manual and release notes as appropriate. GitHub Pages redeploys after the commit; do not recreate the repo for each update. Browser records generally persist on the same origin, but keep backups. To publish a versioned downloadable release, use Releases > Draft a new release and tag `v1.0.0` (or the next version).

## If something goes wrong

- **404:** Check the deployment result in Actions, the branch and folder in Pages settings, and that `index.html` is at the publishing root. Use the URL reported by Pages, not the GitHub repository or raw file URL.
- **Old build:** Check the deployment completed, then refresh the page with Ctrl+F5 or test a private window.
- **No sound:** Browser autoplay requires first interaction; press a keypad key or click once. Check / (music), - (effects) and volume settings.
- **Keypad not working:** Turn on Num Lock and click the page once if it lacks keyboard focus. Ranked play requires physical numpad events. A regular keyboard can be enabled for unranked practice in Settings.
- **Missing pilot records:** Local HTML files and the hosted website use different browser storage. Use the backup export/import flow. Do not upload backups to GitHub.

## Important distribution choices

Public GitHub repositories expose all game code and assets. No license has been chosen for you. Even private repository hosting does not keep browser-delivered code secret. GitHub Pages is suitable for a free public game/demo, but GitHub states it is not intended for online businesses, e-commerce or commercial SaaS. If you later monetize the game, use hosting with terms suited to commercial games and review the license and branding first.

Official documentation:
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
