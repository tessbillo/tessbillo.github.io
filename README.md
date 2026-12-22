# tessbillo.github.io

Three pages:
- `index.html`: Home
- `experience.html`: Experience
- `creative-pursuits.html`: Creative pursuits

All photos are in the `images` folder.

## Update the live site
1. Open your repo `tessbillo.github.io` on github.com.
2. Click **Add file → Upload files**.
3. Drag in everything inside this folder: the three `.html` files, `robots.txt`, `README.md`, and the whole `images` folder (drag the folder itself, so the photos stay inside `images`).
4. Click **Commit changes**. GitHub replaces the old `index.html` and `robots.txt` automatically.
5. Optional tidy-up: the old `headshot.jpg` at the top level isn't used anymore. Open it in the repo, click the **…** menu, choose **Delete file**, and commit.
6. Wait a minute or two, then refresh https://tessbillo.github.io.

## Trial mode is ON
The site works for anyone with the link but stays out of Google and AI tools:
- each page has a `<meta name="robots" content="noindex, ...">` line near the top
- `robots.txt` asks AI crawlers to stay away

### When you're ready to launch
1. Delete the `noindex` line (and the comment above it) from all three `.html` files.
2. Upload the three files from the `save-for-launch` folder (`robots.txt`, `sitemap.xml`, `llms.txt`), replacing the trial `robots.txt`.
3. Add the site in Google Search Console (https://search.google.com/search-console) and submit `sitemap.xml`.
4. Put https://tessbillo.github.io in the website field on your LinkedIn.
