# WristTalk - website

The help site of WristTalk, a voice assistant for Home Assistant on your Garmin watch:
https://grzegorz-krzyzak.github.io/wristtalk/ (GitHub Pages, Jekyll, theme minima).

- `index.md` - the home page, `help.md` - help, `privacy.md` - the privacy policy.
- `_includes/head.html` - the theme's head plus the app's structured data (JSON-LD) on the home page.
- The sitemap (`sitemap.xml`), the link preview and the canonical address are made by the plugins in `_config.yml`.
- **Google Search Console:** the site is verified with the `google_site_verification` code in `_config.yml`
  (a meta tag in every page's head). Keep it - removing it ends the verification.
