# Curvature Coupling Makes Langevin Bias Condition-Number Sharp

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/curvature-coupling-makes-langevin-bias-condition-number-sharp.html) | [DOI](https://doi.org/10.5281/zenodo.25677234)

Does the discretization bias of the unadjusted Langevin algorithm really grow with the condition number of a strongly log-concave target?

For potentials with Hessian between αI and βI, condition number κ = β/α and step size h, the stationary Wasserstein bias is at most 6h√(κβd). We construct one smooth target in each dimension d ≥ 4, for every κ ≥ 8, whose bias is at least a constant times h√(κβd) for all h ≤ 1/β. So the factor √κ is necessary. The same target determines the number of iterations for all step-size schedules.

Keywords: unadjusted Langevin algorithm, Langevin Monte Carlo, sampling, condition number, Wasserstein bias, step-size schedules, lower bounds

The [original release](main_old_2026-08-05.pdf) of August 5, 2026, its [timestamp proof](main_old_2026-08-05.pdf.ots) and the [revision of August 20](main_old_2026-08-20.pdf) with its [source](main_old_2026-08-20.tex) remain available.
