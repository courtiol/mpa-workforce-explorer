# MPA Workforce Explorer

An interactive page to explore the estimates of the workforce of marine protected areas (MPAs): the current workforce,
and the workforce needed to protect 30% of the ocean, choice by choice.

**Open it here:** the GitHub Pages site of this repository (Settings › Pages shows its address).

The estimates come from the R package MPAworkforce, which accompanies the manuscript "Mind the Gap: A critical
workforce shortage for protecting the ocean". These are working results: the numbers may change before publication.

The page is a single HTML file (`index.html`) with all its data inside; it can also be downloaded and opened in any
web browser, offline. It is rebuilt from the package with `make site`.

The tables behind the page are in `tables/` (MS-Excel files exported by the vignettes of the package; means and bounds
of the 95% confidence intervals, unrounded):

- `table_current_workforce.xlsx`: the current workforce (total and in-site-focused personnel), as observed or with
  existing sites staffed as Blue Parks, and checks of robustness;
- `table_figS6.xlsx`: the current workforce under other definitions of sites, distributions of staffing and
  proportions of unstaffed sites (figure S6 of the manuscript);
- `table_projections.xlsx`: the projections for 30% of the ocean (one sheet per analysis; the sheet "Best estimates"
  holds every combination of choices, without confidence interval).
