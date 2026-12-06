# yejiniemich.github.io

Personal website of Yejin Kang — https://yejiniemich.github.io/

Plain static HTML, no build step. `.nojekyll` disables Jekyll on GitHub Pages.

## Pages (tabs)

- `index.html` — Home (bio, contact, recent news)
- `publications.html` — Published papers and preprints
- `presentations.html` — Conference presentations
- `awards.html` — Awards & Honors (graduate and undergraduate)
- `service.html` — Teaching assistant experience, leadership and service
- `teaching.html` — old address; it only redirects to `service.html` and can be deleted
- `css/style.css` — all styling; palette variables at the top
- `img/profile.jpg` — profile photo

All content on the tabs follows the CV.

## How to update

- **New paper / presentation / course:** copy one `<div class="paper">…</div>` block in the matching page and edit it.
- **New award:** copy one `<li class="news-item">…</li>` block in `awards.html`.
- **New news item:** copy one `<li class="news-item">…</li>` block in "Recent News" in `index.html`.
- **New tab:** copy an existing page (for example `service.html`), then add one `<li><a …>` line to the nav in every page.

Layout based on [cd-hong.github.io](https://cd-hong.github.io), which builds on [Daniel R. Jiang's template](https://github.com/danielrjiang/drj-webpage-design).
