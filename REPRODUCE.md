# How this repository was made

The code that builds this repository was written with AI tools. No model output is used as legal text.

1. `python fetch.py`: every Internal Revenue Bulletin issue from 1996, as PDF (`https://www.irs.gov/pub/irs-irbs/irbYY-NN.pdf`)
   and, from 2004, as a web page (`https://www.irs.gov/irb/YYYY-NN_IRB`), with curl. Nothing fetched here. data/index.json
   records each file's URL, sha256 and fetch time.
2. `python -X utf8 build.py items`: each issue's items, split at their headings ("Rev. Proc. 2024-1"), from the web page
   or, before 2004, the PDF's text layer (PyMuPDF 2.0); an item printed
   again in a later issue keeps its first printing; the effective-date sentence and the "is superseded/modified" lines
   read by pattern.
3. `python -X utf8 build.py repo <out> --today 2026-11-09`: one commit per item with git fast-import, then this
   documentation.
