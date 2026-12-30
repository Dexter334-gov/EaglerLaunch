# Firebase setup

1. In console.firebase.google.com, create a project and add a **Web app**. Copy `apiKey`, `authDomain`, `projectId` and `appId` into `firebaseConfig` near the bottom of `index.html`. These values are public; the rules protect the data.
2. **Authentication > Sign-in method:** enable **Email/Password** and **Google**.
3. **Firestore Database:** create a database in production mode.
4. Install the CLI and pick your project (run these in this folder):

       npm install -g firebase-tools
       firebase login
       firebase use --add

5. Create a second site for the game and name both targets (site names must be globally unique):

       firebase hosting:sites:create YOUR-PROJECT-game
       firebase target:apply hosting app YOUR-PROJECT
       firebase target:apply hosting player YOUR-PROJECT-game

6. Set `PLAYER_URL` in `index.html` to `https://YOUR-PROJECT-game.web.app/`, and `LAUNCHER` in `player/player.html` to `https://YOUR-PROJECT.web.app`.
7. Run `firebase deploy`. To publish only the rules, paste `firestore.rules` into Firestore > Rules.

For local testing use `npx serve .` and open `localhost` (not a file:// path), with `PLAYER_URL` left empty. Only test with a client file you trust.

## Why the second site matters
The game file comes from someone else's GitHub repo. With `PLAYER_URL` empty it runs on the same origin as the launcher, so it could read a signed-in player's session or act as them. The second site keeps it apart. Side effects: worlds saved under the old setup don't carry over (export them first), and "Open in new tab" is hidden.

## Also worth doing
- Use only the `YOUR-PROJECT.web.app` address for the launcher, since `LAUNCHER` allows one origin.
- On a custom domain, add it under Authentication > Settings > Authorized domains and update `LAUNCHER`.
- Turn on **App Check** to cut down bot sign-ups. The 3 second limit is per account.
- Moderate by deleting messages or disabling users in the console. Display names are not unique.
- Old messages keep the name and picture they were sent with.
- Picture URLs load from third-party hosts, which can see viewers' IP addresses.
- `index.html` still loads Puter's `runtime.js`. If you host outside Puter and don't need it, remove that line.
