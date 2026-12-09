# AATA-2026 website

Website for **AATA-2026**, the National Seminar cum Workshop on Advanced Analytical Techniques and Applications, 21 to 24 December 2026, organised by the P.G. Department of Chemistry, Panchayat College, Baragada, Odisha. Sponsored by DST, Odisha and OSHEC, Odisha.

It is a static site: one `index.html` with its images. There is no build step.

```
index.html      the whole page (styles and scripts included)
hero/           opening-screen slideshow photos (Baragada)
img/            logo, committee and speaker photos, college photo
vercel.json     caching and security headers (used only if hosted on Vercel)
```

## Preview locally

Open `index.html` in a browser, or run a small server from this folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Live site

The site is hosted on GitHub Pages: https://aidigitalresearch.github.io/aata2026/

- Repository: https://github.com/aidigitalresearch/aata2026
- Pages publishes the `main` branch from the repository root.
- Every push to `main` republishes the site, usually within a minute.
- Local folder: `~/AI_Startup/Conferences_Website/Chemistry_PCB/aata2026`

GitHub Pages ignores `vercel.json`. Keep it only in case the site moves to Vercel later.

## Updating content

Edit `index.html` and replace images in `hero/` or `img/` as needed, then:

```
cd ~/AI_Startup/Conferences_Website/Chemistry_PCB/aata2026
git add -A
git commit -m "Update website"
git push
```


Push as the aidigitalresearch account. If another GitHub account is active on this computer, run `gh auth switch -u aidigitalresearch` first.
