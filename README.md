# Curvature Coupling Makes Langevin Bias Condition-Number Sharp

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/curvature-coupling-makes-langevin-bias-condition-number-sharp.html) | [DOI](https://doi.org/10.5281/zenodo.25823816) | [alphaXiv](https://www.alphaxiv.org/abs/2701.curvature-coupling-langevin-bias)

The unadjusted Langevin algorithm with step size $h$ has a stationary Wasserstein bias of at most $6h\sqrt{\kappa\beta d}$ if the Hessian of the potential lies between $\alpha I$ and $\beta I$ and $\kappa=\beta/\alpha$. Gaussian examples show that the dependence on $h$ and $d$ is necessary, but they do not show that the condition number is needed. We construct one smooth target for each $(\alpha,\beta,d)$ with $d\ge4$ and $\kappa\ge8$ for which the bias is at least $c\,h\sqrt{\kappa\beta d}$ for all $h\le1/\beta$. The same target determines the number of iterations for all step-size schedules, including those that change in every iteration. To reach the scaled error $\varepsilon$ from the scaled distance $R\ge2\varepsilon$, the best schedule needs $\Theta(\kappa(\sqrt d/\varepsilon+\log(R/\varepsilon)))$ iterations, while the best constant step needs $\Theta(\kappa(1+\sqrt d/\varepsilon)\log(R/\varepsilon))$. So a schedule can save a logarithm but not the condition number. Random steps and a random stopping time that do not depend on the states do not help either, even if only the expected number of iterations is counted. Independence of the states is necessary: for every such potential some rule that chooses the steps from the past states needs a number of iterations that is only polylogarithmic in $1/\varepsilon$. In the target a stiff and a soft coordinate are coupled weakly. The discretization changes the mean curvature along the stiff coordinate, and this moves the mean of the soft coordinate. For the proof we follow the slow eigenfunction of the coupled diffusion. In this observable every step adds a positive bias, whatever the previous steps were.

Research question: How strongly can ill-conditioning affect the long-run sampling error of Langevin Monte Carlo without a Metropolis correction?

Keywords: unadjusted Langevin algorithm, Langevin Monte Carlo, sampling, condition number, Wasserstein bias, step-size schedules, random step sizes, adaptive step sizes, lower bounds

## First release

The [original release](main_old_2026-08-05.pdf) of August 5, 2026, its [timestamp proof](main_old_2026-08-05.pdf.ots) and the [revision of August 20](main_old_2026-08-20.pdf) with its [source](main_old_2026-08-20.tex) remain available.
