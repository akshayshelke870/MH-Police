MH POLICE - GENERAL KNOWLEDGE

FILES:
- index.html
- style.css
- app.js
- database-rules.json

INSTALL:
1. Extract this ZIP.
2. In Acode, replace the existing three files with these files.
3. Upload/commit all three files to the same GitHub Pages repository folder.
4. Open the live website and test Admin login first.

IMPORTANT FIREBASE NOTES:
- The supplied Admin UID is used in database-rules.json.
- Open Firebase Realtime Database > Rules, replace the rules with the contents of database-rules.json, then Publish.
- These rules are a DEVELOPMENT/TEST baseline, not production-grade anti-cheat security. Users can still modify their own token and leaderboard data through a modified client. Before public launch, move scoring and admin actions to trusted Cloud Functions/Backend with Firebase custom claims/App Check.
- Keep Firebase Authentication enabled for Email/Password. Phone login in this site is implemented as a phone-number-derived alias email (10digit@mhpolice.app), not Firebase Phone OTP.
- Admin profile should exist at users/uoFuRCL8FiU7yxRIWla543bKZUM2 with phone 7020104248.
