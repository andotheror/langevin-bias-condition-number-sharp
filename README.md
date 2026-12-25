# Curvature Coupling Makes Langevin Bias Condition-Number Sharp

How strongly can ill-conditioning affect the long-run sampling error of Langevin Monte Carlo without a Metropolis correction?

[Full text](https://andotheror.github.io/p/curvature-coupling-makes-langevin-bias-condition-number-sharp.pdf) | [Paper page](https://andotheror.github.io/p/curvature-coupling-makes-langevin-bias-condition-number-sharp.html) | [DOI](https://doi.org/10.5281/zenodo.22060807)

## Abstract

The unadjusted Langevin algorithm (ULA) has stationary Wasserstein bias at most $6h\sqrt{\kappa\beta d}$ for a potential with strong convexity $\alpha$, smoothness $\beta$, and condition number $\kappa=\beta/\alpha$. Gaussian examples show that the step-size and dimension dependences are necessary, but their first-order bias is only $\sqrt{\mathrm{tr}\\,H}/4$. They do not explain whether the remaining condition-number factor is real.

We prove that it is. For every $d\geq 4$ and $\kappa\geq 8$, we construct an explicit $C^\infty$ potential whose best Hessian bounds are exactly $\alpha$ and $\beta$ and whose stationary bias satisfies

$$\liminf_{h\downarrow 0}\frac{W_2(\widehat\pi_h,\pi)}{h} \geq c\sqrt{\kappa\beta d}.$$

The mechanism is a bounded curvature coupling between one soft and one stiff coordinate. It converts an $O(h)$ perturbation of stiff-coordinate curvature into an $O(h\sqrt\kappa)$ soft-coordinate mean shift. Independent copies give the dimension factor. Thus the worst-case first-order bias is $\Theta(\sqrt{\kappa\beta d})$ under only strong convexity and gradient smoothness.

The same family gives a high-accuracy iteration lower bound. For one fixed, bounded scale-free initialization, every constant-step ULA sequence attaining error $\epsilon\downarrow 0$ requires $\Omega(\kappa\sqrt d\\,\epsilon^{-1}\log(1/\epsilon))$ iterations. This matches the corresponding upper guarantee, including its initialization logarithm.

## Main results

**Proposition (Curvature transfer).** For the two-coordinate block with soft coordinate $s$ and stiff coordinate $y$ coupled through a smooth potential with mixed term $c\\,f(s)g(y)$, the soft-coordinate first-order mean bias is

$$\lim_{h\downarrow 0}\frac{\mathbb E_{\widehat\pi_h}X-\mathbb E_\pi X}{h} = -\frac{c}{4\sqrt a}\\,\mathrm{Cov}_{P_c}\\!\bigl(S,\ a f''(S)g(Y)+f(S)g''(Y)\bigr).$$

If the covariance is nonzero, its magnitude is $\Theta(a^{-1/2})$ as $a\downarrow 0$. This is the mechanism that turns a small stiff-coordinate curvature perturbation into a $\sqrt{\kappa}$-amplified soft-coordinate mean shift.

**Theorem (Sharp first-order bias).** Let $\mathcal V_d(\alpha,\beta)$ be the $C^\infty$ potentials on $\mathbb R^d$ with best Hessian bounds exactly $\alpha,\beta$, and let $\mathcal B_d(\alpha,\beta)=\sup_{V\in\mathcal V_d(\alpha,\beta)}\liminf_{h\downarrow 0}W_2(\widehat\pi_{V,h},\pi_V)/h$. For $d\geq 4$, $\kappa=\beta/\alpha\geq 8$, and $r=\lfloor(d-2)/2\rfloor$,

$$\frac{1}{1280}\sqrt{\kappa\beta r} \leq \mathcal B_d(\alpha,\beta) \leq 6\sqrt{\kappa\beta d}.$$

In particular, $\mathcal B_d(\alpha,\beta)=\Theta(\sqrt{\kappa\beta d})$ with universal constants. The upper end matches the recent Pedrotti et al. guarantee.

**Corollary (Nonlinear Gaussian separation).** Restricting the supremum to quadratic potentials with the same Hessian bounds gives, under the same conditions,

$$\frac{\mathcal B_d(\alpha,\beta)}{\sup_{V\text{ quadratic}}\lim_{h\downarrow 0}W_2(\widehat\pi_h,\pi)/h} \geq \frac{\sqrt\kappa}{320\sqrt 5}.$$

Nonlinear couplings are strictly harder than the Gaussian worst case. The extra $\sqrt\kappa$ factor is real and cannot be seen inside the quadratic subclass.

**Theorem (High-accuracy constant-step complexity).** Fix $d\geq 4$, $\kappa\geq 8$, $R>0$, and the initialization $\nu$ with $\sqrt\alpha\\,W_2(\nu,\pi)=R$. Every constant-step ULA schedule $(h_n,k_n)$ attaining $\sqrt\alpha\\,W_2(\nu P_{h_n}^{k_n},\pi)\leq\epsilon_n$ with $\epsilon_n\downarrow 0$ satisfies

$$\liminf_{n\to\infty}\frac{k_n\epsilon_n}{\kappa\sqrt r\\,\log(R/\epsilon_n)} \geq \frac{1}{10240}.$$

Hence the worst-case high-accuracy complexity is $\Omega(\kappa\sqrt d\\,\epsilon^{-1}\log(1/\epsilon))$ from a fixed bounded scale-free initialization, matching the standard upper guarantee including its initialization logarithm.

## Keywords

Langevin Monte Carlo, unadjusted Langevin algorithm, stationary bias, Wasserstein distance, condition number, lower bounds, curvature coupling, minimax bias, high-accuracy sampling complexity

## Files

- `main_old_2026-08-05.pdf`, the paper as first published, with its OpenTimestamps proof `main_old_2026-08-05.pdf.ots`.
- `main.pdf`, the current version.
- source: `aistats2027.sty`, `main.tex`, `references.bib`.
