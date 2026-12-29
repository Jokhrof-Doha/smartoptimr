# smartoptimr

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.md)

smartoptimr derives gradients and Hessians symbolically, so you can fit maximum likelihood models in R without working out the calculus by hand. Give it one of 30 built-in log-likelihoods, or your own function, and it returns the derivatives as R functions.

The package is in development and is not on CRAN yet.

## Installation

```r
# install.packages("remotes")
remotes::install_github("Jokhrof-Doha/smartoptimr")
```

## Example: Hessian of a normal log-likelihood

```r
library(smartoptimr)

ll    <- smart_loglik("normal")                             # negative log-likelihood
grad  <- smart_sym_deriv(ll,   var = c("mu", "sigma2"))     # gradient
hess  <- smart_sym_deriv(grad, var = c("mu", "sigma2"))     # Hessian
print(hess)

set.seed(123)
x <- rnorm(25, mean = 17, sd = 2)
matrix(hess(mu = 17, sigma2 = 4, x = x, n = 25), nrow = 2)
```

Your own functions work too:

```r
f <- function(x, y) exp(-x^2) * log(y) / sin(x)
smart_sym_deriv(f, var = c("x", "y"))
```

## Functions

| Function | Purpose |
| :-- | :-- |
| `smart_loglik()` | Negative log-likelihood for a named distribution |
| `smart_sym_deriv()` | Symbolic derivative, returned as an R function |
| `smart_sym_integrate()` | Symbolic integral of a formula |
| `smart_deriv()` | Numerical derivative |
| `smart_integrate()` | Numerical integral |
| `smart_optim()` | Optimization with optional multiple starts and gradient checking |

<details>
<summary>All 30 distributions</summary>

`bernoulli`, `beta`, `binomial`, `cauchy`, `chi_square`, `erlang`, `exponential`, `frechet`, `gamma`, `geometric`, `gompertz`, `gumbel`, `half_normal`, `inverse_gamma`, `inverse_gaussian`, `kumaraswamy`, `laplace`, `levy`, `logistic`, `loglogistic`, `lognormal`, `maxwell`, `negative_binomial`, `normal`, `pareto`, `poisson`, `rayleigh`, `student_t`, `weibull`, `zero_truncated_poisson`

</details>
