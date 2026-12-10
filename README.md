# judemwenda.com

Personal academic site of Jude Mwenda, built on [al-folio](https://github.com/alshedivat/al-folio) (v1.2) with Jekyll and deployed to GitHub Pages at <https://judemwenda.com>.

| Remote     | URL                                      | Purpose                    |
| ---------- | ---------------------------------------- | -------------------------- |
| `origin`   | `git@github.com:jmwenda/al-folio.git`    | this site (push here)      |
| `upstream` | `git@github.com:alshedivat/al-folio.git` | theme updates (fetch only) |

Work on `master`. Every push to `master` runs the **Deploy site** workflow, which builds the site and publishes it to the `gh-pages` branch.

## Where things live

| What                     | File / folder                                      |
| ------------------------ | -------------------------------------------------- |
| Name, URL, site settings | `_config.yml`                                      |
| Bio and profile photo    | `_pages/about.md`, `assets/img/prof_pic.jpg`       |
| Email / GitHub links     | `_data/socials.yml`                                |
| Publications             | `_bibliography/papers.bib`                         |
| Projects                 | `_projects/*.md`, images in `assets/img/projects/` |
| News items               | `_news/*.md`                                       |
| Teaching table           | `_pages/teaching.md`                               |
| CV (PDF link)            | `_pages/cv.md`                                     |
| Custom domain            | `CNAME`                                            |

## Run locally

Needs Ruby 3.3 (not the macOS system Ruby 2.6) via rbenv:

```bash
rbenv local 3.3.5            # once; matches .ruby-version
gem install bundler -v 4.0.6 # once
bundle install
bundle exec jekyll serve     # http://localhost:4000
```

Or with Docker, no Ruby needed:

```bash
docker compose up            # http://localhost:8080
```

## Updating the site

```bash
git checkout master
git pull origin master
# edit files, then preview:
bundle exec jekyll serve

git add -A
git commit -m "Describe the change"
git push origin master
```

Check the **Actions** tab on GitHub: the _Deploy site_ run should go green in a few minutes, then the change is live.

## Pulling in al-folio updates

Merge tagged releases, not `upstream/main` (that is the maintainers' work in progress).

```bash
git fetch upstream --tags
git tag --sort=-creatordate | head -3   # is there anything newer than v1.2?

git checkout -b upgrade-vX.Y master
git merge vX.Y
```

Resolving conflicts:

- **Sample content we removed** (Einstein projects, posts, books, `_teachings`, people/repositories pages) shows up as "deleted by us". Keep it deleted: `git rm <file>`.
- **`_config.yml`, `_pages/*.md`, `_data/socials.yml`, `README.md`**: keep our values, but copy in any new settings upstream added.
- **`.github/workflows/*.yml`**: take upstream's version, then re-check `ruby-version` is `"3.3"` (not a pinned patch like `3.3.5`; see Troubleshooting).

```bash
git commit
bundle exec al-folio upgrade audit      # al-folio v1.x upgrade checker
bundle exec jekyll serve                # check everything locally

git checkout master
git merge upgrade-vX.Y
git push origin master
```

## Troubleshooting

- **Deploy fails at "Setup Ruby" with `Unavailable version 3.3.x`**: GitHub runners only ship the latest patch of each Ruby series. Use `ruby-version: "3.3"` in the workflows.
- **`bundler: command not found: jekyll` locally**: `bundle install` didn't finish or ran under system Ruby. Check `ruby -v` shows 3.3.x.
- **Failing upstream-only workflows** (_Integration tests_, _Visual regression_, _Upgrade contract checks_, _Render a CV_, _Copilot Setup Steps_) test al-folio's sample content and don't affect the deploy. They can be ignored or deleted from `.github/workflows/`.
