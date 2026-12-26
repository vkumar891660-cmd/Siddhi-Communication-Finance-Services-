# Firebase live sync setup

The app encrypts its complete data vault in the browser before writing it to Firestore. Firebase Authentication accounts isolate each user's documents; the Firestore rules deny access to unauthenticated users and to other users' data.

## One-time Firebase Console setup

1. In **Authentication → Sign-in method**, enable **Email/Password**.
2. In **Firestore Database**, create the database. Do not use open/test-mode rules for production.
3. In **Authentication → Settings → Authorized domains**, add the hostname serving the app (for GitHub Pages, `vkumar891660-cmd.github.io`).
4. Publish the rules in `firestore.rules`. From a machine with Firebase CLI access, run:

   ```sh
   firebase login
   firebase deploy --only firestore:rules
   ```

5. Restrict the Firebase Web API key's HTTP referrers to the app's GitHub Pages hostname in Google Cloud Console. The Web config in `firebase-config.js` is public client configuration, not an admin credential; never add a service-account key to this repository.

## Using the app

Open the deployed HTTPS app on each device and use the same email and password. New sign-ins create a Firebase Authentication account; existing local-only app accounts are linked when their email and password are verified on that device. The app syncs encrypted changes automatically. **Settings → Cloud sync** shows the sync status and provides manual sync actions.

If Firebase reports `permission-denied`, deploy the rules above. If it reports `failed-precondition`, create the Firestore database in the Firebase Console. For `auth/unauthorized-domain`, add `vkumar891660-cmd.github.io` under Authentication → Settings → Authorized domains. For API-key or app-authorization errors, verify the web app configuration and API-key HTTP-referrer restrictions. The sign-in screen now includes the Firebase error code to distinguish these setup issues.
