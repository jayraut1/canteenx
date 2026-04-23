# 🍽️ CanteenX — Complete Setup Guide

## Project Structure
```
canteen-app/
├── index.html              # Login / Register page
├── manifest.json           # PWA manifest
├── sw.js                   # Service Worker (offline support)
├── firestore.rules         # Firestore security rules
├── pages/
│   ├── menu.html           # Customer menu browsing
│   ├── orders.html         # Order tracking + checkout
│   ├── history.html        # Past orders
│   ├── profile.html        # User profile settings
│   ├── staff.html          # Staff kitchen dashboard
│   └── admin.html          # Admin control panel
├── css/
│   ├── style.css           # Global design system
│   ├── menu.css            # Menu page styles
│   ├── orders.css          # Orders/tracking styles
│   ├── staff.css           # Staff dashboard styles
│   └── admin.css           # Admin dashboard styles
├── js/
│   ├── firebase-config.js  # ⚠️ ADD YOUR CONFIG HERE
│   ├── auth.js             # Authentication logic
│   ├── menu.js             # Menu browsing
│   ├── cart.js             # Cart management
│   ├── orders.js           # Order placement + tracking
│   ├── history.js          # Order history
│   ├── profile.js          # Profile management
│   ├── staff.js            # Staff order management
│   ├── admin.js            # Admin full control
│   └── pwa.js              # PWA install prompt
└── assets/
    ├── icon-192.png        # App icon (create this)
    └── icon-512.png        # App icon large (create this)
```

---

## ✅ Step 1 — Create Firebase Project

1. Go to [https://console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Add project"**
3. Name it: `CanteenX`
4. Disable Google Analytics (optional)
5. Click **Create Project**

---

## ✅ Step 2 — Enable Authentication

1. In Firebase Console → **Authentication** → **Get Started**
2. Click **Sign-in method** tab
3. Enable **Email/Password** → Save
4. Enable **Google** → Enter support email → Save

---

## ✅ Step 3 — Create Firestore Database

1. In Firebase Console → **Firestore Database** → **Create database**
2. Choose **Start in production mode**
3. Select a region (e.g., `asia-south1` for India)
4. Click **Enable**

### Apply Security Rules:
1. Go to **Firestore** → **Rules** tab
2. Replace all content with contents of `firestore.rules`
3. Click **Publish**

---

## ✅ Step 4 — Get Firebase Config

1. Go to **Project Settings** (⚙️ icon) → **General** tab
2. Scroll down to **Your apps**
3. Click **Add app** → Web app (`</>`)
4. Name it `CanteenX Web`
5. Copy the `firebaseConfig` object

---

## ✅ Step 5 — Add Config to App

Open `js/firebase-config.js` and replace the placeholder:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",           // YOUR actual key
  authDomain: "canteenx-xxx.firebaseapp.com",
  projectId: "canteenx-xxx",
  storageBucket: "canteenx-xxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};
```

---

## ✅ Step 6 — Create App Icons

You need two PNG icons for the PWA:
- `assets/icon-192.png` (192×192 px)
- `assets/icon-512.png` (512×512 px)

**Quick option:** Use a free tool like [favicon.io](https://favicon.io) or [realfavicongenerator.net](https://realfavicongenerator.net) to generate from emoji or text.

---

## ✅ Step 7 — Deploy the App

### Option A — Firebase Hosting (Recommended, Free)

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Initialize hosting in your project folder
firebase init hosting

# When prompted:
# - Select your project: canteenx-xxx
# - Public directory: . (dot = current folder)
# - Single-page app: No
# - Overwrite index.html: No

# Deploy!
firebase deploy --only hosting
```

Your app will be live at: `https://canteenx-xxx.web.app`

### Option B — Netlify (Drag & Drop)
1. Go to [netlify.com](https://netlify.com) → Sign up free
2. Drag & drop your entire `canteen-app` folder
3. Done! Get a live URL instantly.

### Option C — GitHub Pages
1. Push to GitHub repo
2. Settings → Pages → Source: main branch
3. App live at `https://yourusername.github.io/canteen-app`

---

## ✅ Step 8 — Set Up First Admin User

After deploying, create your account normally via the app, then:

1. Firebase Console → **Firestore** → `users` collection
2. Find your user document (by email)
3. Click the document → Edit `role` field
4. Change value from `"customer"` to `"admin"`
5. Save

Now login again — you'll be redirected to the Admin dashboard!

---

## ✅ Step 9 — Add Menu Items

1. Login as Admin → go to Admin Dashboard
2. Click **Menu Items** → **+ Add Item**
3. Fill in name, price, category, description, image URL
4. Save!

**Free food image sources:**
- [Unsplash](https://unsplash.com) — search food items
- [Pexels](https://pexels.com) — free photos
- Right-click any image → Copy image address → paste as image URL

---

## ✅ Step 10 — Set Up Staff Accounts

1. Ask staff members to register via the app
2. Admin → **Users panel** → find the staff member
3. Click **"Make Staff"** button
4. They can now access `pages/staff.html` directly

---

## 📱 PWA — Install on Mobile

### Android:
1. Open app in Chrome
2. Tap the **"Install"** banner that appears
3. OR: Tap browser menu (⋮) → "Add to Home Screen"

### iOS (iPhone/iPad):
1. Open in Safari
2. Tap Share button (📤)
3. Tap "Add to Home Screen"
4. Tap "Add"

---

## 🔒 Security Notes

- Firebase config keys in client-side code are **safe** — they're designed to be public
- Security is enforced by **Firestore Rules** (Step 3) — make sure you publish them
- Never set Firestore rules to open/test mode in production
- Admin role changes must be done through Firebase Console directly (not the app) for security

---

## 🗂️ Firestore Collections Reference

| Collection | Purpose |
|---|---|
| `users` | User profiles, roles, blocked status |
| `menuItems` | Food items with price, category, availability |
| `orders` | All orders with status, items, timestamps |
| `inventory` | Ingredient stock tracking |
| `coupons` | Discount codes (code = document ID) |
| `reviews` | Star ratings and comments per item |
| `notifications` | Per-user notifications |

---

## 💳 Payment Integration (Optional)

The app currently supports **Cash at Counter** by default.

To enable real UPI/Card payments via **Razorpay**:

1. Create account at [razorpay.com](https://razorpay.com)
2. Get your API key from Dashboard → Settings → API Keys
3. Add Razorpay script to `orders.html`:
```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
```
4. In `orders.js`, replace the `addDoc` call with:
```javascript
const options = {
  key: "rzp_live_YOUR_KEY",
  amount: total * 100,  // in paise
  currency: "INR",
  name: "CanteenX",
  description: `Order #${shortId}`,
  handler: async function(response) {
    // Payment successful — now place order in Firestore
    await addDoc(collection(db, "orders"), { ...orderData, paymentId: response.razorpay_payment_id });
  },
  prefill: { name: currentUser.name, email: currentUser.email }
};
const rzp = new Razorpay(options);
rzp.open();
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---|---|
| Blank page / errors | Open browser DevTools → Console tab → check for Firebase config errors |
| "Permission denied" | Check Firestore Rules are published (Step 3) |
| Google login not working | Add your domain to Firebase Auth → Authorized domains |
| PWA not installing | Must be served over HTTPS (Firebase Hosting handles this) |
| Orders not updating | Check Firestore Rules allow staff to update orders |

---

## 📞 Support

- Firebase Docs: [firebase.google.com/docs](https://firebase.google.com/docs)
- Firebase Console: [console.firebase.google.com](https://console.firebase.google.com)

Happy cooking! 🍽️
