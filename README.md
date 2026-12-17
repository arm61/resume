<center>
  <a href="https://nbviewer.org/github/arm61/arm_cv/blob/main/resume.pdf">
    <img src="https://img.shields.io/badge/cv-pdf-blue.svg?style=flat" alt="Open CV"/>
  </a>
</center>

## Adding papers and talks

Publications and presentations live in `data/publications.yml` and `data/presentations.yml`.
Add an entry there, then run `python3 generate.py` (needs `pip install pyyaml`) to regenerate
`resume/publications.tex` and `resume/presentations.tex`. The GitHub Action runs this automatically
before building the PDF. Do not edit the two generated `.tex` files by hand.
