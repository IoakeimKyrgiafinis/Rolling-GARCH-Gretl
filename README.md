# rolling_garch for gretl

Rolling and recursive estimation of GARCH-family models, for
[gretl](https://gretl.sourceforge.net/). The model is re-estimated over a
sequence of samples, and the parameter estimates, their confidence bands,
volatility persistence and fit statistics are tracked through time, so you
can see whether a model is stable and when it changes. Estimation is done
with Jack Lucchetti and Stefano Balietti's
[gig](https://gretl.sourceforge.net/cgi-bin/gretldata.cgi?opt=SHOW_FUNCS)
package.

It covers eight models (ARCH, GARCH, Taylor/Schwert, GJR, TARCH, NARCH,
APARCH and EGARCH), five error densities (normal, Student t, GED, skewed t
and skewed GED), fixed, recursive and reverse-recursive windows, robust,
Hessian or OPG standard errors, and one-step-ahead volatility forecasts.
The full description is in the help, [rolling_garch_help.md](rolling_garch_help.md).

## Install

In gretl choose **File > Function packages > On server**, find
**rolling_garch** and install it. gig is installed with it.

Or download `rolling_garch.gfn` from the [Releases](../../releases) page,
choose **File > Function packages > Install local package** and select it.

The menu entry is **Model > Time series > Rolling GARCH**, for time-series
data. Needs gretl 2023c or later.

## Quick start

```
include rolling_garch.gfn
open djclose.gdt
series rr = 100 * ldiff(djclose)
bundle R = rolling_garch(rr, _(window = 1000))
```

This estimates a GARCH(1,1) on daily Dow Jones returns (1980 to 1989) over
windows of 1000 days moved 10 days at a time, prints a summary and draws
the plot below. Options are given in a bundle, and anything left out keeps
its default. The package uses the sample range that is current when it is
run.

## Examples

**All results in one figure**, the default: one panel per parameter with
its 95% band, persistence, AIC and BIC, the log-likelihood and the
one-step volatility forecast. Each point is the estimate for the window
ending on that date. The October 1987 crash stands out: alpha1 jumps and
beta1 falls.

![Rolling GARCH(1,1) for the Dow Jones index](doc/images/rolling.png)

**One panel on its own** with
`rolling_garch_plot(R, "display", "persistence")`, from the stored results
without estimating again. With `layout = "separate"` every panel is drawn
as a graph of its own, or written to a file of its own. Persistence is the
share of a volatility shock still present the next day; the title states
what it is the sum of.

![Rolling persistence for the Dow Jones index](doc/images/persistence.png)

More in `examples/`: `dow_jones.inp` goes through the main options, and
`standard_errors.inp` compares robust, Hessian and OPG standard errors.

## Build from source

The code is in `src/`, in five parts. To build `rolling_garch.gfn`, open a
terminal in this folder and run

```
gretlcli -b build.inp
```

or open `build.inp` in gretl, set the working directory to this folder
(File > Working directory) and run it. gig must be installed.

| Folder or file | Contents |
|---|---|
| `src/` | the hansl code |
| `rolling_garch.spec` | the package description used by `build.inp` |
| `rolling_garch_help.md` | the help, with the changelog at the end |
| `rolling_garch_sample.inp` | the sample script shown in gretl |
| `examples/` | the Dow Jones example and the comparison of standard errors |
| `doc/` | the plots in this page and the script that makes them |
| `validation/` | the checks described below |

## Checks

`validation/stress_test.inp`: 67 checks of every model with every error
density, the three rolling schemes, the standard errors, the persistence
formula, the sample range, the plots and the error messages. All pass on
gretl 2023c.

## Problems and suggestions

Please open an [issue](../../issues), or send a pull request.

## Authors and licence

Ioakeim Kyrgiafinis and Theodore Panagiotidis (makiskirgiafinis@gmail.com).

Released under the GNU General Public License, version 3 or later. See
[LICENSE.md](LICENSE.md).
