# WristTalk - website

The help site of WristTalk, a voice assistant for Home Assistant on your Garmin watch:
https://grzegorz-krzyzak.github.io/wristtalk/ (GitHub Pages, Jekyll, theme minima).

- `index.md` - the home page, `help.md` - help, `privacy.md` - the privacy policy.
- `_includes/head.html` - the theme's head plus the app's structured data (JSON-LD) on the home page. Structured data
  only for what is on the page itself (no `VideoObject` for the demo video: the page has its thumbnail, not a player).
- The sitemap (`sitemap.xml`), the link preview and the canonical address are made by the plugins in `_config.yml`.
- **Google Search Console:** the site is verified with the file `google7f892b2847914d1a.html` (from Google, in
  the root). Keep it - removing it ends the verification.
