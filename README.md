# Unconstrained Optimization on the Rosenbrock Function

Comparison of **Steepest Descent**, **Damped Newton**, and **BFGS** (all with Armijo backtracking line search) on the 2D Rosenbrock function

f(x, y) = (1 − x)² + 100 (y − x²)²

Course project for *Numerical Methods and Algorithms*, Alexandria University.

## Structure

| Path | Contents |
|------|----------|
| `src/` | MATLAB/Octave source code |
| `figures/` | Figures used in the report |
| `Numerical_Project.pdf` | Project report |

## Run

Requires GNU Octave (tested with 5.2.0) or MATLAB.

```matlab
cd src
main
```

`main.m` runs the three methods from the starting points `(-1, 1)`, `(-1.01, 1.01)`, and `(-1.2, 1)`, prints the comparison tables, and saves the figures as PNG files in the current folder.

## Main files

- `main.m` – parameters, experiments, and figures
- `steepest_descent.m`, `damped_newton.m`, `bfgs.m` – the three methods
- `backtracking.m` – Armijo line search
- `rosenbrock.m`, `grad.m`, `hessian.m` – objective, gradient, Hessian
- `run_experiment.m`, `plot_results.m`, `rosenbrock3d.m` – metrics, timing, and plots

## Author

**Mohamed Ahmed Farouk Abdelsalam**

Alexandria University
Faculty of Science — Department of Mathematics and Computer Science
Numerical Methods and Algorithms — Fall 2026/2027