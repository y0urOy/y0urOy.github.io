# y0urOy.github.io

Source of https://y0urOy.github.io/, the homepage of Yonghao Yu. Plain static files: no framework, no build step, no external JavaScript. GitHub Pages serves the repository root as is (`.nojekyll`).

```
index.html            the whole site (one page)
404.html              not-found page (root-absolute paths, follows the stored language)
cv.pdf                full CV
cv-short.pdf          one-page CV; the CV icon in the hero and footer rows offers both
cv-zh.pdf             Chinese full CV      (the CV menu links to the Chinese
cv-short-zh.pdf       Chinese one-page CV   files when the page is in Chinese)
assets/css/site.css   all styles (tokens at the top)
assets/js/site.js     theme and language toggles, news "More", BibTeX panels and copy buttons, CV menu
assets/fonts/         IBM Plex Mono 400/500/600, IBM's Latin1 subsets (SIL OFL 1.1, LICENSE.txt)
assets/img/           photo.webp (hero portrait, 640x640), og.png (social card) and apple-touch-icon.png
favicon.svg  favicon.ico  robots.txt  sitemap.xml  .nojekyll
```

## Editing

Every translatable text appears twice, side by side, as siblings marked `data-lang-en` and `data-lang-zh`. Edit both lines together:

```html
<li class="news-item">
  <time datetime="2026-10">2026.10</time>
  <p data-lang-en>We released <b translate="no"><a href="https://alaya-lab.github.io/EditHero/">EditHero</a></b>, a benchmark for long-horizon part-level 3D editing and vibe modeling.</p>
  <p data-lang-zh>我们发布了 <b translate="no"><a href="https://alaya-lab.github.io/EditHero/">EditHero</a></b>，一个面向长程部件级 3D 编辑与 vibe modeling 的基准。</p>
</li>
```

- **News.** Newest first, one sentence per item. A release reads `We released NAME, a one-line description.` (`我们发布了 NAME，……。`); an acceptance or publication reads `NAME is accepted to VENUE.` or `NAME is published at VENUE.` (`NAME 被 VENUE 接收。`, `NAME 发表于 VENUE。`), with no description. Keep each item on one line at desktop widths (about 100 characters in English). The name carries the only link of the item: the project page if there is one, otherwise the GitHub repository, otherwise arXiv. Paper, code and model links belong in the publication lists. The seven newest items are visible; give older items the class `news-item news-item--more` so they sit behind the "More" button.
- **Publications.** Text only, no thumbnails. "Selected Publications" (`#publications`) lists the five selected works newest first (titles are `<h3>`). Below them, `<details class="pub-all">` ("Show all (12)", collapsed by default) holds the full list, including the selected works again, under year labels (`<h3>`, titles `<h4>`), newest first (update the English and Chinese counts when adding a paper). The `*` / `†` legend closes the section. A repeated entry needs its own BibTeX id (the timeline copies use `bib-SLUG-all`). Paper titles, author names, venue badges and BibTeX stay in English and carry `lang="en"` and `translate="no"` (so browser machine translation leaves them alone). The owner's name is `<span class="me">`; author marks are `<sup>*</sup>` (equal contribution) and `<sup>†</sup>` (corresponding author). Each BibTeX entry is a `<details class="pub__bib" id="bib-SLUG">` plus a `<button class="bib-btn" aria-controls="bib-SLUG">` in the links row.
- **Venue badge tones.** `venue venue--pub` for accepted or published papers, plain `venue` for preprints, `venue venue--proj` for project releases.
- **Labels that live in attributes** (button names, tooltips, page title, meta description) keep both languages in `data-*` attributes next to the element (`data-label-en` / `data-label-zh`, `data-title-en` / `data-title-zh`, `<title data-zh>`).
- Avoid em dashes; use an en dash only in date ranges (`2024.10 – present`).

## Behaviour

- **Language.** English by default for every visitor (no browser detection). The 中 / EN button switches the whole page; the choice is stored in `localStorage` (`lang`). `?lang=zh` or `?lang=en` overrides it. An inline script in `<head>` applies the language before the first paint and sets `<html lang>` to `en` or `zh-Hans`. Without JavaScript the page is English only.
- **Search.** One URL per language: `/` (English, the default and `x-default`) and `/?lang=zh` (Chinese); both are indexed and Google shows the one that matches the searcher's language. The pre-paint script writes the only canonical link, pointing to the URL itself (there is no static canonical tag, which would point the Chinese URL at `/`); the static hreflang links and `sitemap.xml` pair the two URLs. WebSite structured data gives the site name ("Yonghao Yu") that Google shows above the result. The `google-site-verification` meta tag in `index.html` verifies the site in Google Search Console (Bing Webmaster Tools imports it from there): keep it. News dates stay at month precision (`datetime="2026-10"`), so no single item dates the page.
- **Fonts.** IBM Plex Mono is self-hosted (`assets/fonts`) and preloaded, with `font-display: optional`: a font that arrives late never reflows the page (that visit keeps the fallback). Chinese text uses the system CJK font (PingFang SC, Microsoft YaHei, Noto Sans CJK SC, …); in Chinese mode Latin text falls back to a monospace font before any CJK font. Only the name line's Japanese glyphs (于永昊, ヨンハオ ユ, 中) come from a Google Fonts `text=` subset of IBM Plex Sans JP, which never blocks the first paint.
- **Header.** Section links (News, Publications, Education, Experience) on the left, scrolling sideways on phones; the link of the section being read is underlined (`aria-current="location"`, set by `assets/js/site.js`).
- **Phones.** The header shows NEWS / PAPERS / EDUCATION / EXPERIENCE (CV stays in the icon row), the row only fades and scrolls when it does not fit (below about 360px), toggles and icons have 44px touch targets, and hover styles apply only on devices that can hover (`@media (hover: hover)`), so taps do not leave a stuck highlight.
- **Theme.** Follows `prefers-color-scheme` until the visitor uses the toggle (stored as `theme`). Without JavaScript the system setting still applies.
- **CV menu.** The CV icon (hero, footer and the 404 footer) is a `<details class="cv-menu">` whose list, centred under the icon, offers Short (`cv-short.pdf`) and Full (`cv.pdf`); in Chinese the items read 简版 / 完整版 and open the Chinese files (`cv-short-zh.pdf`, `cv-zh.pdf`). Each item is a pair of sibling links marked `data-lang-en` / `data-lang-zh`, like every other bilingual text, so no script is involved. With a mouse it opens on hover (a click on the icon keeps it open); on touch screens and with the keyboard it opens on tap, Enter or Space, and it works without JavaScript too. `assets/js/site.js` also closes it on an outside click, on Escape and after a choice, and keeps one menu open at a time. The footer menu opens upwards.

The hero and footer contact icons use the same order: Email, CV, Google Scholar, GitHub, Hugging Face, LinkedIn, OpenReview. The CV is available in these icon rows rather than the top navigation.

## CV

`cv.pdf` is built from `tools/cv/cv.tex` and `cv-short.pdf` from `tools/cv/cv-short.tex` (public versions, no phone number). The short CV uses the same template with a one-line description per paper and leaves out the 2024 logit poisoning and 2022 video piracy papers. `cv-zh.pdf` and `cv-short-zh.pdf` are their Chinese versions (`tools/cv/cv-zh.tex`, `tools/cv/cv-short-zh.tex`): same layout and entries; paper titles, author names and venues stay in English and the Chinese wording follows the homepage's Chinese text. When an entry changes, change all four sources. The Chinese versions need the `xeCJK` package (`tlmgr install xecjk`). The CJK fonts are downloaded separately and are not committed:

```sh
cd tools/cv
mkdir -p fonts
curl -L -o fonts/NotoSerifJP-Regular.otf https://github.com/notofonts/noto-cjk/raw/main/Serif/SubsetOTF/JP/NotoSerifJP-Regular.otf
xelatex cv.tex && cp cv.pdf ../../cv.pdf
xelatex cv-short.tex && cp cv-short.pdf ../../cv-short.pdf
# Chinese versions: Noto Serif SC, regular and bold
for w in Regular Bold; do curl -L -o fonts/NotoSerifSC-$w.otf https://github.com/notofonts/noto-cjk/raw/main/Serif/SubsetOTF/SC/NotoSerifSC-$w.otf; done
xelatex cv-zh.tex && cp cv-zh.pdf ../../cv-zh.pdf
xelatex cv-short-zh.tex && cp cv-short-zh.pdf ../../cv-short-zh.pdf
```

## Local preview

```sh
python3 -m http.server 8000   # then open http://localhost:8000/
```

## Deploying

Push the files above to the root of the `y0urOy/y0urOy.github.io` repository. Do not publish the working folders `_qa/` and `_work/` if they are present. Update `<lastmod>` in `sitemap.xml` when the page changes. Then tell Bing (and the other IndexNow engines) about it; `0b2f628003867e1f60e48de72dda9000.txt` at the root is the IndexNow key file, keep it:

```sh
curl -s -o /dev/null -w '%{http_code}\n' -H 'Content-Type: application/json; charset=utf-8' https://api.indexnow.org/indexnow \
  -d '{"host":"y0uroy.github.io","key":"0b2f628003867e1f60e48de72dda9000","keyLocation":"https://y0uroy.github.io/0b2f628003867e1f60e48de72dda9000.txt","urlList":["https://y0uroy.github.io/","https://y0uroy.github.io/?lang=zh"]}'
```

Design family: [shokuno5.github.io](https://shokuno5.github.io/) (IBM Plex Mono, 640px column), re-implemented from its documented values. Hugging Face glyph from Simple Icons (CC0-1.0).
