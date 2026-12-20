# Parth Rathod's apps

A one-page, scroll-story portfolio for four apps: Offdays, WealthNest, 3D Anywhere and Mock Interviewer.

It is a plain static site with no build step and no dependencies:

```
index.html   the page (inline CSS and JS)
fonts/       self-hosted web fonts
shots/       app screenshots (WebP)
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Framework Preset: **Other**. Leave Build Command and Install Command empty, and Output Directory as the project root.
3. Click **Deploy**. Every push to `main` redeploys.
