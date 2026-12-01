Sp!eck Tournament — Firebase-connected starter (free-tier setup)

WHAT THIS VERSION DOES
- Email/password sign-up and login with Firebase Authentication
- Shared tournament list in Cloud Firestore
- Free tournament registration saved centrally per player
- Duplicate-registration prevention and capacity check in a transaction
- Admin-only tournament creation and registration list
- Admin role is granted manually in Firestore Console
- Android-installable PWA files

IMPORTANT
This is still a web app that can be installed on Android from Chrome. It is not a signed APK/AAB.
Paid tournaments are displayed, but paid registration is intentionally disabled. Do not accept entry fees until you add a trusted payment provider, clear terms/refund policy, and the required legal checks. The public leaderboard only shows points if an admin workflow populates points; the starter admin screen does not yet include score editing.

SETUP (phone or computer)
1. Open https://console.firebase.google.com/ and create a Firebase project (Spark/free plan).
2. In Project settings > Your apps, add a Web app. Copy the Firebase config object.
3. Edit firebase-config.js and replace all placeholder values. Do not paste service-account/private keys here. Firebase web config is intended for client apps; Firestore rules protect the data.
4. Firebase Console > Authentication > Get started > Sign-in method > enable Email/Password.
5. Firestore Database > Create database. Start in production mode.
6. Open the Rules tab and paste firestore.rules from this folder. Publish.
7. In Firestore Data, create a collection named `admins`. Add a document whose document ID is your Firebase Authentication user UID. Add field `enabled` (boolean) = true. Create your account in the app first, then copy its UID from Authentication > Users. Never make the admins collection writable by app users.
8. Host this folder on a free HTTPS static host (GitHub Pages / Netlify / Firebase Hosting). Upload index.html, firebase-config.js, manifest.json and sw.js together.
9. Open the HTTPS URL in Chrome on Android > menu > Install app / Add to Home screen.

ADMIN ACCESS
- Create a normal account in the app.
- Firebase Console > Authentication > Users > copy your user's UID.
- Firestore > admins > Start collection/document ID = that UID > field enabled, type boolean, value true.
- Log out and back in, then open Admin.

SECURITY NOTES
- Do not share your Firebase password.
- Do not put service account JSON or private server keys in this folder.
- Review Firestore usage and billing settings; stay on the Spark/free plan if you need free usage, and set budget/usage alerts where available.
- Rules prevent ordinary users from creating tournaments or reading other players' registrations.
- For a production-grade tournament app, move capacity/registration validation to a trusted Cloud Function/server to prevent abuse; add rate limits, admin score controls, room credentials with restricted release timing, privacy notice and support contact.
- Free Fire / Garena is a third-party game. This app is an independent community tournament tool and is not affiliated with Garena.
