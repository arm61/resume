<center>
  <a href="https://nbviewer.org/github/arm61/arm_cv/blob/main/resume.pdf">
    <img src="https://img.shields.io/badge/cv-pdf-blue.svg?style=flat" alt="Open CV"/>
  </a>
</center>

## Adding papers and talks

Publications are read from the group website's
[`_data/publications.yml`](https://github.com/scams-research/scams-research.github.io/blob/main/_data/publications.yml),
so add new papers there. Presentations live in `data/presentations.yml` in this repository.

Run `python3 generate.py` (needs `pip install pyyaml`) to regenerate `resume/publications.tex` and
`resume/presentations.tex`; pass a path (`python3 generate.py ../scams-research.github.io/_data/publications.yml`)
to use a local copy instead of the version on GitHub. The GitHub Action runs this automatically before
building the PDF. Do not edit the two generated `.tex` files by hand.
