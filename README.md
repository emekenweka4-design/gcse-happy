# StudyQuest (GitHub Pages–Ready Static Build)

Full static frontend export of StudyQuest, fixed for **GitHub Pages** (both `username.github.io` and `username.github.io/repo-name/`), Netlify, Vercel, and local servers.

## What was fixed for GitHub Pages
1. **No underscore filenames:** Renamed `_app-*.js` to `app-*.js` and included `.nojekyll` so GitHub Pages' Jekyll build never skips app chunks.
2. **Relative `./assets/` paths:** Fixed CSS, JS, fonts, and favicon paths so they load correctly from any repository subpath (`/repo-name/`).
3. **Hash-based routing (`#/subjects/maths`):** Navigation and page refreshes work seamlessly on GitHub Pages without 404s.
4. **Local Leaderboard & Profile backend:** Replaced the 6 Base44 `/_serverFn/*` server endpoints with a `localStorage`-backed local store (register username, earn XP, level up, unlock achievements, view profile, upload local avatar, and see your profile on the leaderboard—all saved in the browser).
5. **No external font/analytics dependencies:** `Plus Jakarta Sans` variable fonts and the favicon are bundled locally; Base44 tracking scripts and analytics POST calls are removed.

## Deploying to GitHub Pages
1. Upload all files inside this zip to the root of your GitHub repository (including `.nojekyll` if uploading via git; even without `.nojekyll`, there are no `_`-prefixed asset files).
2. In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch** → choose `main` and `/ (root)`.
3. Visit `https://<your-username>.github.io/<your-repo-name>/`.

## Notes
- **Works fully locally:** Dashboard, all 59 subjects & 281 topics, 140 exam-style questions, timetable planner, video lesson catalogue, past papers directory, player profile, achievements, and local leaderboard.
- **Requires internet:** Playing embedded/linked external YouTube lesson videos and opening external past-paper resources.
- **Multi-user global leaderboard:** Because GitHub Pages is static hosting with no backend server, your leaderboard, profile, and XP are stored locally in your browser (`localStorage`).
