# Did Professional Policing Reduce Crime?

Group A14's replication of Figure 4, panel (b.1) "Robbery, Treated", from
Bindler and Hjalmarsson (2021), and the slides for our 12-minute presentation
of the paper.

> Bindler, A. and Hjalmarsson, R. (2021) 'The impact of the first professional
> police forces on crime', *Journal of the European Economic Association*,
> 19(6), pp. 3063–3103. doi:
> [10.1093/jeea/jvab011](https://doi.org/10.1093/jeea/jvab011).

The authors wrote their analysis in Stata; we translated the code behind panel
(b.1) into R. The panel is an event study of monthly robbery trials at the Old
Bailey, 1821–1837, in the area within 4 miles of Charing Cross, around the
founding of the Metropolitan Police in September 1829. In the presentation it
is our worked example of the paper's difference-in-differences (DD) and
event-study design.

## Result

The R code reproduces the paper's DD estimate for robbery: −1.032 (robust
s.e. 0.219), about one fewer trial a month in the treated area, or roughly 40%
of its pre-reform mean of 2.59. In the event study no pre-reform year is
significant at 5%, so parallel trends is plausible. Robbery drops in the first
year of the Met and stays below zero in all eight post-reform years.

## Files

| File | Purpose |
| --- | --- |
| `Econometrics_Slide_A14 copy.pptx` | Presentation deck. Slides 8–11 present the DD estimate, the event study and the replicated figure in this repository. |
| `Replication.rmd` | Final replication. Renders to `Replication.pdf`. |
| `figure4b1.qmd` | Draft and test version. Each R chunk starts with the Stata lines it translates, labelled with their do-file line numbers, and `stopifnot()` checks compare the results with the published numbers. Renders to `figure4b1.html`. |
| `methodology.md` | Notes on the DD and event-study models, robust standard errors and how to read the figure. |
| `script_methodology.md` | Speaker script for the data and methodology part of the presentation. |
| `output/figure4_robbery_1.pdf` | The replicated figure, written by `figure4b1.qmd`. |
| `output/dd_table.png` | The DD regression table, written by `Replication.rmd`. |
| `ab_rh_police_and_crime_jeea_data/` | The authors' replication package: data, `ab_rh_police_and_crime_jeea.do` and `readme.pdf`. Treat as read-only. |
| `jvab011.pdf` | The paper. |
| `jvab011_bindler_hjalmarsson_police_and_crime_final_online_appendix.pdf` | Online appendix. |
| `jvab011_bindler_hjalmarsson_police_and_crime_jeea_teachingslides.pdf` | The authors' teaching slides. |



## Translation notes

The figure comes from the `figure4` block of `ab_rh_police_and_crime_jeea.do`
(lines 334–524). The DD estimate printed on it comes from the `table3` block
(lines 717–773).

- Stata's `, r` option gives HC1 robust standard errors. In R they come from
  `sandwich::vcovHC(fit, type = "HC1")`, and 95% intervals use
  `qt(0.975, df.residual(fit))`, as Stata's `parmest` does.
- Event years run from September to August, because the Met started in
  September 1829. Bin 9 (September 1828 to August 1829) is the omitted
  reference year, so event time is t = bin − 9.
- The DD label on the figure uses the estimate from Table 3, panel B,
  column (1): −1.032 (s.e. 0.219). The do-file hard-codes s.e. 0.129, which
  also appears on the published figure; 0.129 is the uncertain-area
  coefficient in the same column.
