# Shuddham Premium Ice Cream — Website

Official website for **Shuddham Premium Ice Cream** (*Bond of Purity*, since 2015) — a brand of **Shree Sai Milk Processing Plant**, Ratlam, Madhya Pradesh.

A fast, single-page, fully responsive website with a cinematic hero video, background music, product range, kulfi & candy, milkshakes, faloodas, facility gallery, credentials, outlets, and a franchise pop-up.

---

## 📁 Folder structure

```
.
├── index.html              ← the website (edit text/links here)
├── shuddham-og.jpg         ← social share preview image (1200×630)
├── shuddham-logo.png       ← logo used in structured data
├── robots.txt              ← search-engine crawl rules
├── sitemap.xml             ← sitemap for Google
├── .nojekyll               ← tells GitHub Pages to serve files as-is
├── .gitignore
└── assets/
    ├── img/                ← all product & UI images
    ├── fonts/              ← Poppins + Pacifico (woff2)
    ├── video/              ← hero video (mp4 + webm)
    └── audio/              ← background music (mp3)
```

`index.html` is only ~68 KB — images/video/audio load separately so the page paints instantly and the browser caches assets.

---

## 🚀 Deploy free on GitHub Pages

### Option A — Upload via the browser (easiest, no tools)

1. Go to <https://github.com> and sign in (create a free account if needed).
2. Click **New repository** → name it e.g. `shuddham-website` → set **Public** → **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. **Drag this entire folder's contents** (the `index.html`, `assets/` folder, and all other files) into the upload box → **Commit changes**.
5. Go to **Settings → Pages** (left sidebar).
6. Under **Build and deployment → Source**, choose **Deploy from a branch**.
7. Select branch **`main`** and folder **`/ (root)`** → **Save**.
8. Wait ~1 minute. Your site will be live at:
   `https://<your-username>.github.io/shuddham-website/`

### Option B — Git command line

```bash
cd Shuddham-Website           # this folder
git init
git add .
git commit -m "Shuddham website"
git branch -M main
git remote add origin https://github.com/<your-username>/shuddham-website.git
git push -u origin main
```
Then enable **Settings → Pages → Deploy from branch → main / root**.

---

## 🌐 Use your own domain (optional)

1. Buy a domain (e.g. `shuddhamicecream.com`).
2. In your domain's DNS, add these records pointing to GitHub Pages:
   - `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `<your-username>.github.io`
3. In **Settings → Pages → Custom domain**, enter your domain → **Save** → tick **Enforce HTTPS**.

---

## ✅ After you have your real domain — update it in 4 places

Search-and-replace `https://www.shuddhamicecream.com` with your real domain in:

1. `index.html` — the `<link rel="canonical">`, all `og:` / `twitter:` tags, and the `application/ld+json` structured data.
2. `robots.txt` — the `Sitemap:` line.
3. `sitemap.xml` — the `<loc>` line.

(If you tell your developer/agency, they can do this in seconds, or send it back and it can be regenerated.)

---

## 🔎 SEO already built-in

- Optimised `<title>` and meta description, keywords, robots, theme-color
- Open Graph + Twitter Card (with `shuddham-og.jpg` preview)
- Geo meta tags (Ratlam, MP)
- JSON-LD structured data: **FoodEstablishment / Store** with address, geo, phone, social links, founding date, price range
- Favicon + apple-touch-icon
- Semantic HTML (`<main>`, single `<h1>`, `<h2>` sections), image `aria-label`s
- Mobile-first responsive (desktop / tablet / phone)
- `sitemap.xml` + `robots.txt` included

**Next step for Google:** after deploying, add the site to
[Google Search Console](https://search.google.com/search-console) and submit `sitemap.xml`.

---

## ✏️ Editing content

- **Text, links, prices, section copy** → edit directly in `index.html`.
- **Replace an image** → drop the new file into `assets/img/` (keep the same filename) or update the path in `index.html`.
- **Hero video** → replace `assets/video/shuddham-hero.mp4` and `.webm`.
- **Background music** → replace `assets/audio/bg-music.mp3`.

---

## 📞 Business

**Shuddham Premium Ice Cream** — *Bond of Purity* · Since 2015
Brand of **Shree Sai Milk Processing Plant** (Proprietor: Rythm Sisodia)
Reg. Office: 99/1/2/1 Sajjan Pada, Mangrol, Ratlam, Madhya Pradesh 457001
FSSAI Lic. No. 11424810000045 · GSTIN 23FHSPS6144H1ZT
WhatsApp 9425103492 · Call 7987638522
Instagram: @shuddham_icecream_official · YouTube: @ShuddhamIceCream · Facebook

© 2026 Shuddham Premium Ice Cream. All rights reserved.
