# Pockit final delivery report

This folder contains the final report and its source.

- `final-delivery-report.pdf` is the compiled final report.
- `final-delivery-report.tex` is the editable LaTeX source.

## Build

Run from this folder with XeLaTeX and `latexmk` installed:

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error final-delivery-report.tex
```

The report includes selected screenshots and the current repository copies of the requirements, design, sprint plan, feature contracts, test specifications and lab reports. Keep those source files in their current relative locations when compiling.

## Status

The PDF is complete as a document. It labels local rehearsal results separately from historical deployment evidence and lists unverified checks. Part E links the team’s video.
