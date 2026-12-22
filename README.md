# Personal site: GitHub Pages setup

## Trial mode is ON
This version is set to stay out of search results and AI tools:
- `index.html` has a `<meta name="robots" content="noindex, ...">` line near the top
- `robots.txt` blocks AI crawlers
- `sitemap.xml` and `llms.txt` are left out

**When you're ready to launch:** delete the `noindex` line from `index.html`, then upload the three files from the `save-for-launch` folder (`robots.txt`, `sitemap.xml`, `llms.txt`), replacing the trial `robots.txt`. Then follow step 4 below.

## 1. Your details
Everything is already filled in for Tess Billo (tessbillo.github.io). To change any wording later, edit `index.html` and `llms.txt`.

## 2. Publish on GitHub Pages (no coding tools needed)
1. Sign in at github.com and create a new **public** repository named exactly `tessbillo.github.io`.
2. On the repo page, click **Add file → Upload files**, drag in everything from this folder, and click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute or two, your site is live at `https://tessbillo.github.io`.

## 3. Optional: your own domain (yourname.com)
1. Buy the domain (Namecheap, Cloudflare, Porkbun, etc.).
2. In the repo: **Settings → Pages → Custom domain**, enter `yourname.com`, save, then tick **Enforce HTTPS** once it's available.
3. At your domain registrar, add DNS records:
   - Four `A` records for `@` pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - One `CNAME` record for `www` pointing to `tessbillo.github.io`
4. Replace `https://tessbillo.github.io/` with `https://yourname.com/` in index.html, robots.txt and sitemap.xml.

## 4. The 5 checks before you share it
1. **Name:** spelled the same here, on LinkedIn and everywhere else.
2. **Headline:** matches your LinkedIn headline (or close to it).
3. **Links:** every link in `sameAs` and "Find me" is really yours and works.
4. **Readable:** the page still shows all its text with JavaScript turned off (it will, since it's plain HTML).
5. **Structured data:** paste your URL into https://search.google.com/test/rich-results and confirm it finds a Person.

After launch (not during the trial), add your site to Google Search Console (https://search.google.com/search-console) and submit `sitemap.xml`. Expect a few weeks before it shows up in search.
Also after launch, put your site URL in your LinkedIn, X and other profile "website" fields. Links pointing both ways help search and AI tools connect them.
