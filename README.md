# Gym Log (web beta)

Workout cards, food and body tracker with XP, streaks and weekly progress photos.
Runs fully in the browser, works offline, and can be added to the home screen like an app.

## Put it online with GitHub Pages (about 5 minutes)

### From a computer
1. Go to github.com → sign in → **+** (top right) → **New repository**.
2. Name it `gymlog`, choose **Public**, and tick **Add a README file**. Click **Create repository**.
3. Unzip `GymLog-web.zip` on your computer.
4. In the repo, click **Add file → Upload files**. Drag in **everything inside** the unzipped folder
   (`index.html`, `sw.js`, `manifest.json`, the icons, the `img` folder, `.nojekyll`). Click **Commit changes**.
   `index.html` must be at the top level of the repo, not inside a folder.
5. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**,
   branch **main**, folder **/ (root)**. Click **Save**.
6. Wait about 1 minute and refresh. Your link appears at the top:
   `https://YOUR-USERNAME.github.io/gymlog/`

### From a phone
The GitHub app can't upload folders. Use github.com in the browser (Desktop site),
or upload from a computer once.

## Install on a phone
- **iPhone (Safari):** open the link → Share → **Add to Home Screen**.
- **Android (Chrome):** open the link → ⋮ menu → **Install app** / **Add to Home screen**.

## Updating later
Upload the changed files again (same names) and commit. Before uploading, open `sw.js` and change
`gymlog-v1` to `gymlog-v2` (then v3…) so phones pick up the new version.

## Good to know
- Data is saved on each phone/browser only. Use **Me → Copy backup / Restore** to move it.
- AI features (food scan, body report, weekly coach) show "coming soon" on the web version.
- Pro is a free preview in this beta: **Me → Beta: try Pro for free → Pro**. No payments are taken.
- The repo is public, so anyone can see the code. No personal data is in it.
