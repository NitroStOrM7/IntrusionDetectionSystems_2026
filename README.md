# IntrusionDetectionSystems_2026
Claim #1: We are reproducing xNIDS's Area-Under-Curve fidelity score of 0.316 on the Average Descriptive Accuracy test, run against the Kitsune autoencoder-based intrusion detector on the Kitsune dataset (Table 3), using whichever capture and train/test split the paper's own released code uses.

Claim #2: We are reproducing xNIDS’s explanation fidelity scores on the NSL-KDD dataset, targeting an AUC-ADA score of 0.842 on the Autoencoder model and 0.815 on the RNN model (Table 4).

Claim #3: We are reproducing xNIDS’s explanation sparsity metric, targeting a Most Absolute Zero (MAZ) AUC score of 0.774 for Kitsune (Table 5) and verifying that xNIDS outperforms standard baselines (LIME, SHAP, LEMNA) in identifying minimal feature subsets.
