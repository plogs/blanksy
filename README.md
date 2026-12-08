# blanksy
Leave no trace

Hugo source for https://blanksy.org (theme: [hugo-paper](https://github.com/nanxiaobei/hugo-paper),
a git submodule in `themes/paper`).

Two folders, one GitHub repo:

| Folder           | Branch        | What it is                                    |
|------------------|---------------|-----------------------------------------------|
| `blanksy.org.src` | `hugo-source` | this source; edit here                        |
| `blanksy.org`     | `master`      | generated site served by GitHub Pages; don't edit |

## Preview

    hugo server -D          # or ./.run.hugo; open http://localhost:1313/

## Write a post

    ./.mknewpost my post title      # creates content/posts/my-post-title.md (draft: true)

Edit the file, set `draft: false`, and set `weight:` (lower numbers are listed
first on the homepage). The homepage summary is the first ~220 characters of the post.

To end a post with a small picture, put the image in `static/images/` and add:

    {{< post-art "my-picture.jpg" >}}

## Publish

    git add -A && git commit -m "New post"
    ./deploy.sh --dry-run   # optional: build and list what would change
    ./deploy.sh             # build, copy into ../blanksy.org, commit, ask before pushing

`deploy.sh` keeps a bundle of every build in `dist/` (git-ignored; delete old ones any time).

## Where things live

| Path                          | Purpose                                              |
|-------------------------------|------------------------------------------------------|
| `config.toml`                 | site settings, menu                                  |
| `content/posts/`              | posts                                                |
| `content/about/index.md`      | About page                                           |
| `layouts/index.html`          | homepage (image + post list)                         |
| `layouts/partials/head.html`  | theme head + Libre Baskerville font link             |
| `layouts/partials/footer.html`| footer                                               |
| `assets/custom.css`           | site CSS (font, JS-free phone nav, footer, post list) |
| `static/`                     | copied as-is: `images/`, `CNAME`                     |

Keep customizations out of `themes/` so the theme can be updated:

    git submodule update --init                 # after a fresh clone
    git -C themes/paper pull origin main        # update the theme, then test and commit
