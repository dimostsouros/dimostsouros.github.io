# dimostsouros.github.io

Source of my academic website, https://dimostsouros.github.io, built with Jekyll on the
[academicpages](https://github.com/academicpages/academicpages.github.io) template
(itself based on Minimal Mistakes, MIT License). GitHub Pages rebuilds the site on every push to `master`.

## Where things are

- `_pages/about.md`: homepage; `_pages/cv.md`: CV page; `_data/navigation.yml`: top menu
- `_config.yml`: site settings and sidebar profile
- `_publications/`: one Markdown file per publication (listed newest first by `date`)
- `_talks/`: one Markdown file per talk; text before `<!--more-->` is shown on the Talks list
- `files/`: PDFs and slides, served at `https://dimostsouros.github.io/files/<name>`
- `files/Tsouros_CV.pdf`: public CV shown on `/cv/` (replace this file to update it)
- `markdown_generator/pubsFromBib.py`: generates publication pages from `mypublications.bib`

## Run locally

```
bundle install
bundle exec jekyll serve
```
