# Unconstrained Multivariate Optimization

**Project 12 — Numerical Methods and Algorithms**

Implementation and comparison of three numerical optimization methods using the two-dimensional Rosenbrock function.

## Problem

Minimize the non-convex Rosenbrock function:

\[
f(x,y) = (1-x)^2 + 100(y-x^2)^2
\]

The global minimum is located at \((1,1)\), where \(f(x,y)=0\).

## Implemented Methods

- **Steepest Descent:** Uses the negative gradient as the search direction.
- **Damped Newton:** Uses the Hessian matrix to compute the search direction.
- **BFGS:** Quasi-Newton method that approximates the inverse Hessian.

All three methods use Armijo backtracking line search.

## Project Structure

| File | Description |
|---|---|
| `rosenbrock.m` | Objective function |
| `grad.m` | Gradient calculation |
| `hessian.m` | Hessian calculation |
| `backtracking.m` | Armijo backtracking line search |
| `steepest_descent.m` | Steepest Descent implementation |
| `damped_newton.m` | Damped Newton implementation |
| `bfgs.m` | BFGS implementation |
| `run_experiment.m` | Runs and compares the optimization methods |
| `plot_results.m` | Generates convergence and trajectory plots |
| `rosenbrock3d.m` | Generates the 3D surface plot |
| `main.m` | Main script for running the experiments |

## Requirements

- MATLAB or GNU Octave
- No external toolboxes required

## Running the Project

Clone the repository:

```bash
git clone https://github.com/MohamedFarouk94/numerical_project.git
cd numerical_project
```

Run the main script in MATLAB or GNU Octave:

```matlab
main
```

The script runs the experiments, displays the numerical results, and generates the corresponding plots.

## Experimental Results

The methods are evaluated using three initial points:

- Required initial point: \((-1,1)\)
- Perturbed initial point: \((-1.01,1.01)\)
- Standard Rosenbrock test point: \((-1.2,1)\)

The experiments compare convergence behaviour, iteration counts, function and derivative evaluations, execution time, and optimization trajectories.

## Report

The complete project report is available in `Numerical_Project.pdf`.

## Author

**Mohamed Ahmed Farouk Abdelsalam**

Alexandria University  
Faculty of Science — Department of Mathematics and Computer Science  
Numerical Methods and Algorithms — Fall 2026/2027