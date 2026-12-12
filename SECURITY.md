# Security notes

## Exposed Firebase API key

A Firebase web API key was committed in `src/firebase.js` and remains in git
history. Removing it from the current code does not revoke it, so treat it as
compromised:

1. In Google Cloud Console -> APIs & Services -> Credentials, delete or rotate
   the old key.
2. Restrict the replacement key to the Firebase APIs you use and to your web
   origins (HTTP referrer restrictions).
3. Review Firebase Security Rules for Firestore, Realtime Database and Storage.
   A Firebase web API key is public by design; the rules are the real boundary.

## Local setup

Copy `.env.example` to `.env.local` and set `VITE_FIREBASE_API_KEY`. Vite injects
it at build time via `import.meta.env.VITE_FIREBASE_API_KEY`. Set the same
variable in your hosting/build environment. `.env*` files are gitignored.
