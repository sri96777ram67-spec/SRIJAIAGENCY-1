# SRI JAI Agency – Vercel Deployment Guide

## What was fixed
- ✅ Syntax error in Firebase config (stray `};`) — this was crashing the whole site
- ✅ Removed default admin credentials shown in plain text on the login screen
- ✅ Added Vercel config for proper SPA routing
- ✅ Added Firestore & Storage security rules files

## Your Firebase status
Your Firebase config is **already filled in** (project: `srijaiagency-96`).  
Firebase Firestore is your real database — localStorage is just a local cache.

---

## Step 1 — Deploy to Vercel (5 minutes)

### Option A: Drag & Drop (easiest)
1. Go to https://vercel.com and sign up/log in (free)
2. Click **"Add New Project"** → **"Deploy from file upload"** (or drag folder)
3. Upload the contents of this folder
4. Click **Deploy** — your site will be live at `yourproject.vercel.app`

### Option B: GitHub (recommended for updates)
1. Create a free GitHub account at https://github.com
2. Create a new repository called `sri-jai-agency`
3. Upload these files to the repo
4. Go to vercel.com → "Add New Project" → import from GitHub
5. Every time you push a change to GitHub, Vercel auto-deploys ✅

---

## Step 2 — Apply Firestore Security Rules

1. Go to https://console.firebase.google.com → your project `srijaiagency-96`
2. Click **Firestore Database** → **Rules** tab
3. Copy & paste the contents of `firestore.rules` → **Publish**
4. Click **Storage** → **Rules** tab  
5. Copy & paste the contents of `storage.rules` → **Publish**

---

## Step 3 — Test your live site

1. Open your Vercel URL
2. You should see your products (if any added) — no "Firebase not connected" banner
3. Click the ⚙ button → Login with `admin` / `srijai2025`
4. **Change your password immediately** in the Settings tab!
5. Add a product → it should appear instantly for all visitors

---

## Important: Change your admin password!
The default password `srijai2025` is in the source code. After deploying:
1. Open the admin panel (⚙ button)
2. Go to Settings tab → Change Password
3. Pick a strong password

---

## How the database works
- **Products**: stored in Firebase Firestore, visible to ALL customers in real time
- **Images**: stored in Firebase Storage (free up to 1GB)  
- **Admin password**: stored in browser localStorage (per device — if you change it on one device, log in fresh on another)
- **Orders**: this site uses WhatsApp/phone enquiries, not a cart system

## Free tier limits (Firebase Spark plan)
- Firestore: 1GB storage, 50K reads/day, 20K writes/day — more than enough
- Storage: 1GB, 10GB/month download — sufficient for product images
- No credit card required
