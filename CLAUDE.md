# Blog — blog.sanket0x.com

Personal technical blog built with Hugo and the PaperMod theme.

## Stack

- **Hugo** static site generator (config: `hugo.yaml`)
- **PaperMod** theme (git submodule at `themes/PaperMod`)
- **Giscus** for comments (GitHub Discussions-backed)
- Hosted at `https://blog.sanket0x.com/`

## Project structure

```
content/posts/    — blog posts (markdown with YAML frontmatter)
layouts/          — custom partials and shortcodes (override PaperMod)
assets/css/extended/ — custom CSS (fonts, images, overrides)
static/images/    — post images
archetypes/       — new-post template
.github/workflows/ — auto-creates Giscus discussion on new post push
```

## Writing a new post

1. Create `content/posts/<slug>.md`
2. Use YAML frontmatter: `title`, `date`, `slug`, `description`, `summary`, `categories`, `draft`
3. Place images in `static/images/` and reference as `/images/<filename>`
4. Permalinks are `/:slug/` (defined in `hugo.yaml`)

## Local development

```sh
hugo server -D   # serves at localhost:1313, -D includes drafts
```

## Custom shortcodes

- `{{</* github repo="user/repo" */>}}` — GitHub repo embed
- `{{</* gist id="..." */>}}` — GitHub Gist embed

## CI/CD

- **create-giscus-discussion.yml** — when a new post is pushed to `main`, a GitHub Discussion is auto-created for Giscus comments

## Conventions

- Post filenames use kebab-case matching the slug
- Image filenames are prefixed with the post slug
- Categories are lowercase (e.g., `golang`)
- No RSS output (disabled in `hugo.yaml`)
