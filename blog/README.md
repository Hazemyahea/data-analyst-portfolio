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
3. Add a `<li>` block at the top of the Posts list in `index.html`.
4. Commit and push. The post is live at `/blog/posts/YYYY-MM-DD-short-title.html` after Pages rebuilds.
