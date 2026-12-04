# Enormous Night

Personal site for Steve Arrants at https://enormousnight.com. Custom Jekyll, no theme gem, hosted on GitHub Pages.

## Set Up the Repository

The repository `stevearrants/enormousnight` already exists and serves enormousnight.com.

1. Delete `index.md` from the repository. It conflicts with `index.html`.
2. Copy every file in this folder into the repository root, replacing `_config.yml`, `about.md`, `README.md`, and `CNAME`. Push to `main`.
3. In the repository, open **Settings > Pages**. Confirm **Source** is **Deploy from a branch**, branch `main`, folder `/ (root)`, and **Custom domain** is `enormousnight.com`.

## Point the Domain at GitHub Pages

At your domain registrar, replace any existing records for `enormousnight.com` with these:

| Type  | Host | Value                  |
|-------|------|------------------------|
| A     | @    | 185.199.108.153        |
| A     | @    | 185.199.109.153        |
| A     | @    | 185.199.110.153        |
| A     | @    | 185.199.111.153        |
| AAAA  | @    | 2606:50c0:8000::153    |
| AAAA  | @    | 2606:50c0:8001::153    |
| AAAA  | @    | 2606:50c0:8002::153    |
| AAAA  | @    | 2606:50c0:8003::153    |
| CNAME | www  | stevearrants.github.io |

After DNS resolves (minutes to a few hours), return to **Settings > Pages** and select **Enforce HTTPS**.

The site already answers at enormousnight.com, so DNS may already point at GitHub. If another repository currently holds the custom domain, remove it from that repository's Pages settings first.

## Turn On Comments (Giscus)

1. In the repository, open **Settings > General > Features** and select **Discussions**.
2. In **Discussions**, create a category named `Comments` with the **Announcement** format. Only you can open new threads; readers can reply.
3. Install the Giscus app: https://github.com/apps/giscus. Give it access to `enormousnight` only.
4. Go to https://giscus.app, enter `stevearrants/enormousnight`, and pick the `Comments` category.
5. Copy `data-repo-id` and `data-category-id` from the generated script into `_config.yml` under `giscus:`.

Comments stay hidden until both IDs are filled in. To turn comments off for one post, add `comments: false` to its front matter.

## Write a Post

Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`:

```markdown
---
title: The Title
subtitle: Optional line under the title
tags: [essays, photography]
image: /assets/img/2026/heron.jpg   # optional lead photo
image_alt: A heron standing in shallow water at dusk
image_caption: Shelburne Bay, November.
---

First paragraph. The home page uses it as the excerpt.

More text.
```

Tag names in use so far: `notes`. Keep tags lowercase and reuse them; each one becomes a section on the Tags page.

### Poems

Add `{: .poem}` on the line directly under the poem's paragraph to keep its line breaks:

```markdown
First line of the poem
second line
third line
{: .poem}
```

Put a blank line between stanzas, and add `{: .poem}` under each stanza.

### Photos

Put images in `assets/img/YYYY/`. Resize to about 1600 pixels wide before you commit. Always give `image_alt`.

### Drafts

Put unfinished posts in `_drafts/` without a date in the file name. GitHub Pages does not publish them.

## Preview Locally (Optional)

```bash
bundle install
bundle exec jekyll serve --drafts
```

Open http://localhost:4000.

## Change Things

| To change            | Edit                              |
|----------------------|-----------------------------------|
| Title, tagline, intro | `_config.yml`                    |
| Menu                 | `navigation:` in `_config.yml`    |
| Social links         | `links:` in `_config.yml`         |
| Colors and type      | `assets/css/site.css`, top of file |
| About text           | `about.md`                        |

The off-white theme is the default. Readers can switch to the night theme; the choice is saved in their browser.

## Files

```
_config.yml          Site settings
CNAME                Custom domain
index.html           Home page, 10 posts per page
archive.html         All posts by year
tags.html            All posts by tag
links.html           Substack, social, RSS, email
about.md             About page
404.html             Not found page
_layouts/            default, post, page
_includes/           head, header, footer, giscus
_posts/              Published posts
assets/css/site.css  All styles
assets/js/site.js    Theme toggle and comments loader
assets/img/          Favicon and post images
```
