# Spectrum Notes: launch guide

A free, private notebook for parents of neurodivergent children. It's an installable web app (PWA) that works offline, and you can wrap it for Google Play without changing any code.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole app (one file) |
| `manifest.webmanifest` | App name, colours and icons for "Add to Home Screen" and Play |
| `sw.js` | Offline support (caches the app's own files only) |
| `privacy.html` | Privacy policy: put your contact email in it before publishing |
| `icons/` | App icons (normal, maskable for Android, Apple) |
| `fonts/`, `vendor/` | Bundled fonts, PDF and Excel libraries, so nothing loads from third parties |
| `.well-known/assetlinks.json` | Placeholder: PWABuilder gives you the real content (step 3) |
| `play-store-listing.md` | Draft Play Store text and form answers |

## 1. Before you publish

- Replace `[YOUR-CONTACT-EMAIL]` in `privacy.html`. A new address like `spectrumnotes.app@gmail.com` keeps it separate from your personal email.
- Check the name isn't taken in Google Play and as a domain. If it is, change it in `index.html` (`APP` constant and `<title>`), `manifest.webmanifest`, `privacy.html`.

## 2. Host it (free, about 10 minutes)

Any static host with HTTPS works. Cloudflare Pages or GitHub Pages:

**GitHub Pages**
1. Create a public repo, e.g. `spectrum-notes`, and upload everything in this folder (including the hidden `.well-known` folder).
2. Settings → Pages → Deploy from branch → `main` / root.
3. Optional: add a custom domain (`spectrumnotes.app` or similar) under Settings → Pages.

**Cloudflare Pages**: Create project → Upload assets → drag this folder.

Then open the site on your phone: Chrome menu → **Install app** / **Add to Home screen**. Turn on airplane mode and reopen it to check it works offline.

> Updating: edit and re-upload `index.html`, and bump `VERSION` in `sw.js` (e.g. `sn-v2`) so phones pick up the new version.

## 3. Package for Google Play (PWABuilder)

1. Go to **pwabuilder.com**, enter your site URL, and fix anything it flags (it should score well).
2. **Package for stores → Android → Google Play.**
   - Package ID: e.g. `app.spectrumnotes.twa` (permanent, choose carefully)
   - App name: Spectrum Notes · Launcher name: Spectrum Notes
   - Keep "Signing key: Create new". **Download and back up the signing key and passwords.** You need them for every update.
3. You get a zip with an `.aab` file (upload to Play) and an `assetlinks.json`.
4. Replace `.well-known/assetlinks.json` on your site with that file and re-upload. This removes the browser bar inside the app.
   - After Play App Signing is enabled, also add the SHA-256 fingerprint from Play Console → Setup → App integrity to that file.

## 4. Google Play Console checklist

1. **Create app**: Spectrum Notes · App · Free.
2. **App content** (Policy → App content):
   - Privacy policy URL: `https://YOUR-SITE/privacy.html`
   - Ads: No
   - App access: All functionality available without special access
   - Content rating questionnaire: reference/utility app, no objectionable content
   - Target audience: **18+** (parents and caregivers). It isn't designed for children.
   - **Data safety**: No data collected, no data shared (everything stays on the device). See `play-store-listing.md`.
   - **Health apps declaration**: declare the health features honestly (see `play-store-listing.md`). Don't tick "no health features".
3. **Store listing**: use the text in `play-store-listing.md`, the 512 px icon, a 1024×500 feature graphic and 2–8 phone screenshots.
4. **Testing**: personal developer accounts created after Nov 13, 2023 must run a **closed test with at least 12 testers for 14 continuous days** before production. Recruit parents from support groups and add their Gmail addresses to a closed-testing track.
5. Apply for production access, then roll out.

## 5. Later ideas

- **Medication and logging reminders** need notifications. Wrapping with Capacitor (instead of PWABuilder) adds local notifications.
- **iPhone**: the same site installs from Safari (Share → Add to Home Screen). For the App Store, use Capacitor plus an Apple Developer account ($99/year).
- **Family sharing / cloud sync**: only with encryption and legal advice, since it's children's health information.
