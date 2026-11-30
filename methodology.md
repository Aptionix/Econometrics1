## Data and areas

Our data come from the Proceedings of the Old Bailey, London's Central Criminal Court. The authors took every robbery, burglary and homicide trial from 1821 to 1837 and hand-coded where and when each crime happened. Each location is measured by its distance to Charing Cross, the centre of the Met's district.

Distance sorts crimes into four areas. The treated area lies within 4 miles. The control area lies beyond 7 miles, outside the Met. Between 4 and 7 miles is the uncertain area. It was inside the Met, but its larger divisions had the same number of officers, so police were less visible. Treatment there is weaker, so it gets its own estimate rather than blurring either group. The fourth area is the City of London. It sits well inside the 4-mile circle, so distance alone would call it treated. But it was excluded from the Met and created its own police in 1832, so it is a separate control area. Counting trials per area per month gives 4 areas, 17 years, 12 months: 816 observations.

## Difference-in-differences

The main method is difference-in-differences (DD). In its simplest form, with one treated group, one control group, one period before and one after:

$$
\hat\beta^{DD} = (\bar Y_{T,\text{post}} - \bar Y_{T,\text{pre}}) - (\bar Y_{C,\text{post}} - \bar Y_{C,\text{pre}})
$$

which is the causal effect of the introduction of the Met, 



The first bracket is the change in the treated area. It mixes the Met's effect with everything else that changed in London at the same time. The second bracket is the change in the control areas, which lived through the same London-wide changes but got no Met. Subtracting it removes the common changes and leaves the effect of the Met.

The paper runs this as a regression (equation 2), estimated separately for each crime type:

$$
\text{Trials}_{amy} = \beta_1 (\text{Treatment}_a \times \text{PostMet}_{my}) + \beta_2 (\text{Uncertain}_a \times \text{PostMet}_{my}) + \alpha_y + \alpha_m + \alpha_a + \varepsilon_{amy}
$$

- $\text{Trials}_{amy}$: the number of robbery trials for crimes committed in area $a$, month $m$, year $y$. One observation per area-month, 816 in total.
- $\text{Treatment}_a$: 1 for the area within 4 miles of Charing Cross (outside the City), 0 otherwise.
- $\text{Uncertain}_a$: 1 for the 4–7 mile area, 0 otherwise.
- $\text{PostMet}_{my}$: 1 from September 1829 onward, when the Met started, 0 before.
- $\beta_1$: the DD effect for the treated area. It measures how much the monthly number of robbery trials changed there after the Met, beyond the change in the control areas (beyond 7 miles, and the City).
- $\beta_2$: the same effect for the uncertain area. Giving it its own coefficient keeps a weakly treated area out of both the treated and the control group.
- $\alpha_y$: one dummy per calendar year, 1821–1837. It absorbs shocks common to all areas in a given year, such as changes in criminal law or the economy.
- $\alpha_m$: one dummy per calendar month. It absorbs seasonality.
- $\alpha_a$: one dummy per area. It absorbs permanent level differences. Before the reform the treated area averaged 2.59 robbery trials a month, the area beyond 7 miles 0.18. DD does not need these levels to be equal, only the gap between them to be stable.
- $\varepsilon_{amy}$: everything the model does not explain.

There is no separate Treatment or PostMet term. The area effects absorb Treatment, and the year effects absorb almost all of PostMet (all but September–December 1829).

For robbery, $\hat\beta_1 = -1.032$ (robust s.e. 0.219): about one fewer robbery trial a month in the treated area, roughly 40% of its pre-reform mean. $\hat\beta_2 = 0.129$ (s.e. 0.088) is not significant.

$\beta_1$ is the causal effect of the Met only under the parallel trends assumption. Let $Y^0$ be the number of trials that would have happened without the Met:

$$
E[Y^0_{T,\text{post}} - Y^0_{T,\text{pre}}] = E[Y^0_{C,\text{post}} - Y^0_{C,\text{pre}}]
$$

In words: without the Met, robbery in the treated area would have changed by the same amount as in the control areas. The control areas then show the path the treated area would have followed. The assumption fails if the treated area was already on a different path, or if something else hit only the treated area at the same time.

## Event study

DD alone is not enough, for two reasons.

1. It pools all pre-reform years into one average and all post-reform years into another. If robbery in the treated area was already falling relative to the control areas before 1829, DD would credit that fall to the Met. Parallel trends is assumed, not checked.
2. One number hides timing. It cannot tell an immediate and lasting effect from one that builds up slowly or fades away.

The event study replaces the single PostMet dummy with one dummy per year around the reform:

$$
\text{Trials}_{amy} = \sum_{t=-8,\, t \neq 0}^{8} \beta_{1t} (\text{Treatment}_a \times D^t_{my}) + \sum_{t=-8,\, t \neq 0}^{8} \beta_{2t} (\text{Uncertain}_a \times D^t_{my}) + \alpha_y + \alpha_m + \alpha_a + \varepsilon_{amy}
$$

- $D^t_{my}$: 1 if month $m$ of year $y$ falls in event year $t$. Event years run September to August, because the Met started in September 1829. $t = 1$ is September 1829 to August 1830, the first year of the Met. The two end years are uneven: $t = -8$ covers only January–August 1821, and $t = 8$ runs from September 1836 to December 1837.
- $t = 0$ is September 1828 to August 1829, the last year before the Met. It is left out and serves as the reference year.
- $\beta_{1t}$: the treated–control gap in year $t$, compared with the same gap in the reference year (after the fixed effects):

$$
\beta_{1t} = (\bar Y_{T,t} - \bar Y_{C,t}) - (\bar Y_{T,0} - \bar Y_{C,0})
$$

  Each $\beta_{1t}$ is a small DD of year $t$ against the same baseline year.
- Leads ($t < 0$): the Met cannot affect crime before it exists. Under parallel trends, these should be close to zero. They are a placebo test.
- Lags ($t > 0$): the effect of the Met in each year after the reform, showing its timing and persistence.
- $\beta_{2t}$: the same for the uncertain area, plotted in Figure 4(b.2). The fixed effects are the same as in the DD.

In total the model has 63 parameters (32 interactions plus the fixed effects) for 816 observations.

The authors use yearly rather than monthly dummies because robbery is rare: about 2.6 trials a month in the treated area before the reform. One coefficient per month would be mostly noise; a yearly coefficient averages twelve months. The cost is precision against detail. The authors note that with 2-year intervals the post-reform estimates become significant (footnote 22).

## Figure 4(b.1) and robust standard errors

Figure 4(b.1) plots the event-study coefficients $\hat\beta_{1t}$ for the treated area, for $t = -8$ to $8$. The vertical line marks the reference year. The dashed horizontal line from the reform onward is the DD estimate, $-1.032$. The lines above and below the dots are 95% confidence intervals:

$$
\hat\beta_{1t} \pm t_{0.975,\, n-k} \times \widehat{\text{se}}(\hat\beta_{1t})
$$

with $n - k = 816 - 63 = 753$ degrees of freedom, so the critical value is 1.963. The standard errors are heteroskedasticity-robust.

**Why not ordinary standard errors.** The usual OLS formula is

$$
\widehat{\text{Var}}(\hat\beta) = \hat\sigma^2 (X'X)^{-1}
$$

It assumes every observation's error has the same variance $\sigma^2$ (homoskedasticity). That fails here because the outcome is a count, and the variance of a count grows with its mean. Before the reform, the treated area averaged 2.59 trials a month with variance 3.49. The area beyond 7 miles averaged 0.18 with variance 0.23. The residual standard deviation is 1.63 in the treated area and 0.48 beyond 7 miles. One common $\sigma^2$ for all areas is wrong.

**The robust formula** (Eicker–Huber–White, small-sample version HC1, which Stata uses with `, robust`):

$$
\widehat{\text{Var}}_{HC1}(\hat\beta) = \frac{n}{n-k} (X'X)^{-1} \left( \sum_{i=1}^{n} \hat e_i^{2}\, x_i x_i' \right) (X'X)^{-1}
$$

- $x_i$: the regressors of area-month $i$ (one row of $X$).
- $\hat e_i$: the OLS residual of area-month $i$.
- The middle sum replaces the single $\hat\sigma^2$ with each observation's own squared residual, so noisy area-months count as noisy.
- $n/(n-k)$: a small-sample correction that slightly inflates the variance.
- The standard error of a coefficient is the square root of its diagonal element.

The coefficients stay the same; only the standard errors and intervals change. For the DD estimate, the robust standard error is 0.219, against 0.154 from the ordinary formula. Ordinary standard errors would understate the uncertainty by about 30%.

Robust standard errors handle unequal variances, but not correlation of errors across months within the same area. Clustering by area would address that, but standard clustering needs many clusters and there are only four areas. The authors check with a wild cluster bootstrap by area (Online Appendix Table A.5), and the results generally hold.

## What the figure is built to show

Every point is measured against the last year before the Met. A break caused by the reform therefore shows up directly as the step from zero at $t = 0$ to the first post-reform point.

The figure gives the two periods different jobs and marks them differently. Hollow points before the reform are the test; filled points after it are the effect. The line is broken at the reform, so the two periods are not joined into one trend.

Before the reform, the points scatter around zero with both signs, and none is significant at 5% (the largest t-statistic is 1.70, at $t = -3$). There is no sign that robbery in the treated area was already falling relative to the control areas, so parallel trends is plausible.

After the reform, the drop appears in the first year of the Met ($-1.15$, the only yearly estimate significant at 5%), and all eight points stay below zero. The effect is immediate and persistent, not a one-off.

The dashed DD line is a benchmark for the yearly points. Each post-reform estimate sits around $-1.03$, so the average is not driven by one unusual year. Each year on its own is noisy (standard errors 0.53–0.66), while the pooled DD is precise (0.219). This is why the paper reports both: the event study shows the shape of the effect, and the DD measures its size.

The same regression produces the uncertain-area panel (b.2), and it is repeated for burglary and homicide. Reading across the panels, a clear drop appears only for robbery in the treated area. That is where the police were most visible, and robbery is a street crime that visible patrols can deter.
