# Califnco WaterCare — Round 1 Technical Assignment

A mobile-first water purifier commerce demo and Vercel-ready web admin built with **React + TypeScript + Vite + Capacitor + Firebase**. The catalog includes 60 generated products across purifiers, dispensers, pumps, filters, spare parts and accessories. Customer, Dealer and Admin demo roles are included.

> Important: this is a working starter/demo, not a claim that third-party services are already connected. Firebase, Razorpay, Meta/Instagram, Email/SMS and push require credentials from your own accounts. Demo mode works without secrets and stores orders in browser localStorage; it is not a substitute for the required live Firestore sync recording.

## Included
- Responsive customer storefront, product search/category filters, product detail zoom modal, cart, checkout and order history.
- Dealer demo role with wholesale prices (22% below retail) and bulk cart ordering.
- Admin dashboard with live Firestore order listener, demo dealer approval queue, service desk placeholder and product seed action.
- Firebase Auth anonymous sign-in and Firestore integration when environment values are configured.
- Razorpay test checkout hook (falls back to demo order placement until a test key is configured).
- OpenStreetMap external map link and editable delivery address.
- Dark mode, responsive mobile layout and 60-item catalog.
- Capacitor Android wrapper configuration.
- n8n daily Instagram workflow template and setup guide.
- Firestore rules starter (must be hardened before production).

## Run locally

1. Install Node.js 20+ and npm.
2. Extract this folder and run:
   ```bash
   npm install
   cp .env.example .env.local
   npm run dev
   ```
3. Open the local Vite URL. Click **Customer**, **Dealer**, or **Admin** in the bottom-left demo access control. Place a demo order; it will appear in the Admin panel and browser order history.
4. For a production build: `npm run build`.

## Firebase setup (free Spark plan)

1. Create a project at Firebase Console. Add a Web app and copy its config into `.env.local` using the matching `VITE_FIREBASE_*` names from `.env.example`.
2. Enable **Authentication → Sign-in method → Anonymous** for this demo. For a real release, replace anonymous demo login with email/password or phone auth and server-verified role claims.
3. Create a Firestore database. Publish `firestore.rules` in the Rules tab.
4. Run the app again. The header should show **Firebase connected**. Place an order in Customer view, then open Admin panel in another tab/device: the `onSnapshot` listener should show the same order without refresh. In Firestore, inspect `orders`.
5. Click **Seed 60 products to Firestore** in Admin to populate the `products` collection. The storefront currently uses its bundled 60-product catalog so it can run immediately; the seed action creates the matching Firestore records.

**Security warning:** the included rules are intentionally permissive for a hiring-assignment demo and are NOT production safe. Before production, implement Firebase custom claims (`customer`, `dealer`, `admin`), validate ownership and prices on a trusted backend/Cloud Function, and deny client-side role escalation. Never trust frontend totals or role strings for payment/order authorization.

## Android build

Requires Android Studio + Android SDK, Java 17, and a local Android build environment.

```bash
npm install
npm run build
npx cap add android       # only first time; creates android/ platform folder
npx cap sync android
npx cap open android
```

Build a debug APK from Android Studio (Build → Build Bundle(s) / APK(s) → Build APK(s)). For cloud builds, configure Expo/EAS or another CI system separately; this project uses Capacitor, not Expo. The generated `android/` directory is intentionally not included because it is created by `cap add android` on your machine.

## Razorpay test mode

1. Create a Razorpay account and use a **test** key ID (`rzp_test_...`). Add it as `VITE_RAZORPAY_KEY_ID` in `.env.local` and in Vercel project environment variables.
2. Rebuild/redeploy. The app opens Razorpay Checkout in test mode; successful callback creates the Firestore order.
3. A production payment integration must create an order on a trusted server using the Razorpay secret, verify the payment signature server-side, and only then confirm the order. Do not put a Razorpay secret in Vite variables.

## Vercel deployment

1. Push this folder to a GitHub repository.
2. In Vercel, **Add New → Project**, import the repository.
3. Framework preset: **Vite**; Build command `npm run build`; Output directory `dist`.
4. Add all required `VITE_FIREBASE_*` variables and optional `VITE_RAZORPAY_KEY_ID` under Project Settings → Environment Variables.
5. Deploy. Re-deploy after changing environment variables.

## Daily AI Instagram automation

See [`automation/README.md`](automation/README.md) and import [`automation/daily-instagram-workflow.json`](automation/daily-instagram-workflow.json) into n8n. It is an inactive template. Add Google Sheets, Groq, Hugging Face, Cloudinary and Meta credentials/environment values, test every node, then activate the schedule. Instagram publishing requires a professional Instagram account connected to a Facebook Page, suitable Meta Graph API permissions, and a valid token. A workflow cannot post until those credentials and permissions are granted.

The workflow uses Groq for captions and Hugging Face Inference for image generation as free-tier alternatives, subject to their current quotas and availability. Cloudinary is used for public image hosting. The schedule is 10:00 daily (n8n server timezone; set your instance timezone to `Asia/Kolkata`).

## Screen recording rehearsal (~2:40, max 3:00)

For the required live sync proof, configure Firebase first and use two browser windows side by side:
1. (0:00–0:15) Show customer storefront, catalog and admin dashboard + Firestore console.
2. (0:15–0:40) Customer: add a product, open cart, set address and show OpenStreetMap link.
3. (0:40–1:05) Complete a Razorpay **test** payment (or clearly label demo checkout if no key is available).
4. (1:05–1:35) **Do not cut this segment:** show the order appear in Admin without refresh, then open Firestore `orders` and show the same document ID/data.
5. (1:35–1:55) Show order history and service booking form; explain email/SMS/FCM require provider setup.
6. (1:55–2:15) Switch to Dealer, show discounted prices, add multiple items and show dealer order history.
7. (2:15–2:40) Show n8n workflow, a successful execution, and the resulting Instagram post after credentials are configured.

Record the actual running app and real Firestore console. Do not present mock/demo mode as live integration. Upload the recording to Google Drive with **Anyone with the link → Viewer**, then paste that link into the official invitation form.

## Demo accounts

The app provides one-click demo role access; no real passwords are used:
- Customer: `customer@califnco.demo`
- Dealer: `dealer@califnco.demo`
- Admin: `admin@califnco.demo`

These are UI demo identities, not Firebase user accounts. Live Firebase mode uses anonymous auth for the assignment prototype. Implement real sign-in and secure role assignment before production.

## Current limitations to disclose honestly

- Email, SMS and FCM delivery are not wired to a provider in this starter. Add EmailJS/TextBee or a backend notification function and Firebase Cloud Messaging service worker/device token flow.
- Service request form currently demonstrates UI only; persist requests to `serviceRequests` and add admin status actions for a complete implementation.
- Dealer approvals are a demo in-memory queue; persist applications and approvals in Firestore and assign trusted dealer claims for real access control.
- The product image URLs are curated Unsplash editorial images used as illustrative catalog photography; review/replace each image with exact product-specific imagery before final evaluation.
- n8n JSON is an importable template but external node APIs/credentials can change; validate the workflow in your own n8n version before activating.

## Added in this revision: persistent dealer + service desk

- The **Become a dealer** page submits an application to Firestore `dealers` (or local demo storage when Firebase is not configured).
- Admin sees pending applications and can approve/reject them; the review state is persisted in Firestore.
- Service booking validates required fields and writes to `serviceRequests`; Admin sees the live service queue.
- Admin subscribes to `orders`, `dealers`, and `serviceRequests` using Firestore snapshot listeners.

These features are functional in demo/local mode and persist to Firestore when a Firebase project is configured. The current role switch is still a demonstration shortcut, not secure production authentication. Do not deploy with the permissive starter rules for real customer data.

## Integration status — do not claim these are live until configured

| Integration | Current state | What is still needed |
|---|---|---|
| Firebase order/dealer/service persistence | Implemented, awaiting project config and live test | Firebase web config, Auth enabled, Firestore database/rules |
| Razorpay | Checkout UI hook only | Test key ID; trusted backend endpoint to create payment orders and verify signatures |
| Email/SMS/FCM | Not yet connected | Provider accounts/API keys, FCM web push certificate and device/browser permission flow |
| n8n Instagram | Workflow template only | n8n host, Google Sheets OAuth, AI/image hosting keys, Meta professional account/token/permissions; activate and test schedule |
| Android APK | Capacitor wrapper only | Android Studio/SDK + Java 17; `npx cap add android`, sync and build APK |
| Vercel | Vercel config included, not deployed | Vercel project/repository connection and Firebase env values |
| Screen recording | Not recorded | Must be captured live on a device showing real app, Admin and Firestore sync |

Never put Razorpay secret keys, Meta tokens, service credentials, or Firebase Admin credentials in `VITE_*` variables or commit them to Git.
