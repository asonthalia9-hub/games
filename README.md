# Pidge Games (installable two-player games)

Static website. Games: Wavelength, Bao, Backgammon (no room needed: pass and play, or send moves as links). No server, no accounts. The two devices connect directly through
PeerJS (free public broker) using a 5-letter room code.

## Put it online with GitHub Pages (no git needed)
1. Sign in to your PERSONAL GitHub account and create a new repository, e.g. `pit-wall-duel` (public).
2. Click "Add file" > "Upload files" and drag in: `index.html`, `manifest.webmanifest`,
   `sw.js`, `icon-192.png`, `icon-512.png`. Commit.
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After about a minute the site is at `https://<your-username>.github.io/pit-wall-duel/`.

(`make-icons.ps1` and this README don't need to be uploaded.)

## Install it as an app
- iPhone/iPad (Safari): Share > Add to Home Screen.
- Android (Chrome): menu > Install app.
- Laptop (Chrome/Edge): install icon at the right of the address bar.

## Play
- Device 1: tap "I'm the host", note the room code.
- Device 2: enter the code, tap Join.
- Standings are stored on each device and synced from the host when you connect.

## Notes
- Needs internet (room codes go through the PeerJS broker; moves go device to device).
- Some corporate networks block WebRTC; use personal devices on home Wi-Fi or mobile data.
- If the host closes the app the game pauses; reopening resumes with the same code.

## Backgammon online sync (Firebase, free)
1. console.firebase.google.com > Add project > Build > Realtime Database > Create database.
2. Rules tab, paste and publish: `{"rules":{"bg":{"$id":{".read":true,".write":true}}}}`
3. Copy the database URL (ends in `firebaseio.com` or `firebasedatabase.app`) and set it as `FB_DEFAULT` in `index.html`
   (or paste it once in the app under Backgammon > Play online).
4. One player taps New game and shares the 8-character code; the other taps Join with code.
Games are kept under unguessable codes; anyone with a code can read that game.
