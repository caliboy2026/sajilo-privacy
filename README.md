# Sajilo Privacy Policy — hosting

This repo exists for one reason: Play Store requires every app to
declare a privacy-policy URL on a public website. Sajilo's policy is
`index.md` here; GitHub Pages renders it to a public URL.

## How to publish

1. Create a new public repo on GitHub. Suggested name: **`sajilo-privacy`**.
   Don't initialise with README/license — we already have `README.md`.

2. From this folder, push:

   ```bash
   cd /Users/evanjay/Downloads/sajilo-privacy
   git init
   git add .
   git commit -m "Initial: Sajilo privacy policy"
   git branch -M main
   git remote add origin git@github.com:YOUR_USERNAME/sajilo-privacy.git
   git push -u origin main
   ```

   (Swap `git@github.com:...` for the HTTPS URL if you don't have SSH
   keys set up.)

3. On GitHub, open the repo's **Settings → Pages** and set:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `(root)`
   - Save.

4. Wait ~30 seconds. GitHub builds the page; the URL shows up at the top
   of the Pages settings panel and looks like:

   ```
   https://YOUR_USERNAME.github.io/sajilo-privacy/
   ```

5. **Copy that URL** and paste it into:
   - Google Play Console → App content → Privacy policy
   - `nepali-ime-android/sajilo-play-store/01-store-listing.md` (replace
     the `[TBD — see 02-privacy-policy.md ...]` placeholder)

That's it. No build pipeline, no domain, no maintenance — GitHub
re-renders the page whenever you push.

## Updating the policy later

Edit `index.md`, commit, push. GitHub Pages re-deploys in seconds. The
URL stays the same.

The in-app **Settings → Privacy policy** dialog shows an offline copy of
this text — keep them roughly in sync, but the hosted URL is the
canonical version Play Store points users at.
