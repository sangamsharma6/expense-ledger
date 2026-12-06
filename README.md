# Daily Expense Ledger

A personal expense tracker for GitHub Pages, with Google sign-in and Firebase Firestore storage.

## Setup
1. Create a Firebase project. Enable Authentication > Google, and create a Firestore database.
2. Paste your web app config into `config.js`.
3. In Firestore > Rules, paste the contents of `firestore.rules` and publish.
4. In Authentication > Settings > Authorized domains, add `<your-username>.github.io`.
5. Push this folder to a public GitHub repo and turn on Pages (Settings > Pages > Deploy from branch `main`, folder `/`).

Data lives at `users/{uid}/tx/{id}` and `users/{uid}/meta/settings`.
