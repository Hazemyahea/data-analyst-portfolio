# Blog

A static blog section of the portfolio, served by GitHub Pages. No build step, no backend: the HTML files are the site.

## Files

- `index.html` — the post list. Add one `<li>` block per post, newest first.
- `posts/` — one HTML file per post.
- `posts/_template.html` — starting point for a new post. Not linked from the site.
- `../assets/style.css` — the shared stylesheet for the portfolio and the blog.

## Adding a post

1. Copy `posts/_template.html` to `posts/YYYY-MM-DD-short-title.html`.
2. Edit the title, date, summary and body in the copy.
3. Fill in the share tags in the copy: the canonical link, `og:url`, `og:image`,
   `twitter:image` and `article:published_time`. They use the full URL
   `https://hazemyahea.github.io/data-analyst-portfolio/...`, not a relative path.
4. Add a `<li>` block at the top of the Posts list in `index.html`.
5. Commit and push. The post is live at `/blog/posts/YYYY-MM-DD-short-title.html` after Pages rebuilds.

## Share images

Every page carries Open Graph and Twitter card tags, so a shared link shows a
card with a picture instead of a bare link.

- `assets/og-default.png` — the site card, used by the home page and this index.
- `assets/og-post-<slug>.png` — one card per post, with the post's own title.

Both are 1200x630 PNGs. A post card is the cream background, the post title,
its one-line summary and the domain. Add a new one for each post and point that
post's `og:image` and `twitter:image` at it.
