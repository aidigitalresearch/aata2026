# AATA-2026 website

Website for **AATA-2026**, the National Seminar cum Workshop on Advanced Analytical Techniques and Applications, 21 to 24 December 2026, organised by the P.G. Department of Chemistry, Panchayat College, Baragada, Odisha. Sponsored by DST, Odisha and OSHEC, Odisha.

It is a static site: one `index.html` with its images. There is no build step.

```
index.html      the whole page (styles and scripts included)
hero/           opening-screen slideshow photos (Baragada)
img/            logo, committee and speaker photos, college photo
vercel.json     caching and security headers for Vercel
```

## Preview locally

Open `index.html` in a browser, or run a small server from this folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Put it on GitHub (account aidigitalresearch@gmail.com)

1. Sign in to GitHub with the aidigitalresearch account and create a new, empty repository named `aata2026-website` (no README, no .gitignore).
2. In a terminal on this computer:

```
cd ~/AI_Startup/Conferences_Website/Chemistry_PCB/aata2026-website
git remote add origin https://github.com/<github-username>/aata2026-website.git
git push -u origin main
```

Replace `<github-username>` with the account's GitHub username. When asked for a password, use a GitHub personal access token or sign in through the browser prompt.

## Host it on Vercel

1. Sign in at https://vercel.com with GitHub (the aidigitalresearch account).
2. Choose **Add New → Project**, then **Import** the `aata2026-website` repository.
3. Settings: Framework preset **Other**, Root directory `./`, Build command empty, Output directory `.` (or leave blank).
4. Click **Deploy**. The site will be live at `https://aata2026-website.vercel.app` (or a similar name).

Every later `git push` to `main` redeploys the site automatically.

## Updating content

Edit `index.html` and replace images in `hero/` or `img/` as needed, then:

```
git add -A
git commit -m "Update website"
git push
```
