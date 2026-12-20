# Team Tasks: Firebase setup (no login screen)

## A. Create the Firebase project
1. console.firebase.google.com > **Create a project** (any name, Analytics off).
2. **Build > Authentication > Get started > Sign-in method > Anonymous > Enable > Save.**
   (Nobody sees a login. This only lets the app talk to the database.)
3. **Build > Firestore Database > Create database**, a location near you, **production mode**.
4. Firestore > **Rules** tab: replace everything with `firestore.rules`, click **Publish**.

## B. Connect the app
Project settings (gear) > **Your apps** > web icon `</>` > register app. Copy the `firebaseConfig` values over the PASTE values at the top of `index.html`.

## C. Put it online
On a computer with Node.js, in the folder with `index.html`:
```
npm install -g firebase-tools
firebase login
firebase init hosting     (public directory: . ; single-page app: No; do not overwrite index.html)
firebase deploy
```
It prints your address, e.g. https://YOUR-PROJECT.web.app

## D. Send each person their own link
Plain address = anyone can view all tabs, nobody can edit.
Each person's link opens their own tab with editing on; the phone remembers it after the first open.

| Person | Link (add to your address) |
|---|---|
| Director General | /?k=9kxjgl3h |
| Director | /?k=w4c7x7j3 |
| Senior Assistant Secretary | /?k=77dgd3df |
| Assistant Secretary | /?k=l5nb6qgn |
| Intern | /?k=6qai5bfj |

Example: https://YOUR-PROJECT.web.app/?k=9kxjgl3h

## E. Install it as an app on each phone
Open the personal link first, then:
- **Android (Chrome):** menu (three dots) > **Install app** or **Add to Home screen**.
- **iPhone (Safari only):** Share button > **Add to Home Screen** > Add.
The Team Tasks icon appears on the home screen and opens full-screen. Tasks need internet to load and save.

## Important: how secure is this?
Without a login, the app itself only shows edit controls on the tab matching your personal link. It does NOT stop someone with technical skill from writing into another tab, and anyone who gets a personal link can act as that person. Keep links private. If a link leaks, change that key in `index.html` (KEYS) and redeploy. For firm enforcement, use the login version.
