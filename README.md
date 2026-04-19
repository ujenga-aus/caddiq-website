# CaddiQ Website — caddiq.com.au

Marketing site for CaddiQ, built by UJENGA PTY LTD.

## Files

```
caddiq-website/
├── index.html          Landing page
├── privacy.html        Privacy Policy (App Store required)
├── terms.html          Terms of Service (App Store required)
├── support.html        Support page (App Store required)
├── assets/
│   ├── logo.png
│   ├── splash.png
│   ├── favicon.png
│   └── apple-touch-icon.png
├── package.json        npm dependencies (serve)
├── serve.json          serve config (clean URLs, caching)
├── .replit             Replit run + deploy config
└── README.md
```

Stack: plain HTML + Tailwind CSS (via CDN). No build step. Edit any `.html` file to change content.

---

## Deploy to Replit

### 1. Create a new Repl

1. Go to https://replit.com → **Create Repl**
2. Template: **Node.js** (not "HTML, CSS, JS" — we want `npm start`)
3. Name: `caddiq-website`
4. Click **Create Repl**

### 2. Upload the files

Option A — drag and drop:
- Drag the entire `caddiq-website` folder contents into the Repl file tree in the left sidebar.

Option B — from GitHub:
- Push this folder to a GitHub repo first (`git init`, `git add`, `git commit`, push).
- In Replit: **Create Repl → Import from GitHub → paste repo URL**.

### 3. Install dependencies and run

In the Replit Shell (bottom panel):

```bash
npm install
npm start
```

You'll see the site render in Replit's webview. Confirm all pages work:
- `/` — landing
- `/privacy.html`
- `/terms.html`
- `/support.html`

### 4. Deploy

1. Top-right of the Repl: **Deploy** button
2. Choose **Static Deployment** (free, fastest — our site is pure HTML)
3. Build command: leave blank
4. Public directory: `.`
5. Click **Deploy**

Replit gives you a public URL like `caddiq-website.roger.repl.co` or `caddiq-website-<hash>.replit.app`.

### 5. Connect caddiq.com.au (GoDaddy DNS)

In Replit:
1. Open the deployed site → **Settings → Custom Domains**
2. Add `caddiq.com.au` and `www.caddiq.com.au`
3. Replit shows you DNS records to add — typically:
   - An `A` record pointing `@` (root) to Replit's IP
   - A `CNAME` record pointing `www` to Replit's deployment URL
   - A `TXT` record for verification

In GoDaddy:
1. Log in → **My Products → Domains → caddiq.com.au → DNS**
2. Delete any existing `A` record at `@` (GoDaddy's default parking page)
3. Add the records Replit gave you, exactly as shown
4. Save

Propagation: usually 5–60 minutes. Up to 24 hours worst case. Check progress with:
```
https://dnschecker.org/#A/caddiq.com.au
```

Replit will issue a free SSL certificate automatically once DNS is verified.

---

## Editing the site

Everything is in the HTML files — no build step, no compile. Just edit and save.

Common edits:
- **Hero copy:** `index.html` lines ~86–100
- **Feature text:** `index.html` lines ~178–240
- **FAQ answers:** `index.html` lines ~310–370
- **Email addresses:** search/replace across all files
- **ABN, company name:** in footer of every file

To preview locally:
```bash
npm install
npm start
```
Open http://localhost:3000

---

## Waitlist email capture

The waitlist form in `index.html` currently uses a client-side placeholder that just shows a success message. Before launch, wire it to a real email service:

**Easiest: Formspree (free for 50 submissions/month)**
1. Sign up at https://formspree.io with `hello@caddiq.com.au`
2. Create a new form, copy the endpoint URL
3. In `index.html`, find the `handleWaitlist` function (~line 390) and uncomment the `fetch` block, replacing `YOUR_ID` with your Formspree form ID.

**Alternatives:** Mailchimp, ConvertKit, Loops, or build your own Flask/FastAPI endpoint.

---

## Email addresses to set up

In your uJenga email hosting (Microsoft 365 / Google Workspace / whatever), create these aliases — all pointing to you or a shared support inbox:

| Alias | Purpose |
|---|---|
| `hello@caddiq.com.au` | General / marketing |
| `support@caddiq.com.au` | Customer support |
| `privacy@caddiq.com.au` | Privacy requests (required by Privacy Policy) |
| `legal@caddiq.com.au` | Legal / commercial |
| `bugs@caddiq.com.au` | Bug reports |
| `beta@caddiq.com.au` | TestFlight beta feedback |

All of these are referenced in the HTML pages. If you use a different email convention, search/replace before deploying.

---

## App Store submission checklist

When you submit CaddiQ to TestFlight and the App Store, Apple requires:

- ✅ Privacy Policy URL → `https://caddiq.com.au/privacy.html`
- ✅ Terms of Service URL (for subscriptions) → `https://caddiq.com.au/terms.html`
- ✅ Support URL → `https://caddiq.com.au/support.html`
- ✅ Marketing URL (optional but recommended) → `https://caddiq.com.au`

All four are live the moment you deploy this site.

---

## Ownership

© UJENGA PTY LTD · ACN 667 735 506 · ABN 97 667 735 506
Moggill QLD 4070, Australia
