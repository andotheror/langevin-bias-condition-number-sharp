# Curvature Coupling Makes Langevin Bias Condition-Number Sharp

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/curvature-coupling-makes-langevin-bias-condition-number-sharp.html) | [DOI](https://doi.org/10.5281/zenodo.25823816)

The unadjusted Langevin algorithm with step size h has a stationary Wasserstein bias of at most 6h√(κβd) if the Hessian of the potential lies between αI and βI and κ = β/α. Gaussian examples show that the dependence on h and d is necessary, but they do not show that the condition number is needed. We construct one smooth target for each (α, β, d) with d ≥ 4 and κ ≥ 8 for which the bias is at least c h√(κβd) for all h ≤ 1/β. The same target determines the number of iterations for all step-size schedules, including those that change in every iteration. To reach the scaled error ε from the scaled distance R ≥ 2ε, the best schedule needs Θ(κ(√d/ε + log(R/ε))) iterations, while the best constant step needs Θ(κ(1 + √d/ε) log(R/ε)). So a schedule can save a logarithm but not the condition number. Random steps and a random stopping time that do not depend on the states do not help either, even if only the expected number of iterations is counted. Independence of the states is necessary: for every such potential some rule that chooses the steps from the past states needs a number of iterations that is only polylogarithmic in 1/ε. In the target a stiff and a soft coordinate are coupled weakly. The discretization changes the mean curvature along the stiff coordinate, and this moves the mean of the soft coordinate. For the proof we follow the slow eigenfunction of the coupled diffusion. In this observable every step adds a positive bias, whatever the previous steps were.

Keywords: unadjusted Langevin algorithm, Langevin Monte Carlo, sampling, condition number, Wasserstein bias, step-size schedules, random step sizes, adaptive step sizes, lower bounds

## First release

The [original release](main_old_2026-08-05.pdf) of August 5, 2026, its [timestamp proof](main_old_2026-08-05.pdf.ots) and the [revision of August 20](main_old_2026-08-20.pdf) with its [source](main_old_2026-08-20.tex) remain available.
