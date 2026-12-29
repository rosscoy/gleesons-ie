# Gleesons of Booterstown: website

Pitch build for Gleesons (pub, restaurant and rooms in Booterstown, Dublin).
Preview: https://gleesons-ie.vercel.app. Not yet approved by the client, so
brand, photos and integrations are still placeholders.

## Stack

- **React 19 + Vite**: `npm run dev`, `npm run build`, `npm run lint`
- **Tailwind CSS v3**: config in `tailwind.config.js`
- **React Router**: routes in `src/App.jsx`
- **Firebase** (project config in `src/firebase/config.js`):
  - **Auth**: staff sign in at `/admin/login` (`src/contexts/AuthContext.jsx`,
    `src/components/ProtectedRoute.jsx`)
  - **Firestore**: menus, events, reviews, gallery, rooms and site settings.
    Public read, signed-in write (`firestore.rules`)
  - **Storage**: uploaded images (`storage.rules`)

## Pages

Public: Home, Sleep (rooms + room detail), Eat & Drink (menus, food corner,
drink, book a table), Gallery, Events, About, Vouchers, Reviews, Contact,
Privacy policy, 404.

Staff admin (`/admin`): menus, events, reviews, gallery, rooms and settings,
so Gleesons can update the site without a developer.

## Environment variables

Copy `.env.example` to `.env.local`:

- `VITE_FIREBASE_*`: Firebase web config
- `VITE_RESDIARY_WIDGET_URL`: table booking widget (needs Gleesons' ResDiary venue)
- `VITE_NETAFFINITY_BOOKING_URL`, `VITE_NETAFFINITY_VOUCHER_URL`: room booking
  and gift voucher portals
- `VITE_GOOGLE_MAPS_EMBED_URL`: contact page map

Set the same values in the Vercel project settings.

## Still placeholder (waiting on the client)

- Contact form posts to a dummy Formspree ID (`src/components/ContactForm.jsx`)
- Newsletter signup has no provider yet (`src/components/NewsletterSignup.jsx`)
- ResDiary, Net Affinity and Maps values are empty
- Photos show "coming soon" until real ones arrive
- Brand colours, fonts and logo

## Deploy

Vercel, from `master`. `vercel.json` rewrites all paths to `index.html` for
client-side routing. Firestore/Storage rules: `firebase deploy --only firestore:rules,storage`.
