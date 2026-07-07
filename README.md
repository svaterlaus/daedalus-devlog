# Daedalus Protocol Devlog

Public devlog for **Daedalus Protocol** (a 2D co-op space sim), built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, deployed to GitHub Pages at [devlog.daedalusprotocol.com](https://devlog.daedalusprotocol.com).

## Writing a new post

```bash
hugo new content posts/my-post-title.md
```

Edit the new file under `content/posts/`, write your update in Markdown, then flip the front matter to publish it:

```yaml
---
title: "My Post Title"
date: 2026-07-06
draft: false
---
```

Anything with `draft: true` (the default) won't be published. Commit and push to `main` — GitHub Actions builds and deploys the site automatically (see `.github/workflows/hugo.yaml`).

## Local preview

Requires the [extended Hugo binary](https://gohugo.io/installation/).

```bash
hugo server -D
```

Then open [http://localhost:1313/](http://localhost:1313/). `-D` includes draft posts in the preview.

## Comments

Comments are powered by [Giscus](https://giscus.app/), backed by this repo's GitHub Discussions. No moderation queue beyond GitHub's own — anyone with a GitHub account can comment.

## Email subscriptions

The `/subscribe/` page embeds an [EmailOctopus](https://emailoctopus.com/) signup form. The embed snippet lives in `layouts/shortcodes/subscribe.html`; update it there if the form is recreated.

## First-time setup checklist

These are one-time, manual steps outside of this repo:

- [x] Create the public GitHub repo `svaterlaus/daedalus-devlog`, push this code to it.
- [x] Enable **Discussions** on the repo, create an "Announcements" category.
- [x] Install the [Giscus GitHub App](https://github.com/apps/giscus) on the repo.
- [ ] Generate config at [giscus.app](https://giscus.app/), copy `data-repo-id` / `data-category-id` into `hugo.yaml` (`params.giscusRepoId` / `params.giscusCategoryId`).
- [ ] Create an EmailOctopus account + list, build an embedded signup form, copy the embed snippet into `layouts/shortcodes/subscribe.html`.
- [ ] In repo Settings → Pages, set Source to "GitHub Actions".
- [ ] Add a DNS `CNAME` record: `devlog.daedalusprotocol.com` → `svaterlaus.github.io`.
- [ ] Once the cert issues, enable "Enforce HTTPS" in Pages settings.

## Repository layout

```
content/           Markdown posts and pages
layouts/           Overrides/extensions on top of the PaperMod theme
  partials/        comments.html (giscus), extend_head.html, extend_footer.html
  shortcodes/      subscribe.html (EmailOctopus embed)
assets/css/extended/  Custom CSS loaded on top of PaperMod
themes/PaperMod/   Theme (git submodule)
static/            Static files copied as-is (CNAME, favicons, etc.)
.github/workflows/ CI build + deploy to GitHub Pages
```

