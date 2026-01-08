# Augmented Lagrangian Solver
An Augmented Lagrangian + Gauss-Newton Solver to solve non-linear constrained optimization problem

![Augmented Lagrangian Optimization](https://github.com/rajtilakls2510/augmented_lagrangian_solver/blob/main/vis.gif)

---

## Features

- Minimizes non-linear cost functions with **multiple equality and inequality constraints**.
- Uses **Augmented Lagrangian method** for constraint handling.
- Inner optimization solved via **Gauss-Newton iterations**.

---

## Problem Formulation

We aim to solve:

$$
\min_x \ f(x) = 0.1 (1-x_1)^2 + 0.001 (x_2 - x_1^2)^2 + 0.1 \sin(3 x_1) \sin(3 x_2)
$$

$$
\text{s.t.} \quad
h_1(x) = \sin(1.75 x_1) + x_2^2 - 1 = 0, \\
h_2(x) = x_1 x_2 - 0.25 = 0, \\
g_1(x) = x_1^2 + x_2^2 - 2 \le 0, \\
g_2(x) = x_2 - 0.1 \le 0
$$


---

## Pseudocode

```text
Inputs:
    x0      : initial guess for decision variables
    n       : initial equality Lagrange multipliers
    lambda  : initial inequality Lagrange multipliers
    rho     : penalty parameter
    max_iter: maximum outer iterations

Augmented Lagrangian Outer Loop:
1. Initialize x = x0
2. For k = 1 to max_iter:
    a. Solve AL subproblem:
        i. Compute gradient of Lagrangian wrt x:
           grad_L = grad_f(x) + J_h^T * (n + rho * h(x)) + J_g^T * C
        ii. Compute Hessian:
            H = H_f + rho * J_h^T J_h + rho * C^T C
        iii. Regularize H until positive definite
        iv. Solve dx = -H^-1 * grad_L
        v. Line search to update x
        vi. Repeat until convergence (inner loop)
    b. Update multipliers:
        n = n + rho * h(x)
        lambda = max(lambda + rho * g(x), 0)
    c. Optionally increase rho
3. Return optimal x
