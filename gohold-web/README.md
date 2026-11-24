# Go Hold 'em — setup (about 15 minutes, all free)

## Part A — Firebase (the database)
1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Create a project** (or "Add project"). Name it `go-hold-em`. Turn Google Analytics OFF. Click Create.
3. Left menu → **Build → Authentication** → **Get started** → **Sign-in method** tab → **Anonymous** → turn on **Enable** → **Save**.
4. Left menu → **Build → Firestore Database** → **Create database** → pick the closest location → choose **Production mode** → **Create**.
5. In Firestore, open the **Rules** tab. Delete everything there, paste the full contents of `firestore.rules` from this folder, click **Publish**.
6. Click the gear icon (top left) → **Project settings**. Scroll to **Your apps** → click the web icon `</>`. Nickname: `go-hold-em`. Leave "Firebase Hosting" unticked. Click **Register app**.
7. You'll see a block of code containing `firebaseConfig = { apiKey: "...", ... }`. Copy the values.
8. Open `firebase-config.js` in this folder with any text editor (Notepad / TextEdit). Replace each `PASTE_...` value with your real one. Save.

## Part B — Netlify (the website)
1. Go to https://app.netlify.com/drop and create a free account if asked.
2. Drag this whole folder (the one containing index.html) onto the page.
3. You get a link like `https://something-random.netlify.app`. That's your game. (Site settings → Change site name to pick a nicer name.)
4. Back in Firebase → Authentication → **Settings → Authorized domains** → **Add domain** → paste your netlify address (without https://).

## Part C — Test
Open the link on two devices (or a phone + a computer). Pick a name on each. On one, create an Online/Private table; on the other, it should appear in the list, or join with the code.

## Install on a phone
iPhone: Safari → Share → Add to Home Screen. Android: Chrome menu → Install app.

## Updating the game later
Replace the files in this folder, then in Netlify → Deploys, drag the folder onto the "drag and drop" area again.

## Notes
- Players are anonymous: chips and progress live under a per-browser sign-in. Clearing browser data or switching browsers starts a fresh profile. Adding Google sign-in later fixes that.
- Chips are play-money only; there is no cash-out of any kind.
