# Showrin Rahman: Academic Portfolio

Live site: https://showrin-rahman.vercel.app

A single static page (`index.html`) styled with the Tailwind CSS CDN. There is no build step: Vercel serves the files as they are.

## Updating the site

- **New paper:** copy one `<article class="pub">` block in the Publications section, keep the full author list in publication order, and wrap your own name in `<span class="me">`. Add a matching line to **News** and, if it fits, a chip in **Research Interests**.
- **Images:** put the original in `images/` and a web-sized copy (WebP, about 1000 px wide) in `images/web/`. The page uses the `images/web/` copies.
- **Animated logo:** `images/web/logo-sketch.webm` and `.mp4` are made from `images/me video.gif` (cropped to the face, about 45 to 70 KB instead of 3.5 MB). `logo-sketch-poster.webp` is the still frame shown before the video starts and for visitors who turn off motion.
- **CV:** replace `CV_OF_Showrin_Rahman.pdf` and keep the same file name so every link keeps working.
- **Google Scholar:** once you have the profile ID, uncomment the Scholar link in the sidebar of `index.html`.
- **Search and sharing:** update `<lastmod>` in `sitemap.xml` after big changes. The link preview image is `images/web/og-card.jpg`.

`Projects_Achievments.html`, `awards.html` and `education_co-curricular_activities.html` now only redirect to sections of `index.html`, so old links keep working.
