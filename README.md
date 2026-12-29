# k8sremocal — official website

Static marketing site for k8sremocal. No build step or dependencies required.

## Preview locally

```sh
python3 -m http.server 8080
# then open http://localhost:8080
```

## Files

- `index.html` — landing page content
- `styles.css` — styling and responsive layout
- `main.js` — mobile nav, quick-start tabs, copy-to-clipboard
- `favicon.svg` — site icon
- `robots.txt` — allows search engines to crawl the site and points to the sitemap
- `sitemap.xml` — lists indexable pages for search engines

## Deployment

The site is plain static files. It can be served directly from the directory with any static host.

## Google Search

- The site URL used in `index.html` (canonical / Open Graph / JSON-LD), `robots.txt`, and
  `sitemap.xml` is currently `https://k8sremocal.tangbe.me/`. If you deploy to a
  different domain, replace that URL in all three files.
- After deploying, add the site in [Google Search Console](https://search.google.com/search-console/)
  and verify ownership with the HTML tag method: paste the provided `<meta name="google-site-verification" ...>`
  tag into the `<head>` of `index.html` and redeploy.
- Submit `https://<your-domain>/sitemap.xml` under **Sitemaps** in Search Console to request indexing.
