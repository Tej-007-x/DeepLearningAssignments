Gaussian Mixture Model (GMM) from Scratch


This repository contains a NumPy-based implementation of a Gaussian Mixture Model (GMM) trained using the Expectation-Maximization (EM) algorithm. This project was completed as part of the GDL Midterm Assignment to demonstrate an understanding of unsupervised clustering and model selection via information theory.

📌 Project Overview
The goal is to model a dataset as a mixture of$k$Gaussian distributions. To simplify the implementation and reduce computational complexity, the model assumes that each Gaussian component$\mathcal{N}(\mu_k, \Sigma_k)$has a diagonal covariance matrix .

Key Components
Expectation-Maximization (EM) : An iterative method to find maximum likelihood estimates of parameters in statistical models.

Log-Likelihood : A measure of how well the statistical model explains the observed data.

Bayesian Information Criterion (BIC) : A criterion for model selection among a finite set of models; it provides a trade-off between model fit and complexity.

🛠 Implementation Details
1. Model Parameters ($\theta$)For a dataset with$d$features and$K$clusters, the number of parameters$|\theta|$is calculated as:
   Weights ($\pi$): $K - 1$(since weights must sum to 1).
   Means ($\mu$): $K \times d$.
   Variances ($\sigma$): $K \times d$(diagonal covariance).
   Total :$|\theta| = (K - 1) + 2Kd$.

   2. Numerical StabilityThe implementation includes several safeguards to prevent numerical underflow or errors:Log-Sum-Exp Trick : Used in log_likelihoodto handle very small probability values ​​without losing precision.Epsilon Regularization : A small constant ($1\times 10^{-6}$) is added to the variance ($\sigma$) during the M-step to prevent singular matrices.Log Clipping : A small value ($1\times 10^{-10}$) is added to weights during log calculations to avoidlog(0) .
  
📊 Performance & Model SelectionThe model was tested for$k$values ​​ranging from 1 to 6. The BIC score was used to identify the optimal number of clusters by balancing the log-likelihood against the penalty for adding more parameters.
   

