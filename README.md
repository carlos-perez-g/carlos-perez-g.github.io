# carlos-perez-g.github.io

Personal academic website of Carlos J. Pérez, built with the
[Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template
and published with GitHub Pages at <https://carlos-perez-g.github.io>.

## Where to edit

| What | File |
|---|---|
| Home page (bio) | `_pages/about.md` |
| Research (papers, book) | `_pages/research.md` |
| Teaching | `_pages/teaching.md` |
| Sidebar (name, photo, affiliation, email, profile links) | `_config.yml`, section `author` |
| Menu at the top | `_data/navigation.yml` |
| Photo | `images/profile.jpg` |
| Colors and fonts | `_sass/_custom.scss` |
| PDFs (CV, papers) | put them in `files/`; they appear at `/files/<name>.pdf` |

Every push to `master` rebuilds the site (GitHub Actions, workflow `.github/workflows/jekyll.yml`).
