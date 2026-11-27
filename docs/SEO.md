# Documentation website and search metadata

The conventional edition's public documentation page is designed for:

**https://wuumd2018.github.io/Plenoptic-Sensor-in-Python/**

`index.html` is a complete semantic HTML document with one descriptive H1, a page title, description, canonical URL, ordinary crawlable links, Open Graph/Twitter previews, and truthful `SoftwareSourceCode` JSON-LD. Its visible content distinguishes conventional coherent reconstruction from the separate CNN edition and keeps the numerical limitations beside the demonstrations. Scientific images are reused without recoloring. The stylesheet uses a responsive grayscale layout, visible keyboard focus and a skip link. No application JavaScript, tracking, external fonts or build dependencies are required.

## Publish with GitHub Pages

In this repository's **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/docs**. The entry point is `docs/index.html`. Keep the empty `docs/.nojekyll` file so the static files do not need Jekyll processing. GitHub documents the supported branch/folder sources and entry-file placement in [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) and [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

After publishing, check the public page, stylesheet, image and video links, and `/Plenoptic-Sensor-in-Python/sitemap.xml`. Links to documentation outside the publishing folder point to GitHub file pages; they do not assume that the rest of the repository is served by Pages. The site is documentation, not a browser-hosted version of the desktop GUI.

## Maintain accurate metadata

- Update the title, visible headings and description together when the scope changes. Search engines can choose different result titles or snippets; metadata is a descriptive signal, not a display guarantee. See Google's [title-link guidance](https://developers.google.com/search/docs/appearance/title-link) and [snippet guidance](https://developers.google.com/search/docs/appearance/snippet).
- Keep the canonical, Open Graph URL, JSON-LD URL and sitemap aligned. If the site moves to a custom domain, update all four and the README link. Google's [canonical URL guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) explains canonicalization signals.
- `sitemap.xml` lists the actual HTML landing page, not every data file or external GitHub document. Do not fabricate modification dates. A verified site owner can submit its public URL through Search Console after deployment; see [Google's sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
- The JSON-LD describes the repository's source, Python requirement, version, MIT license and cited papers using [Schema.org SoftwareSourceCode](https://schema.org/SoftwareSourceCode). It does not add ratings, popularity counts, awards or experimental-performance claims. This type does not promise a Google rich result, indexing or ranking.
- Keep image dimensions, alternative text, captions, installation instructions and links consistent with the files and software release. Videos are optional, user-controlled demonstrations with adjacent textual explanations and links to the full prepared-demo instructions.

## Why there is no project robots.txt

A robots file must live at the host root, `https://wuumd2018.github.io/robots.txt`. A file at `/Plenoptic-Sensor-in-Python/robots.txt` cannot configure crawling for this project path. This repository therefore does not publish a misleading project-level robots file or attempt to alter other projects on the same host. Root-level crawler policy belongs to the account's root site, if one is configured. See Google's [robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro).

Normal HTML navigation and descriptive content remain useful regardless of search indexing. No search ranking, immediate indexing or experimental optical accuracy is guaranteed by this markup.
