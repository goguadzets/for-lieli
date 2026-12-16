# ჩვენი პატარა სამყარო ♡ — Lieli

A Georgian-language, responsive static website for Lieli. The relationship start date is set to 2026-11-02. Includes a heart-catching game, online-date roulette, reasons, open-when notes, animated virtual hug, day counter, scrapbook and love letter. No dependencies or accounts needed.

## Personalize
1. Open `index.html` in Notepad, VS Code or any text editor.
2. Find `const CONFIG = {` (near the bottom). Change `herName`, `yourName`, and optionally `startDate` (YYYY-MM-DD). Customize the text, reasons, dates, notes and letter. Keep the quotes and commas.
3. For photos, create an `images` folder next to `index.html`, add your own photos (e.g. `first-date.jpg`), and set the relevant scrapbook `image` value to `images/first-date.jpg`. Empty paths show decorative placeholders. Captions are also editable.
4. Open `index.html` in a browser to test. No server is necessary.

## Publish for free with GitHub Pages
1. Create a new public repository on GitHub (e.g. `our-little-universe`).
2. Upload `index.html`, `.nojekyll` and the optional `images` folder into the root of the repository. Commit the changes to the `main` branch.
3. Open repository **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then **Save**.
4. When GitHub finishes deployment, the URL is displayed in the Pages settings. It usually looks like `https://YOUR-USERNAME.github.io/our-little-universe/`.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

Privacy: A GitHub Pages site is generally publicly accessible, even if not advertised. The noindex tag is only a request to search engines, not access control. Only include photos, names and messages you are both comfortable having publicly accessible. There is no backend, tracking or data collection in this template.

The virtual hug and kiss are on-screen animations only, not messages sent to another device. No actual photographs or next-meeting date were provided; scrapbook cards use decorative placeholders. The signature is set to the Georgian equivalent of “your person”; set `yourName` if desired.
