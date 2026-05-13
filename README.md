# On Repeat — Spotify Listening Room

A minimal one-page site with an embedded Spotify playlist and Google Analytics tracking.

---

## 1. Get your Spotify embed link

1. Open Spotify (web or desktop), go to the playlist you want.
2. Click the **`···`** menu → **Share** → **Embed playlist**.
3. Copy the link inside `src="..."` — it looks like:
   ```
   https://open.spotify.com/embed/playlist/YOUR_PLAYLIST_ID?utm_source=generator
   ```
4. In `index.html`, find this line and replace the URL:
   ```html
   <iframe src="https://open.spotify.com/embed/playlist/37i9dQZF1DXcBWIGoYBM5M?utm_source=generator&theme=0" ...>
   ```
5. **Important:** the playlist must be set to **Public** for the embed to work for visitors.

---

## 2. Create your Google Analytics Measurement ID

1. Go to **https://analytics.google.com** and sign in.
2. Click the gear icon (**Admin**) in the bottom-left.
3. Under the **Account** column, click **Create** → **Account**. Give it a name (e.g. "Personal Sites"). Click Next.
4. Under **Property**, name your property (e.g. "On Repeat"), pick your time zone & currency, click Next.
5. Fill in business details, click Create, and accept the terms.
6. You'll be asked to set up a **Data Stream** — choose **Web**.
   - Website URL: `https://YOUR-USERNAME.github.io/spotify-site/` (or your custom domain)
   - Stream name: `On Repeat`
   - Click **Create stream**.
7. You'll see a **Measurement ID** that looks like `G-XXXXXXXXXX`. Copy it.
8. In `index.html`, find these **two** places and replace `G-XXXXXXXXXX` with your real ID:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
   ...
   gtag('config', 'G-XXXXXXXXXX');
   ```

Once deployed, traffic shows up in GA under **Reports → Realtime** (within seconds) and **Reports → Acquisition** for visitor details (country, device, source, page views, etc).

---

## 3. Deploy to GitHub Pages

### Option A — Via the GitHub website (easiest)

1. Go to **https://github.com/new** and create a new repository.
   - Name it whatever you like, e.g. `on-repeat` or `listening-room`.
   - Set it to **Public**.
   - Don't initialise with a README — we have our own files.
2. On the next screen, click **uploading an existing file**.
3. Drag `index.html` and `README.md` into the upload area. Commit.
4. Go to repo **Settings → Pages**.
5. Under **Source**, select branch **`main`** and folder **`/ (root)`**. Save.
6. Wait ~30 seconds. Your site goes live at:
   ```
   https://YOUR-USERNAME.github.io/REPO-NAME/
   ```

### Option B — Via terminal (if you have git installed)

```bash
cd /path/to/spotify-site
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main
```

Then enable Pages in **Settings → Pages** as in Option A, step 4–5.

---

## 4. Verify analytics is working

1. Open your live site in a browser.
2. Go to **analytics.google.com → Reports → Realtime**.
3. You should see **1 user in the last 30 minutes** (that's you).
4. Share your site link — every visitor will now show up with country, device, and referral source.

---

## Files

- `index.html` — the entire site (HTML + CSS + JS in one file)
- `README.md` — this file

That's it. No build step, no dependencies.
