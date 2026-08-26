# Security notes

## The database was open to the internet

`config/firestore.rules` contained:

    // TEMPORARY: Allow all access for debugging admin system
    match /{document=**} {
      allow read, write: if true;
    }

Firestore rules are the only thing between a Firebase project and the public:
the Web API key ships in the browser bundle by design, so anyone who loaded
the site could read and write every document — orders, customers, users and
the `admins` roster included — and could also delete the entire database.

The rule has been replaced with per-restaurant ownership. **This repository
change fixes nothing on its own.** The live project keeps serving whatever was
last deployed, so the fix only takes effect after:

    cd config && firebase deploy --only firestore:rules,storage

Check the Firebase console first to see what is currently live, and treat any
data in that project as having been publicly exposed for as long as the open
rule was deployed.

## How the new rules decide ownership

- `restaurants/{id}` carries `ownerId`. Documents in `orders`, `recipes`,
  `ingredients`, `purchases`, `inventory_transactions` and `analytics` carry
  `restaurantId`, and are reachable only by that restaurant's owner.
- The app computes `restaurantId = currentRestaurant?.id || user.uid`, so a
  restaurant whose id equals the owner's uid is accepted directly, without a
  second document read.
- Restaurants and their subcollections stay **publicly readable** — the
  customer-facing QR menu renders from them for diners who are not signed in.
- `orders` allows anonymous `create` for the same reason (a diner at a table
  places an order without an account) but never anonymous read.

## Admin access uses a custom claim

`src/lib/adminManagement.ts` finds admins by querying `admins` for a matching
`email`. Security rules cannot run a query, and the documents have arbitrary
ids, so the collection cannot be used as an authorisation source. Admin is
therefore a custom claim, set once per admin with the Admin SDK:

    admin.auth().setCustomUserClaims(uid, { admin: true })

Until that claim is set for at least one account, nothing in the app has admin
rights. Set it before deploying the rules.

## Verify before deploying

These rules were written from reading the code, not from running the app.
Exercise them against the emulator first:

    firebase emulators:start --only firestore

## API keys

`NEXT_PUBLIC_FIREBASE_*` values are public client identifiers, not secrets.
They are protected by the rules above and by HTTP-referrer restrictions on the
key in the Google Cloud console, not by keeping them out of git.
