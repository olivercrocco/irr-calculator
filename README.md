# Inter-Rater Reliability Calculator

A browser-based calculator for inter-rater reliability with any number of raters, items,
and codes. Use it at [olivercrocco.com/irr-calculator](https://olivercrocco.com/irr-calculator),
or open `dist/irr-calculator-offline.html` from a local file with no network.

It reports Krippendorff's alpha at the nominal, ordinal, or interval level with a seeded
bootstrap 95% confidence interval, Fleiss's kappa where every item has the same number of
raters, Cohen's kappa for every pair of raters, a per-code alpha (one code against all
others), and mean pairwise percent agreement. An optional reference row (an existing coding,
an expert's codes, or an answer key) gives each rater's kappa against it and the kappa of the
most common code across raters against it. Items are sorted by agreement into an
adjudication queue. Blank cells are tolerated by alpha and reported for the estimators that
cannot use them. Data can be typed, pasted from a spreadsheet, or imported from CSV, and the
results export as Markdown or CSV. Everything runs in the browser; nothing is sent anywhere.

## Layout

- `src/lib/irr.js`: the estimators, as pure functions with no DOM, so they run under Node.
- `src/lib/irrUi.js`: the browser controller.
- `src/components/irr-app.html`, `src/styles/irr.css`: markup and styles.
- `scripts/build-irr-standalone.mjs`: inlines the sources into one offline HTML file.
- `scripts/irr-verify/`: the cross-tool verification (see its README).
- `dist/irr-calculator-offline.html`: the built offline copy.

## Verification

The estimators reproduce hand-derived cases and the worked example in Krippendorff (2011),
and on 240 randomly generated grids with two to eight raters, with and without missing
values, they match the R packages irr and irrCAC and the Python package krippendorff cell by
cell. The run also documented a defect in `irr::kripp.alpha` (irr 0.84.1) on complete grids
with three or more raters; `scripts/irr-verify/README.md` explains it.

```bash
node scripts/irr-verify/test.mjs          # hand-derived checks
scripts/irr-verify/run.sh                 # full R and Python comparison
node scripts/build-irr-standalone.mjs dist/irr-calculator-offline.html
```

## Citing

Crocco, O. S. (2026). *Inter-rater reliability calculator* (Version 1.0.0) [Computer software].
https://olivercrocco.com/irr-calculator

## References

Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement, 20*(1), 37–46. https://doi.org/10.1177/001316446002000104

Fleiss, J. L. (1971). Measuring nominal scale agreement among many raters. *Psychological Bulletin, 76*(5), 378–382. https://doi.org/10.1037/h0031619

Hayes, A. F., & Krippendorff, K. (2007). Answering the call for a standard reliability measure for coding data. *Communication Methods and Measures, 1*(1), 77–89. https://doi.org/10.1080/19312450709336664

Krippendorff, K. (2011). *Computing Krippendorff's alpha-reliability*. University of Pennsylvania, Annenberg School for Communication. https://repository.upenn.edu/items/034a6030-c584-4d14-9d3d-7b7e8d16df20

Krippendorff, K. (2019). *Content analysis: An introduction to its methodology* (4th ed.). SAGE.

Zapf, A., Castell, S., Morawietz, L., & Karch, A. (2016). Measuring inter-rater reliability for nominal data: Which coefficients and confidence intervals are appropriate? *BMC Medical Research Methodology, 16*, Article 93. https://doi.org/10.1186/s12874-016-0200-9

## Funding

This calculator came out of the redesign of LHRD 7923, Advanced Mixed Methods Research, supported
by a Course Integration Award from the AI Workforce Transformation Initiative of the School of
Leadership & Human Resource Development at Louisiana State University.

## License

MIT. See `LICENSE`.
