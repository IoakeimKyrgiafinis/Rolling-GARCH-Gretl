# Rolling GARCH

Rolling and recursive estimation of GARCH-family models. The model is
re-estimated over a sequence of samples, and the parameter estimates, their
confidence bands and fit statistics are tracked through time. Estimation is done with the *gig* package.

From the menus: *Model > Time series > Rolling GARCH* (time-series data only).

The package works on the sample range that is current when it is run: select
the full sample first if you want to use all the data.

## Scripting

```
bundle R = rolling_garch(y, opts, X)
```

- `y`: the series to model, typically returns
- `opts` (optional): a bundle of options; anything left out keeps its default
- `X` (optional): a list of extra regressors in the mean equation

Examples:

```
bundle R = rolling_garch(rr)
bundle R = rolling_garch(rr, _(model="gjr", dist="t", window=1000))
bundle R = rolling_garch(rr, _(roll="recursive", output="rolling.pdf"))
```

## Options

- `model`: "arch", "garch" (default), "taylor", "gjr", "tarch", "narch",
  "aparch" or "egarch"
- `arch_order`: ARCH order q, 1 (default) or 2
- `garch_order`: GARCH order p, 0 to 2 (default 1); ignored for ARCH
- `dist`: error density, "normal" (default), "t", "ged", "skewt" or "skewged"
- `include_const`: constant in the mean equation, 1 (default) or 0
- `window`: window length, default 250 observations. With
  `roll="recursive"` it is the size of the first window, with
  `roll="reverse"` that of the last, smallest one. 0 means half the
  sample. Note that around 500 observations are usually recommended
  for GARCH(1,1); shorter windows give noisier estimates and more
  windows that fail to converge
- `step`: how far the window moves each time, default 10 observations;
  0 means automatic (about 100 windows); 1 gives the most detail but
  takes longest
- `roll`: "fixed" (default) moves a window of constant length;
  "recursive" keeps the start fixed and moves the end; "reverse" keeps
  the end fixed and moves the start
- `conf`: confidence level of the bands, default 0.95 (95 is also accepted)
- `vcv`: how standard errors are computed: "robust" (default; the QML
  sandwich estimator, "sandwich" is also accepted), "hessian" or "opg".
  They set the width of the bands and the standard error of the
  persistence. With "hessian", gretl uses OPG instead in any window
  where the numerical Hessian is not negative definite, and prints a
  note saying so
- `vol_forecast`: one-step-ahead volatility forecasts, 1 (default) or 0;
  GARCH and GJR only
- `output`: where the plot goes: "display" (default) shows it on screen,
  "none" draws nothing, and a file name writes it to that file, with the
  format set by the extension (.png, .pdf, .svg, .eps, ...). A name
  without a path is written to the gretl working directory
- `layout`: "grid" (default) draws all panels in one combined figure;
  "separate" draws each panel as a graph of its own, in its own window.
  When `output` is a file name, each panel then goes to its own file,
  named after the panel: "rolling.pdf" gives "rolling_alpha1.pdf",
  "rolling_beta1.pdf" and so on
- `verbose`: 0 prints no summary, 1 (default) a summary, 2 also gig's
  estimation output for every window
- `progress`: 1 (default) shows how far the estimation has got, updated
  every 5 per cent, so that long runs do not look stuck; 0 turns it off.
  It is off when `verbose` is 2

`model`, `dist`, `roll` and `vcv` also accept numeric codes: gig's codes 0
to 7 for the model, 0 to 4 for the density and 0 to 2 for the standard
errors, and 1 to 3 for the rolling type.
In gig, p is the GARCH order and q the ARCH order.

## Results

The returned bundle contains:

- `coeff`, `stderr`: one row per window, one column per parameter; NA where a
  parameter is not estimated or a window did not converge
- `names`: parameter labels; `active`: the parameters actually estimated
- `criteria`: log-likelihood, AIC, BIC and HQC (labelled in `crit_names`)
- `persistence`: estimate and standard error, one row per window (ARCH,
  GARCH and GJR); `pers_formula`: what it is the sum of, e.g.
  "alpha1 + beta1"
- `var_forecast`: one-step-ahead variance forecasts (GARCH and GJR)
- `starts`, `ends`: first and last observation of each window
- `nok`, `failed`: number of windows estimated, indices of those that failed
- `plots`, `plot_names`: the plot panels, as gnuplot command strings, and
  their names
- `options`: the options used, with the actual window and step
- `model`, `depvar`, `window`, `step`, `roll_type`, `conf`, `vcv_type`,
  `T0`, `T1`

Two helper functions work on a result bundle:

- `rolling_garch_print(R)`: the summary table
- `rolling_garch_plot(R, dest, which, layout)`: redraws the plot from the
  stored results, without estimating anything again. `dest` is "display"
  (default) or a file name. `which` (optional) picks panels by name,
  separated by spaces or commas: the parameter labels in `names`, plus
  "persistence", "criteria" (AIC and BIC; "aic" also works), "loglik"
  and "forecast". Without it, all panels are drawn. `layout`
  (optional) is "grid" or "separate", as in the options; without it, the
  layout of the original call is used. Examples:

```
rolling_garch_plot(R)                                  # whole figure
rolling_garch_plot(R, "display", "beta1")              # one panel
rolling_garch_plot(R, "betas.pdf", "alpha1 beta1 persistence")
rolling_garch_plot(R, "display", "", "separate")       # every panel on its own
rolling_garch_plot(R, "fig.png", "alpha1 beta1", "separate")  # fig_alpha1.png, fig_beta1.png
```

## Plot

By default, a single composite figure with one panel per estimated parameter (with
confidence bands), persistence (with bands), AIC and BIC, the log-likelihood
and the one-step volatility forecast. Estimates are placed at the window end
(fixed and recursive) or at the window start (reverse). When the step exceeds
one observation, the lines connect the estimated windows; windows that did
not converge are bridged in the same way (their number is in the summary
table and their indices in `failed`).

To save the figure, use the `output` option or `rolling_garch_plot()` with
a file name, which keep the proportions of the figure on screen. From the
graph window, use "Save as PDF..." and choose a larger size: "Display PDF"
uses gretl's default page, which is small for a figure with many panels.

## Definitions

Persistence: how long a shock to volatility lasts. It is the sum of the
alphas (ARCH), of the alphas and betas (GARCH), or of the alphas, betas
and half the gammas (GJR, assuming a symmetric error distribution); the
exact sum is shown in the summary table and in the title of the
persistence panel. Values close to 1 mean that shocks die out slowly;
the half-life of a shock is log(0.5)/log(persistence) periods, and at 1
or above the variance process is not stationary. Its standard error comes from the delta method, using
the estimated covariance matrix of each window. It is not reported for the
other models, where persistence has no simple linear form.

Volatility forecast: the one-step-ahead conditional standard deviation at
the end of each window, for GARCH and GJR models with at least one GARCH
term. gig's forecast routine is unavailable for EGARCH, unreliable when the
variance power term differs from 2, and needs a GARCH term.

Parameter labels follow gig's storage order: mean regressors, omega,
alpha1.., gamma1.., beta1.., delta (the power term of the variance
equation), then nu (and xi) for non-normal densities.

## Speed

gig is written in hansl and is roughly ten times slower than gretl's
built-in garch command. Each window takes a few hundredths of a second:
with the default step of 10, 2,500 daily observations give about 225
windows, which take some 15-20 seconds; a step of 1 takes several
minutes. Use a larger step, or step=0, for quick exploration. A progress
indicator shows how far a run has got.

## Changelog

**1.1** (December 2026)

- New option `layout="separate"` to draw each panel as a graph of its own
  instead of one combined figure, or to write each panel to its own file;
  the dialog's "Draw plots" box becomes a "Plots" list with "No plots",
  "One combined figure" and "Separate graphs"; `rolling_garch_plot()` takes
  the layout as an optional fourth argument
- The summary table and the title of the persistence panel now state what
  persistence is the sum of, e.g. "alpha1 + beta1" (also stored in the
  result bundle as `pers_formula`); the help text explains persistence
  and its half-life
- With the default options, the results are identical to version 1.0

**1.0** (December 2026)

- First release
