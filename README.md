# Alex & Sheryl — under the same sky 🌙

A private starry-night page for sending notes across the distance. Blue for Alex 💙,
pink for Sheryl 💗. Unlimited notes, timestamps, photos, and link embeds (YouTube /
Spotify / any URL). Works on phone and desktop.

Only **alexton232@gmail.com** and **khsheryl@gmail.com** can sign in and see notes.
Anyone else gets a polite "why are u being nosy 👀". You sign in once with Google and
stay signed in — no logging in again after closing the browser.

Right now the page is in **PREVIEW mode** (looks complete, but no real login/saving).
Do the steps below to make it real. ~10 minutes, no credit card.

---

## Step 1 — Put it on GitHub Pages
1. Sign in at github.com and create a new repository (e.g. `our-notes`).
2. Upload `index.html` ("Add file → Upload files").
3. Repo **Settings → Pages** → Source = **Deploy from a branch**, branch = **main**,
   folder = **/ (root)**. Save.
4. After ~1 minute your site is live at:
   `https://YOUR-USERNAME.github.io/our-notes/`
   Write this URL down — you'll need it in Step 2.

## Step 2 — Create a Firebase project
1. Go to https://console.firebase.google.com → **Add project** (Analytics optional).
2. Click the **`</>`** web icon to "Add app". Nickname it, register, and copy the
   `firebaseConfig` values into the top of `index.html`, replacing the `PASTE_YOUR_...`
   placeholders. Re-upload `index.html` afterward.

## Step 3 — Turn on Google login
1. In Firebase: **Build → Authentication → Get started**.
2. **Sign-in method** tab → enable **Google** → set a support email → Save.
3. **Settings → Authorized domains → Add domain** and add your GitHub Pages domain:
   `YOUR-USERNAME.github.io`  ← *required, or login will silently fail on the live site.*

## Step 4 — Create the database
1. **Build → Firestore Database → Create database** → pick a location →
   start in production mode (the rules below lock it down) → enable.

## Step 5 — Lock it to just the two of you (important)
In **Firestore → Rules**, paste this exactly and **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isUs() {
      return request.auth != null &&
        request.auth.token.email in ['alexton232@gmail.com', 'khsheryl@gmail.com'];
    }
    function myRole() {
      return request.auth.token.email == 'alexton232@gmail.com' ? 'alex' : 'sheryl';
    }

    match /notes/{id} {
      allow read, delete: if isUs();
      // each of you can only post notes labelled as yourself
      allow create: if isUs() && request.resource.data.who == myRole();
    }
  }
}
```

This is the part that truly enforces "only us two can read these, and Alex can't post
as Sheryl or vice-versa" — it's checked on Google's servers, not just in the page.

Re-upload `index.html` one last time if you edited it. Done — open your Pages URL,
sign in with Google, and you're in. 🌙

---

## How it behaves
- **Sign in once** with Google; you stay signed in even after closing the browser.
  Tap **sign out** in the header if you ever want to.
- Your identity comes from your login, so the page always knows who's writing —
  Alex's notes are blue, Sheryl's are pink. Neither of you can post as the other.
- Type a note, tap 🖼️ for photos (auto-shrunk to stay light) or 🔗 to paste a link,
  then **Send ✦**. Newest notes first; filter by person up top; tap a photo to enlarge;
  **delete** removes a note.
- Wrong email tries to enter → "why are u being nosy 👀".

## Notes
- Photos live inside each note (compressed). A handful per note is fine; if you ever see
  a "too large" message, send fewer/smaller photos in that one note.
- The free Firebase tier is far more than two people will ever use.
- If you'd rather use a custom domain (like ourlittlesky.com), add it under both GitHub
  Pages and Firebase Authorized domains — happy to walk you through it.
