# Linear Models

**By B. Grey Vandeberg**

📄 **[Read the text (PDF)](https://github.com/greystat/regression-from-scratch/blob/bb0d8d3031559ab50a98ccb6bb2bf03d075668a7/Linear-Models-Ch1-9.pdf)**

---

A (work in progress) 273-page treatment of linear regression (Chapters 1–9) that builds from simple linear regression to the full geometric and operator-theoretic perspective, culminating in a view of least squares as orthogonal projection onto the column space of the design matrix. The text develops the linear algebra, multivariate distribution theory, and quadratic form machinery alongside the regression story rather than as separate prerequisites. Inspiration is taken from Axler's _Linear Algebra Done Right_ throughout the exposition.

### What's in it

The text opens with simple linear regression as a concrete, data-driven starting point — fitting lines, computing residuals, making plots in R with real datasets — and progressively generalizes. The linear algebra (Chapter 4) is motivated by the inadequacy of scalar formulas for the multiple-predictor case: matrices appear because you *need* them, not because they're on a syllabus. The arc from there builds the theory in layers:

- **Chapters 1–3: Simple linear regression.** Model formulation, OLS estimation, the geometry of fitting a line, sampling distributions of estimators, ANOVA for the simple model, and inference (t-tests, confidence intervals) — all in the scalar case, with R examples throughout.
- **Chapter 4: Linear algebra.** Matrices as linear maps, matrix arithmetic, rank, inverses, determinants, the spectral theorem for symmetric matrices, and key decompositions (eigendecomposition, QR). Developed as the language needed to generalize beyond one predictor.
- **Chapter 5: Multiple regression.** The matrix formulation Y = Xβ + ε, the Gauss-Markov assumptions, OLS in the full-rank case, and the multivariate normal distribution — including the key property that uncorrelated components of a multivariate normal are independent.
- **Chapter 6: Quadratic forms.** Positive definiteness, the spectral characterization of symmetric matrices, expectations of quadratic forms (E[y^TAy] = μ^TAμ + Tr(ΣA)), and the distributional theory of quadratic forms under normality. This is the machinery that powers the ANOVA decomposition and Cochran's theorem.
- **Chapters 7–8: Estimation and inference under the normal model.** OLS as projection, the hat matrix, the ANOVA decomposition ‖y‖² = ‖ŷ‖² + ‖ε̂‖² as Pythagoras, Cochran's theorem (orthogonal projections of normal vectors are independent chi-squareds), t-tests, F-tests, the General Linear Hypothesis, confidence intervals, and prediction intervals.
- **Chapter 9: Linear operators and less-than-full-rank designs.** The capstone. Matrices as linear maps between subspaces, the four fundamental subspaces (column space, null space, and their complements), projection onto the column space via arbitrary bases, the Gram matrix and its inverse as "decontamination" of overlapping inner products, the dual basis and biorthogonality, the Rayleigh quotient, eigendecomposition of the Gram matrix as the solution to a constrained optimization problem, the SVD derived from spectral structure, and the key insight: ŷ = Hy is always unique even when β̂ isn't — the prediction is well-defined, the parametrization may not be.

### What's distinctive

The text treats matrices as *maps* throughout — not as arrays of numbers to be multiplied according to rules, but as functions that send vectors between spaces, with the algebra reflecting the geometry. Chapter 9 takes this perspective to its conclusion: the inverse Gram matrix (X^TX)⁻¹ is reinterpreted as a *decontamination operator*, with each row of (X^TX)⁻¹X^T forming a dual basis vector that extracts the independent contribution of a single predictor by removing the overlap with every other predictor. In the orthogonal case, the dual basis equals the primal basis and the coefficients are just inner products — no decontamination needed. The departure from orthogonality is what makes regression harder than Fourier analysis.

Real data and R code appear throughout (Galton's height data, earnings data, prostate cancer data), grounding the theory in concrete computation.

### Context

This text is a companion to a larger book in progress on mathematical methods, which uses Fourier theory as a throughline connecting analysis, probability, linear algebra, and regression. In the methods book, the regression chapter is reframed as "Fourier analysis without orthogonality" — the Gram matrix that was diagonal in the Fourier setting is now whatever the data makes it, and the entire difficulty of regression lives in that departure. The linear models text here provides the detailed treatment that the methods book compresses.

---

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). © B. Grey Vandeberg.
