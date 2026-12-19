# BRTA File Tracker

Folder: `public/index.html` (the app), `firestore.rules`, `firebase.json`, `.github/workflows/deploy.yml`.

## One-time Firebase setup
1. Authentication > Sign-in method: enable **Email/Password**.
2. Authentication > Settings > User actions: **turn off "Enable create (sign-up)"** so only users you add can have accounts.
3. Authentication > Users > **Add user** for each person (Gmail + password).
4. Build > **Firestore Database** > Create database (production mode).

## Deploy with GitHub
1. Create a GitHub repository and push this whole folder to the `main` branch.
2. Firebase console > Project settings > Service accounts > **Generate new private key**.
3. GitHub repo > Settings > Secrets and variables > Actions > New secret named `FIREBASE_SERVICE_ACCOUNT`; paste the whole JSON file.
4. Push to `main` (or Actions > Deploy to Firebase > Run workflow). The site goes live at https://brta-file-tracker.web.app

If the deploy says permission denied, give that service account the roles "Firebase Admin" and "Service Usage Consumer" in Google Cloud > IAM.
