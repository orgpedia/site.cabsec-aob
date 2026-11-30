# Evolution of Ministries

How the Government of India's ministries divided, fused and were abolished since 15 August 1947, from the Government of India
(Allocation of Business) Rules, 1961 and their amendments: an animated chart (each ministry a cell, sized by its number of
subjects), a page for every amendment and every version of the Rules, a history of every ministry, and the data.

**Live at https://ministry-evolution.orgpedia.in/**, served by Cloudflare Pages from this repository's `main` branch: a push
deploys it. The site is static (no build step, no server). It is written by `make site` in `cabsec_all/flow/aob-cells_`;
do not edit it here.

| Path | What it is |
|---|---|
| `index.html`, `engine.js`, `timeline.json` | the chart, its engine and its data |
| `amendment/<n>/`, `pages/` | a page for each amendment, with its page images |
| `rules/<n>/` | the Rules after each amendment (inferred) |
| `ministry/<name>/`, `ministry/` | a history of each ministry, department and office; the index |
| `data/` | the data to download (CSV), how to cite |
| `about/`, `404.html`, `feed.xml` | the About page, the page for a missing address, the updates feed |
| `sitemap.xml`, `robots.txt`, `llms.txt` | for search engines and AI tools |
| `img/`, `people/`, `assets/` | previews, icons, photos, styles |
| `_headers`, `_redirects` | Cloudflare Pages' caching and redirects |
| `.github/workflows/check.yml`, `tools/` | the link check and Lighthouse, on every push |

Data and text: CC BY 4.0, orgpedia. Report an error: https://github.com/orgpedia/site.cabsec-aob/issues
