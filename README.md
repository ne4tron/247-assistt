247 Assist - Vercel-ready Static Package (Animated UI/UX)

What this is:
- A static (no-build) website optimized for Vercel/GitHub Pages/Netlify. No npm build required.
- Modern animated UI/UX, responsive layout, uses Firebase CDN (modular v9) and Paystack inline (test key).
- Includes a Cloud Functions scaffold (functions/) for secure Paystack verification later (deploy with Firebase CLI).

How to deploy to Vercel:
1. Create a new GitHub repo (or use an existing one).
2. Upload all files and folders from this package to the repo root (index.html and assets/).
3. In Vercel, import the GitHub repo. Vercel will detect a static project and deploy automatically.
4. Alternatively, upload to Netlify Drop (app.netlify.com/drop) by dragging the package contents.

Notes:
- Paystack test public key is included for testing. For production, deploy functions and set PAYSTACK_SECRET in env.
- If Firebase features appear inactive, ensure Firestore rules and Auth providers (Email + Google) are enabled in Firebase Console.
