
# Active Learning – Experimental Results switching Query Stategies

## Experimental Setup

- Initial labeled samples: 30
- Query size: 20
- Number of iterations: 10
- Final label budget: 230
- Seed: 42
- Evaluation metric: Accuracy
- Comparison metric: Normalized AULC
- Switching direction: Representation → Information

## Dataset Overview

| Dataset | Data Type | Total Samples | Training Pool | Test Samples | Features | Classes | Initial Labeled (%) | Final Labeled (%) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Two Moons | Synthetic | 500 | 400 | 100 | 2 | 2 | 7.50 | 57.50 |
| Vehicle | Tabular | 846 | 676 | 170 | 18 | 4 | 4.44 | 34.02 |
| PneumoniaMNIST | X-Ray | 5856 | 4708 | 624 | 784 | 2 | 0.64 | 4.89 |
| Fashion-MNIST | Clothing Images | 70000 | 5000 | 1000 | 784 | 10 | 0.60 | 4.60 |

## 1. Make Moons

| Learner | Best Info | Best Rep | Best Switch | Improvement (PP) | Best Approach |
|---|---|---|---:|---:|---|
| Logistic Regression | Margin (0.845)| Density-based (0.845)| 8 | +0.10 | Switching |
| Random Forest | QBC (0.9630) | E-Means (0.9570) | 4 | -1.45 | Static (QBC) |
| Decision Tree | Margin (0.9220) | K-Means (0.9193) | 2 | +1.40 | Switching |
| MLP | Margin (0.9305) | K-Means (0.873) | 0 | +0.0 | Single Strategy Margin |
| Gaussian Process | QBC | K-Means | 3 | - |

## 2. Vehicle (Tabular Data)

| Learner | Best Info | Best Rep | Best Switch | Improvement (PP) | Best Approach |
|---|---|---|---:|---:|---|
| Logistic Regression | Margin (0.7529) | K-Means (0.7518) | 1 | 0.38 | Switching |
| Random Forest | Margin (0.7088) | E-Means (0.6991) | 8 (JSD) | +0.65 | Switching (hyb 0,7153) |
| Decision Tree | Least Confidence (0.6002) | K-Means (0.5915) | 2 | -0.22 | Random (0.6148) |
| MLP | Entropy (0.710294) | CoreSet (0.681176) | 1 | +0.05 | Switching (marginal effect) |
| Gaussian Process  | Margin | K-means |


## 4. PneumoniaMNIST (X-Ray Images)

| Learner | Best Info | Best Rep | Best Switch | Improvement (PP) | Best Approach |
|---|---|---|---:|---:|---|
| Logistic Regression | Margin (0.8343)| K-Means (0.7589)| 1 | -2.43 | Static (Margin) |
| Random Forest | Margin (0.8119) | E-Means	(0.8110) | 5 (stab) | +1.61 | Switching (hyb 0.8280) |
| Decision Tree | QBC (0.7682) | K-Means (0.7682) | 2 | +0.84 | Random (0.7784) |
| MLP | – | – | – | – | – |

## 5. Fashion-MNIST (Clothing Images)

| Learner | Best Info | Best Rep | Best Switch | Improvement (PP) | Best Approach |
|---|---|---|---:|---:|---|
| Logistic Regression | Margin (0.6888)| K-Means (0.6706)| 1 | +1.99 | Switching |
| Random Forest | Margin (0.6779) | K-Means (0,6623) | 4 (EU) | +0.95 | Random (0.6938) |
| Decision Tree | Margin (0.5055) | K-Means (0.4893) | 4 | -1.12 | Random (0.5481) |
| MLP | Margin (0.687425) | K-Means (0.63565) | 1 | +0.00261 | Switching (marginal effect) |
| Gaussian Process | QBC | Density-based | 3 |

## Make Moons Ranking
| Learner | first | second | third |
|---|---|---|---|
| Gaussian Process | QBC (single strategy) | margin (single strategy) | Entropy (single strategy) |
| Random Forest | QBC | Entropy/Least Confidence/Margin (single) | QBC + E-Means (hybrid) |
| Decision Tree | Margin + K-Means (hybrid) | Entropy/Least Confidence/Margin (single) | Random |
| MLP | - | - | - |


## Fashion-MNIST Ranking
| Learner | first | second | third |
|---|---|---|---|
| Gaussian Process | Uncertainty+Representativeness+Diversity (hybrid) | QBC (single strategy) | Random Sampling |
| Random Forest | Random | Margin + K-Means (Adaptive EU 10 %) | Margin + K-Means (hybrid) |
| Decision Tree | Random | Margin (single) | Margin + K-Means (hybrid) |
| MLP | - | - | - |

## Vehicle Ranking
| Learner | first | second | third |
|---|---|---|---|
| Gaussian Process | Uncertainty+Representativeness+Diversity (hybrid) | Margin (single strategy) | Random Sampling |
| Random Forest | Margin + K-Means (hybrid) | Margin | Margin + K-Means (Adaptive JSD=0.01) |
| Decision Tree | Random | Least Confidence (single) | Least Confidence + K-Means (hybrid) |
| MLP | - | - | - |


## Metric Definitions

- **Best Info:** Information-based strategy with the highest AULC
- **Best Rep:** Representation-based strategy with the highest AULC
- **Best Switch:** Switching iteration with the highest AULC among actual switches
- **Improvement (PP):** AULC difference between the best switching strategy and the best selected static strategy, in percentage points
- **Best Approach:** Approach with the highest observed AULC, including the random baseline

## Key Findings
