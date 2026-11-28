# Perfectly Messy — official companion website

Dependency-free static website. No Vercel, database, account login or build command required. Original Season 1 character artwork and episode covers included. Open `index.html` locally, or use any static HTTP server.

## GitHub Pages
1. Create a **new** repository named `perfectly-messy`. Use a public repository if relying on free GitHub Pages. Check that no confidential future scripts or spoiler-sensitive artwork are committed.
2. Upload the contents of this directory to its main branch (index.html must be at the repository root). Do not upload the ZIP itself.
3. In Settings > Pages, select Deploy from a branch, main, / (root), then Save. Check the Pages deployment and visit the URL displayed by GitHub.
4. Only after the site is verified live, create a shortened URL with your chosen shortener or configure a custom domain.

## Editorial configuration
Instagram is configured as https://www.instagram.com/perfectlymessyseries/. Set the YouTube URL in `content.js` when the channel exists. Episode-level `instagram` and `youtube` URLs may be added to episode objects when known. Use genuine URLs only. No per-release status editing required. Episode data includes reviewed first-ten cover art, recaps for episodes 1–10, and teasers for 11–12. Episodes 13–40 have schedule slots but no public story details; extend content as production and audience response warrant.

## Release behavior and limitations
Premiere: 2026-11-30 at 21:00 Asia/Kolkata. Monday, Wednesday, Friday at 21:00 IST. All 40 scheduled timestamps derive from the premiere; the finale is 2027-03-01. A countdown runs every second; when a scheduled timestamp passes, the latest and previous episode, library, story and character updates refresh automatically. Calendar export uses UTC timestamps. This does not verify that Instagram/YouTube have published; site uses scheduled-release language and shows only actual configured links.

GitHub Pages is static and the release engine uses the visitor's device clock. Display gating is not access control: a technically curious visitor can inspect public JS or asset files. Do not commit confidential future story information, unreleased videos or sensitive artwork. The included first-ten covers and short recaps are intended for normal chronological display, but would be inspectable if deployed publicly in one batch. For strict spoiler security, maintain embargoed materials outside the public repository and publish them with an authenticated scheduled build or protected server. GitHub Pages alone cannot enforce server-side access checks.

No user tracking or external dependencies are used. Replace relative OG image URL with the confirmed absolute public URL for reliable social preview crawlers after deployment.


Trailer launch: 2026-11-29 21:00 IST. Upload the corrected trailer as `assets/trailer.mp4` and its poster as `assets/trailer-cover.webp`. Before launch the player is hidden; after launch the player loads only on demand. The public repository is not an embargo; media uploaded in advance can be accessed directly. Instagram profile remains a fallback. 
