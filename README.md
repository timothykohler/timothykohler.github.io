# timothykohler.github.io

Source for my academic website, <https://timothykohler.github.io>. It is built with Jekyll (based on the [AcademicPages](https://github.com/academicpages/academicpages.github.io) template) and published automatically by GitHub Pages when changes are pushed to `master`.

## Common updates

| To change… | Edit |
|---|---|
| Papers, chapters, working papers, policy reports | `_data/research.yml` (instructions at the top of the file) |
| Co-author website links | `_data/coauthors.yml` |
| Home page text and "Recent work" | `_pages/about.md` |
| Useful resources | `_pages/usefulresources.md` |
| Sidebar (photo, affiliations, social links) and site description | `_config.yml` (the `author:` section) |
| Top menu | `_data/navigation.yml` |

### Adding a paper

Copy an existing entry in `_data/research.yml` into the right section and edit it. You can add an `abstract:` (shown as a collapsible toggle) and `links:` (shown as buttons, e.g. slides, policy brief, media coverage, replication files). When a working paper is published, move it to `journal_articles` and keep the working paper as a `links:` item labelled "Working paper version".

### Updating the CV

1. Put the new PDF in `files/`.
2. Update the file name in three places: `_data/navigation.yml`, `author.cv` in `_config.yml`, and `redirect_to` in `_pages/cv.md`.

Tip: keeping one fixed name (e.g. `files/kohler-cv.pdf`) and just overwriting the file means you never need step 2.

## Previewing locally

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>.
