# Intelligent Credit Risk Analysis

A machine-learning research project exploring uncertainty-aware prediction of credit risk, specifically Loss Given Default. The underlying research code and original documentation are preserved.

## Research focus

- Deep Evidential Regression for Weibull-distributed targets
- Uncertainty quantification in credit-risk modelling
- Evaluation on simulated and real-world data, as described in the original research documentation
- Experiment notebooks and DVC data-versioning pointers

```mermaid
flowchart LR
    A[Data] --> B[Research notebooks and model code]
    B --> C[Loss Given Default prediction]
    B --> D[Uncertainty estimation]
```

## Explore the project

- [Original research README and abstract](./intelligentCreditRiskAnalysis/README.md)
- [Experiment notebooks](./intelligentCreditRiskAnalysis/notebooks/)
- [Source code](./intelligentCreditRiskAnalysis/src/)
- [Data pointer](./intelligentCreditRiskAnalysis/data.dvc) · [Experiment results pointer](./intelligentCreditRiskAnalysis/exp_results.dvc)

The notebooks are the appropriate starting point for reproducing experiments; DVC-tracked data may require access to its configured remote. Results have not been independently reproduced here. Not intended for live lending decisions.
