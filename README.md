# Dispatch Board — Delivery Tracker (Live, Shared)

Ek website jisme aap deliveries ka record maintain karte ho — kaun deliver hua, kiska appointment miss hua, kaun pending hai. Ab ye **real-time shared** hai: koi bhi entry add/edit/delete kare, **sabki screen turant (automatically) update ho jaati hai** — chahe wo alag device ya alag jagah se dekh raha ho.

Isko live rakhne ke 2 hisse hain:
1. **Firebase** (Google ka free database) — jahan asli data store hota hai aur sabko live sync karta hai
2. **GitHub Pages** — jahan website ka link hosted hota hai

Dono free hain (chhoti team ke liye). Neeche dono ke steps hain — pehle Firebase, phir GitHub Pages.

---

## Part 1 — Firebase set up karna (5 minute)

1. **firebase.google.com** par jao → apne Google account se sign in karo.
2. **"Go to console"** → **"Add project" / "Create a project"** par click karo.
3. Project ka naam do (jaise `delivery-dashboard`) → Continue → Google Analytics ka toggle **OFF** kar sakte ho (zaroori nahi) → **Create project**.
4. Project banne ke baad, left sidebar mein **Build → Firestore Database** par jao.
5. **"Create database"** click karo → location select karo (jo aapke paas hai, jaise `asia-south1` Mumbai) → **Start in test mode** select karo → **Enable**.
   - ⚠️ "Test mode" 30 din ke liye open rakhta hai (koi bhi read/write kar sakta hai). Team ke andar use karne ke liye ye theek hai, lekin agar security tight karni ho to niche "Security" section dekho.
6. Ab left sidebar mein **Project settings** (gear icon, top-left) → neeche scroll karo **"Your apps"** tak → web icon `</>` par click karo.
7. App ka nickname do (jaise `dashboard-web`) → **Register app**.
8. Aapko ek code block dikhega jisme `firebaseConfig = {...}` hai. Ye poora object copy kar lo — kuch aisa dikhega:
   ```js
   const firebaseConfig = {
     apiKey: "AIzaSyD...",
     authDomain: "delivery-dashboard-xxxxx.firebaseapp.com",
     projectId: "delivery-dashboard-xxxxx",
     storageBucket: "delivery-dashboard-xxxxx.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456789:web:abcdef123456"
   };
   ```
9. Is folder ki **`index.html`** file kisi text editor (Notepad, VS Code) mein kholo. Usme dhundo:
   ```js
   const firebaseConfig = {
     apiKey: "PASTE_YOUR_API_KEY_HERE",
     ...
   };
   ```
   Isko apne copy kiye hue asli values se replace kar do, file save kar do.

---

## Part 1.5 — Password protection on karna (login)

Website ab bina login khulegi hi nahi. Jitne bhi log dashboard use karenge, unke liye ek email + password banana hoga:

1. Firebase Console mein left sidebar → **Build → Authentication** par jao.
2. **"Get started"** click karo.
3. Sign-in method list mein **Email/Password** par click karo → toggle **Enable** karo → **Save**.
4. Ab **Users** tab par jao → **"Add user"** click karo.
5. Har team member ke liye ek email aur password type karo (jaise `warehouse1@yourcompany.com` / koi bhi strong password) → **Add user**.
   - Jitne log login kar sakte ho utne users add kar do. Ye password aap khud decide karte ho, koi email verification nahi jaata.
6. Yahi email+password aap team ko de do — wahi dashboard ke login screen par daalenge.

Naya user add/remove karna ho (kisi ka access hataana ho), yahi **Authentication → Users** tab se kabhi bhi kar sakte ho.

---

## Part 2 — GitHub Pages par live karna (5 minute)

1. **github.com** par login karo → top-right `+` → **New repository**.
2. Naam do (jaise `delivery-dashboard`) → **Create repository**.
3. Repo ke andar **"uploading an existing file"** link par click karo → is folder ki updated `index.html` (jisme aapne Firebase config daal di hai) drag-drop karo → **Commit changes**.
4. **Settings** tab kholo → left sidebar mein **Pages**.
5. "Source" mein **Deploy from a branch** select karo → Branch: **main**, folder: **/(root)** → **Save**.
6. 1–2 minute wait karo, phir yahi Pages screen refresh karo. Ek link milega:
   ```
   https://<aapka-username>.github.io/delivery-dashboard/
   ```

Ye link jisko bhi bhejoge, wo isi live shared data ko dekh sakega — koi bhi entry add karega to turant sabki screen par dikhega (koi refresh bhi nahi karna padega).

Topbar mein ek chhota indicator hai — hara dot dikhega "Live — syncing to everyone" jab connection sahi ho.

---

## Security (Firestore rules — recommended)

Ab login lag chuka hai, lekin database ("test mode") abhi bhi bina login ke bhi khula ho sakta hai agar koi seedha config le kar access kare. Isko lock karne ke liye:

1. Firebase Console → **Firestore Database → Rules** tab.
2. Jo bhi rule likha hai usko ye se replace karo:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /deliveries/{docId} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```
3. **Publish** dabao.

Ab sirf wahi log data padh/likh sakte hain jo login kiye hue hain (Authentication tab mein jinke email/password bane hain).

---

## Features

- **Login screen** — email/password ke bina dashboard khulta hi nahi
- Naya delivery entry add karna (AWB no., customer, mobile, address, date, time slot, delivery boy, status)
- Status dropdown: Pending, Out for Delivery, Delivered, **Appointment Missed**, Rescheduled, Cancelled, Returned
- "Appointment Missed" select karte hi reason aur next attempt date field khud khulte hain
- Top par live stats: Total, Delivered, Pending, Appointment Missed, Rescheduled, Success Rate %
- Status filter chips + search box (AWB/naam/mobile se)
- Kisi bhi entry ko edit ya delete karna — **sabko turant dikhega**
- Poora data CSV mein export karna (backup ke liye)

## Agar Firebase config nahi daala

Agar aap `firebaseConfig` bharna bhool jaate ho, website tab bhi kaam karegi lekin sirf **local mode** mein (sirf usi browser mein data save hoga, sabko share nahi hoga) — topbar par amber dot aur "Local only" dikhega.
