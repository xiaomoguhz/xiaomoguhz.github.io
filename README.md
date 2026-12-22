# xiaomoguhz.github.io

Personal academic homepage of Junjie Wang (王俊杰), hosted on GitHub Pages.
Pure static site (no build step), visually inspired by the light version of
[Minimal Light](https://github.com/yaoyao-liu/minimal-light): a compact author
sidebar on the left and content on the right, with a
reverse-chronological "Recent News" timeline. English only.

Live: https://xiaomoguhz.github.io

## Layout

```
index.html       # sidebar + About / News / Experience / Publications / Honors
style.css        # light-only two-column layout, Crimson Pro, blue links, responsive
image/
  avatar.png     # profile photo
```

Social icons use Font Awesome 6 (loaded via CDN); no local assets needed.
Crimson Pro is loaded from Google Fonts, with serif fallbacks and system fonts
for interface labels. The site stays light even when the system prefers dark mode.
GitHub star badges use Shields.io dynamic JSON badges to read `stargazers_count`
from the GitHub repository API, with `cacheSeconds=3600`. Counts update automatically.

## Maintenance

- **Avatar** uses `image/avatar.png`. The circular photo displays at 158px on desktop and 78px beside the name on phones. Square, >=400px recommended.
- For **Recent News**, keep the latest four `<p>` items directly inside `<div class="news">` and older items inside `<details class="older-news">`, in reverse order. Use a `<time class="date" datetime="YYYY-MM">Mon Year</time>` followed by a `<span>` for the text. Link paper names to their publication IDs.
- In **Publications**, add or remove `<div class="pub">` blocks under each `pubgroup`. Set each thumbnail’s width and height attributes to its source dimensions so the frame reserves space before loading. The figure sets the frame height. DyToK uses a slightly taller 3:1 display ratio. Place `.venue` after the image inside `.thumb` so the badge sits on the upper-left edge of the frame. Titles link to the paper. On phones the figure follows the text. Each Code link has a linked Shields.io star badge for the same repository. GDeCLIP leads the visual-perception group with the label `TPAMI 2026 · Accepted`.
- In **Navigation**, keep the About, News, Experience, Publications, and Honors links in the same order as their headings. The navigation highlights the current section and moves above the content on smaller screens.
- **Experience**: place `Research Intern` on the left and `Supervised by` on the right of the same row, without parentheses. Stack them on phones. Link supervisor names to confirmed personal homepages when available.
- **News dates**: the GDeCLIP acceptance month (October 2026) follows the author's update. Older entries were filled with the usual decision month of each venue; verify against actual notification dates.

## Local preview

```bash
cd xiaomoguhz.github.io
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)

The user-pages repo is named `xiaomoguhz.github.io`; pushing to `main` triggers
an automatic Pages build, live at https://xiaomoguhz.github.io within a minute or two.
