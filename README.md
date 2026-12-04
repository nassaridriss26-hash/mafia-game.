<p align="center"><img src="assets/logo.svg" width="160" alt="Mafia logo"></p>

# 🎭 Mafia

An online party game for friends in different places. The app acts as the narrator and runs the night and day phases automatically. No accounts needed: players join with a name and a game code.

## Features
- 4+ players, shared game code
- Roles: Mafia, Doctor, Detective, Villagers
- Automatic narrator, night actions, voting and win detection
- Host "skip waiting" button for AFK players
- Static site (HTML + JS) with Firebase Firestore as the realtime database

## Setup (about 5 minutes)
1. Go to https://console.firebase.google.com and create a project (Analytics not needed).
2. **Build > Firestore Database > Create database.** Choose any location, start in production mode.
3. Open the **Rules** tab, paste the contents of `firestore.rules`, and publish.
4. **Project settings > Your apps > Web (`</>`)**, register an app, and copy the `firebaseConfig` values into `firebase-config.js`.
5. Run it locally: `python -m http.server 8000`, then open http://localhost:8000
6. Deploy: push to GitHub and enable **Settings > Pages** (branch `main`, root folder). Share the Pages link with friends.

## How to play
1. One player creates a game and shares the code.
2. Everyone joins with a name and the code. The host starts the game.
3. **Night:** Mafia pick a victim, the Doctor protects someone, the Detective investigates someone.
4. **Day:** everyone discusses and votes one player out.
5. Town wins when all Mafia are out. Mafia wins when they equal or outnumber the town.

## Project structure
```
index.html           the game (HTML, CSS, JS)
firebase-config.js   your Firebase settings
firestore.rules      database security rules
assets/logo.svg      logo
claude-artifact.html original version that runs only on claude.ai
```

## Known limitations
- The host's browser runs the game logic; if the host leaves, the game pauses.
- Roles live in the database and the rules are open, so a technical player could peek at them or tamper with data. Fine for friends, not for competitive play. Never put anything private in this Firebase project.
- Firebase API keys in web apps are not secret, but the open rules mean anyone with your link can write to `mafia/`. Delete old games occasionally.

## Roadmap
- Discussion timer
- More roles (Jester, Bodyguard)
- Text-to-speech narrator

## License
MIT
