Black-Box-Optimisation-BBO-Capstone-Project
# Black-Box Optimisation (BBO) Capstone Project

> **Documentation:** [View Project Datasheet](docs/data_sheet.md) | [View Model Card](docs/model_card.md)

## Non-Technical Explanation of Your Project

This project tackles the challenge of finding the best possible settings for a complex system when you cannot see how the system works on the inside—known as black-box optimisation. Because testing every possible combination is too slow or expensive, we use machine learning to build a predictive map of the system based on limited trial runs. With each round of testing, the model balances exploring unknown areas and refining promising ones to steadily zero in on the optimal result. This approach mirrors real-world challenges like tuning industrial machinery, optimising financial strategies, or calibrating scientific experiments.

---

## Data
* **Source & Context:** Initial input-output observations provided for the Imperial College London ML/AI Capstone Black-Box Optimisation challenge (adapted from the NeurIPS 2020 BBO benchmark), expanded iteratively via weekly query submissions across Modules 12–24.
* **Structure:** Continuous multi-dimensional input vectors $\mathbf{x} \in [0, 1]^d$ mapped to scalar black-box objective outputs $y = f(\mathbf{x})$ across multiple hidden functions of varying dimensionality.
* **Governance & Lineage:** Full details on data composition, collection rounds, preprocessing, and licensing are documented in the [Project Datasheet](docs/data_sheet.md).

---

## Model
* **Surrogate Architecture:** *(e.g., Gaussian Process Regressor with a Matérn 5/2 kernel / Ensemble Surrogate)* chosen for its ability to quantify predictive uncertainty in low-data regimes.
* **Acquisition Strategy:** *(e.g., Upper Confidence Bound (UCB) / Expected Improvement (EI))* used to balance exploration of high-uncertainty regions against exploitation of known optima.
* **Limitations & Trade-offs:** Detailed architectural specs, evaluation metrics, known limitations, and bias/trade-off analyses are outlined in the [Model Card](docs/model_card.md).

---

## Hyperparameter Optimisation
* **Tuned Parameters:** *(e.g., Kernel length-scales $\ell$, noise variance $\sigma_n^2$, and exploration-exploitation trade-off parameter $\kappa$ / $\xi$)*.
* **Optimisation Strategy:** Hyperparameters were updated iteratively after each query batch by maximising log-marginal likelihood (LML) with multiple random restarts to avoid local optima, transitioning from higher exploration ($\kappa$) in early modules to tighter exploitation in later modules.

---

## Results
* **Iterative Progression:** Summarize how query performance improved from random/initial baselines through Module 24 across the target functions.
* **Key Takeaways:** Highlight what worked (e.g., kernel selection, local trust-region refinement) and what failed (e.g., over-exploration in high dimensions).

| Function ID | Dimensions ($d$) | Initial Best Output | Final Best Output | Surrogate / Acquisition Strategy |
| :--- | :---: | :---: | :---: | :--- |
| Function 1 | 2D | `0.000` | `0.000` | GP (Matérn 5/2) + UCB |
| Function 2 | 2D | `0.000` | `0.000` | GP (RBF) + Expected Improvement |

### Response Surface & Convergence Visualisation
![True Deviation Surface Plot](assets/image.png)
*Figure 1: 3D response surface visualisation illustrating landscape multimodality and deviation across the input domain.*

---

## Contact Details
* **Author:** Victor Koko
* **GitHub:** [@Binary-Man](https://github.com/Binary-Man)
* **LinkedIn / Website:** [amper-sand.co.uk](https://amper-sand.co.uk)