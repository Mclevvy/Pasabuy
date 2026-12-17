# Firestore rules — path assumptions

Deploy: `firebase deploy --only firestore:rules --project pasabuy-fe4e9` (project id from `src/firebase.js`). Validate locally with `firebase firestore:rules:validate firestore.rules` or the console Rules Playground before deploying.

- Default deny: every path not listed below is denied.
- `users/{userId}` — read: any signed-in user (app lists `users` and reads other profiles for names/avatars); create/update: owner only; delete: denied. No role/admin field exists in the app.
- `users/{userId}/requests/{requestId}` — read: any signed-in user (pasabuyers scan `users/*/requests`); create/delete: owner only; update: owner, or an accepting/assigned pasabuyer limited to `pasabuyerFields()` (status/acceptedBy/timestamps/cancel/deliver).
- `requests/{requestId}` — read: any signed-in user (unfiltered `onSnapshot(collection(db, "requests"))`); create: signed-in pasabuyer with `acceptedBy == auth.uid` and `status == 'accepted'`; update: requester (`resource.data.userId == auth.uid`) or assigned pasabuyer limited to `pasabuyerFields()`; delete: denied.
- `chats/{chatId}` — read: any signed-in user, because `Chat.jsx` listens to the whole `chats` collection and filters client-side (privacy weakness kept to avoid breaking the app; fix client to query `where("participants", "array-contains", uid)` then tighten read); create/update: participants only, participants array immutable; delete: denied.
- `userLocations/{userId}` — read/write: owner only (app only writes own location; nobody reads it).
- Not changed/out of scope: `profile-pictures/{userId}/{file}` in Firebase Storage has no committed `storage.rules`; configure Storage rules separately. The old `createUserProfile` local helper in `src/pages/Request.jsx` does not spread arbitrary data and was left alone.
