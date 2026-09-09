# Scope: a cluster-aware confidence interval for Krippendorff's alpha

Prepared 9 September 2026 for a colleague's request that the calculator handle "multi-level" inter-rater reliability, read as coded units nested inside clusters (organizations, schools, documents, interviews). Not started; awaiting the decisions at the end.

## The problem in one paragraph

When units are nested, the point estimate of alpha is fine. Alpha describes the coincidence matrix, and nothing about that description assumes the units are independent. The confidence interval is wrong. The calculator resamples items as if each were an independent draw, so with strong within-cluster dependence the interval is too narrow, sometimes badly. The fix is to resample clusters rather than items, keeping every unit from each drawn cluster together. That is the pairs cluster bootstrap (Cameron & Miller, 2015).

## What changes

Only the interval. Alpha, Fleiss, Cohen, per-code alpha, percent agreement, the per-item view, and the queue are untouched.

### Input

A Cluster row in the grid, switched on with a checkbox beside the Reference checkbox. Free-text labels, matched case-insensitively. On import, a row or column named Cluster, Group, Site, Org, Organization, School, Document, or Case becomes the Cluster row, the same way Analyst or Key becomes the Reference row. A blank label makes that item its own cluster, so an unlabeled grid reduces to the item bootstrap the calculator has now.

### Estimator

One new function beside `bootstrapCI` in `src/lib/irr.js`. Group the usable items by cluster label. Draw G clusters with replacement, where G is the number of distinct clusters. Concatenate their items and compute alpha. Two thousand draws, percentile interval, fixed seed, exactly as now. When every cluster is a singleton, fall through to the existing function so the two paths are bit-for-bit identical in that case, which is also the first test.

### Display

The alpha card's sub-line becomes "95% CI [a, b], 2,000 bootstrap draws over 38 clusters." When clusters are present, also show the item-bootstrap interval on a second line, labeled as what the interval would be if the items were treated as independent. The ratio of the two widths is the whole lesson, and a teaching tool should make it visible rather than hide the naive number.

The Markdown report gets the cluster count, both intervals, and a methods sentence. The CSV export gets the Cluster row.

## The few-clusters problem, which is the real content

The pairs cluster bootstrap undercovers when there are few clusters. Cameron, Gelbach, and Miller (2008) show this for regression coefficients, and their remedy, the wild cluster bootstrap, needs a residual structure that alpha does not have, so it does not transfer directly. What transfers is the discipline: the number of clusters is the number that matters, and a bootstrap over five organizations is a bootstrap over five things. The house standard in `research-pipeline/Multilevel_CrossNational_Standards.md` treats roughly thirty clusters or fewer as few, and this tool should say the same thing in the same place.

Proposed bands, all shown beside the interval:

- Fewer than 5 clusters: no interval. Show "too few clusters for an interval; the point estimate stands on its own."
- 5 to 29 clusters: interval shown with "few clusters; treat the bounds as rough."
- 30 or more: interval shown without comment.

A delete-one-cluster jackknife would give a second, cruder variance estimate for the middle band. Left out of the first version; the bands and the visible naive interval do most of the work.

## What this does not address

It is still alpha. If the raters also vary by cluster, with different coders at different sites, the design is crossed or nested in the raters as well, and that is a generalizability-theory question this tool cannot answer. Worth one sentence in the About text so nobody reads the clustered interval as more than it is.

## Verification

Extend `scripts/irr-verify/`:

- Hand check: singleton clusters reproduce the item bootstrap exactly.
- Hand check: one cluster yields no interval.
- Property check: simulate grids with strong within-cluster agreement structure; the clustered interval must be wider than the naive one on every replicate.
- Cross-tool: write the cluster bootstrap directly in R (resample cluster indices, recompute `kripp.alpha` with the forced general branch) and in Python (same, with the `krippendorff` package), compare bounds to the JavaScript within .03 at 6,000 draws, matching the tolerance already used for the item bootstrap. No package implements this for alpha, so the independent implementations are written for the purpose.

## Effort

Small. Roughly forty lines in `irr.js`, eighty in `irrUi.js`, sixty across the verification scripts, thirty of tests, plus the About paragraph. Half a day including the cross-tool run. Ships as version 1.1.0; Zenodo mints a new version DOI under the same concept DOI.

## Decisions needed

1. The bands. Five and thirty are proposed; the house standard supports thirty.
2. Show the naive interval alongside the clustered one. Proposed yes.
3. Unlabeled items become singleton clusters rather than being dropped. Proposed yes.
4. Jackknife for the middle band. Proposed not in 1.1.0.

## References

Cameron, A. C., Gelbach, J. B., & Miller, D. L. (2008). Bootstrap-based improvements for inference with clustered errors. *Review of Economics and Statistics, 90*(3), 414–427. https://doi.org/10.1162/rest.90.3.414

Cameron, A. C., & Miller, D. L. (2015). A practitioner's guide to cluster-robust inference. *Journal of Human Resources, 50*(2), 317–372. https://doi.org/10.3368/jhr.50.2.317
