# PyPath — Production-Ready Python Learning Platform
 
## Project Structure
 
```
pypath/
├── index.html       ← Login / Signup page  (entry point)
├── app.html         ← Main learning app    (auth-protected)
└── README.md        ← This file
```
 
## Features Added (Industry Upgrade)
 
### Auth System
- **Sign Up** — email + password with confirmation, strength meter, form validation
- **Sign In** — email/password with "Remember Me" (8hr vs 30-day session)
- **Guest Mode** — explore without an account (progress not saved)
- **Auth Guard** — `app.html` redirects to login if no valid session
- **Session expiry** — sessions auto-expire, users are redirected to login
- **Per-user data** — each user's XP, topics, and quiz scores are stored separately
- **Logout** — confirmation modal, clears session
### UX
- Split-panel login page with brand/feature showcase
- Password strength indicator (4-bar visual)
- Show/hide password toggle
- Guest banner warning in app
- Loading states on all auth buttons
- Enter key submits active form
---
 
## Deployment Options
 
### Option 1 — Netlify (Recommended, Free)
1. Go to https://netlify.com → "Add new site" → "Deploy manually"
2. Drag the entire `pypath/` folder into the upload box
3. Done — live in ~30 seconds at a `*.netlify.app` URL
4. For a custom domain: Site Settings → Domain Management
### Option 2 — Vercel (Free)
```bash
npm i -g vercel
cd pypath
vercel
```
Follow the prompts — picks up static files automatically.
 
### Option 3 — GitHub Pages (Free)
1. Create a new GitHub repo
2. Push all files to the `main` branch
3. Settings → Pages → Source: "Deploy from branch" → `main / root`
4. Site is live at `https://yourusername.github.io/pypath/`
   > Note: Set your homepage to `index.html` — it's the default.
### Option 4 — Any Static Host
These are plain HTML/CSS/JS files — no build step, no Node, no backend needed.
Upload the folder to any static host:
- Cloudflare Pages
- Firebase Hosting
- AWS S3 + CloudFront
- Render (static site)
---
 
## Upgrading to a Real Backend
 
The current auth uses `localStorage` which is fine for a demo/portfolio project.
For a production app with real users, swap in one of:
 
### Firebase Auth (Easiest)
```javascript
// In index.html, replace handleSignup() and handleLogin() with:
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword } from "firebase/auth";
const auth = getAuth();
// createUserWithEmailAndPassword(auth, email, password)
// signInWithEmailAndPassword(auth, email, password)
```
Free tier: 10,000 sign-ins/month.
 
### Supabase (PostgreSQL + Auth)
```javascript
import { createClient } from '@supabase/supabase-js'
const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY)
const { data, error } = await supabase.auth.signUp({ email, password })
```
Free tier: 50,000 MAUs.
 
### Custom Backend
Replace the `handleLogin()` / `handleSignup()` functions with `fetch()` calls to your own API (Node/Express, FastAPI, Django, etc.) and store the JWT/session token instead.
 
---
 
## Environment-specific Notes
 
- **HTTPS required** for `navigator.clipboard` (copy code button) — all the deployment options above use HTTPS by default.
- **No build step** — these are vanilla HTML files. Just open or deploy.
- **localStorage scope** — data is per-browser, per-origin. Users who clear browser data will lose local-only progress.
