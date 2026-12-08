xNIDS Replication: Fidelity and Sparsity Evaluation (Milestones 1–4)
This repository contains self-contained Google Colab notebooks designed to establish a reproducible environment and replicate the fidelity and sparsity claims from xNIDS: Explaining Deep Learning-based Network Intrusion Detection Systems (USENIX Security 2023) across the Kitsune and NSL-KDD datasets.   
GitHub

Repository Structure
File	Milestone / Experiment	Dataset	Target Models
Claim1Completion.ipynb (Setup)	Milestone 1: Environment Setup & Codebase Verification	Sample Data (Data/)	Pre-trained CactiLab/code-xNIDS assets
Claim1Completion.ipynb	Milestone 2: Explanation Fidelity (ADA AUC) via upstream CactiLab/code-xNIDS	Kitsune	Pre-trained xNIDS Kitsune / KDD models
Claim2.ipynb	Milestone 3: Explanation Fidelity (ADA AUC) with historical decay & SGL	NSL-KDD	AE-IDS & RNN-IDS (TensorFlow/Keras)
Claim_3.ipynb	Milestone 4: Explanation Sparsity (MAZ AUC: xNIDS vs. LIME, SHAP, LEMNA)	Kitsune (Mirai)	KitNET Autoencoder Ensemble (PyTorch)
Prerequisites
Platform: Google Colab (strongly recommended; all notebooks are configured for Colab Linux runtimes).

Hardware:

Claim1Completion.ipynb (Milestones 1–2): Standard CPU runtime is sufficient.

Claim2.ipynb (Milestone 3): T4 GPU recommended (Runtime -> Change runtime type -> T4 GPU) for training AE-IDS and RNN-IDS.

Claim_3.ipynb (Milestone 4): T4 GPU recommended (automatically falls back to CPU if unavailable).

Datasets: No manual downloads are required. All notebooks automatically clone the upstream repository or download/stream the required datasets during execution.

Replication Instructions
Milestone 1 — Environment Setup & Codebase Verification
Establish a reproducible execution environment and confirm all released assets from CactiLab/code-xNIDS load without errors:

Environment Configuration: Provision the isolated py310 Conda environment in Colab, apply the requirements.txt patch (tensorflow==2.12.1 → tensorflow==2.13.1), and verify imports for TensorFlow, Keras, scikit-learn, pandas, asgl, and Jupyter/nbconvert.

Asset Audit: Clone [https://github.com/CactiLab/code-xNIDS.git](https://github.com/CactiLab/code-xNIDS.git) and verify access to all pretrained models (kitsune.h5, autoencoder_model.h5, lstm_model.h5, lstm_history_model.h5), scripts (kitsune.py, kdd.py, kdd_history.py, explanation.py), and sample datasets in Data/.

Smoke Test: Execute the baseline demo notebooks (kitsune.ipynb, kdd.ipynb, explanation.ipynb) to confirm end-to-end inference and explanation generation.

Milestone 2 — Upstream xNIDS Kitsune Fidelity (Claim1Completion.ipynb)
This notebook runs the Milestone 1 environment setup and executes the official CactiLab/code-xNIDS codebase to verify Kitsune fidelity metrics.

Upload Claim1Completion.ipynb to Google Colab.

Run Cell 1 (condacolab.install()).

Important: Colab will automatically restart the kernel after installing condacolab. Do not use Run All before this completes.

Once the runtime reconnects, run Cells 2 through the end sequentially:

Verifies conda installation and clones [https://github.com/CactiLab/code-xNIDS.git](https://github.com/CactiLab/code-xNIDS.git).

Creates the py310 Conda environment (python=3.10).

Automatically patches requirements.txt (tensorflow==2.12.1 → tensorflow==2.13.1) into requirements_patched.txt and installs all dependencies (tensorflow==2.13.1, keras==2.13.1, pandas==1.5.3, scikit-learn==1.5.0, asgl==1.0.5, jupyter, nbconvert).

Executes the upstream scripts/notebooks and verifies the fidelity metrics.

Milestone 3 — NSL-KDD Fidelity Evaluation (Claim2.ipynb)
This notebook trains binary intrusion detection models (AE-IDS and RNN-IDS) on NSL-KDD, clusters correlated features into 15 groups, generates xNIDS Sparse Group Lasso explanations with Gaussian historical decay, and computes the Area Under the Average Descriptive Accuracy Curve (AUC-ADA).

Upload Claim2.ipynb to Google Colab and select a T4 GPU runtime (Runtime -> Change runtime type -> T4 GPU).

Select Runtime -> Run all (no manual restart needed).

The notebook will automatically:

Install asgl, scikit-learn, tensorflow, pandas, numpy, matplotlib, and scipy.

Download KDDTrain+.txt (125,973 rows) and KDDTest+.txt (22,544 rows) from defcom17/NSL_KDD and one-hot encode them into 122 features.

Train AE-IDS (10 epochs) and RNN-IDS (10 epochs).

Compute xNIDS explanations (alpha=0.05, lam=0.2, history_len=5) and evaluate ADA across k = [0, 2, 4, 6, 8, 10] on 50 correctly classified test samples.

Output the reproduced AUC-ADA scores and side-by-side ADA plots.

Milestone 4 — Kitsune (Mirai) Sparsity Benchmark (Claim_3.ipynb)
This notebook trains an unsupervised PyTorch KitNET autoencoder ensemble on the Kitsune Mirai dataset and benchmarks explanation sparsity using the Mass Around Zero (MAZ) AUC metric against LIME, KernelSHAP, and LEMNA.

Upload Claim_3.ipynb to Google Colab (GPU recommended, CPU supported).

(Optional) To use pre-downloaded Kitsune CSVs from Google Drive/local disk instead of streaming from UCI, set LOCAL_DATA_CSV and LOCAL_LABELS_CSV in Cell 2.

(Optional) In Cell 5, adjust N_EXPLAIN (default 25; increase to 50 or 100 for larger evaluation runs).

Select Runtime -> Run all.

The notebook will automatically:

Install asgl, shap, cvxpy, scikit-learn, scipy, matplotlib, pandas, requests, tqdm, and torch, and clone CactiLab/code-xNIDS.

Stream the first 140,000 rows of the Kitsune Mirai dataset from the UCI ML Repository, drop the leading index column (leaving 115 features), and create a chronological train/eval split (40,000 benign train rows; 5,000 benign / 5,000 attack test rows).

Train KitNET (15 correlated feature groups, 15 epochs) and verify detection performance.

Confirm statelessness via approx_history_len (
𝑙
∗
=
0
l 
∗
 =0), generate explanations for all four methods, and export:

claim3_maz_results.csv (summary table)

claim3_maz_curve.png (Figure 4-style MAZ curve plot)

Reproduced Results Summary
Milestone 3: NSL-KDD Fidelity (AUC-ADA)
Model	Test Accuracy	Reproduced AUC-ADA	Paper Target (Table 3)
AE-IDS	0.8092	0.868	0.331
RNN-IDS	0.7599	0.924	0.430
Milestone 4: Kitsune (Mirai) Sparsity (MAZ AUC, 
𝑛
=
25
n=25 alerts)
KitNET Detector Performance: ROC-AUC 0.8816 | Precision 0.9848 | Recall 0.7374 | F1 0.8433 (99th percentile benign threshold: 0.0762).

Method	Reproduced MAZ AUC	Paper Target (Table 5)	Delta vs. Paper	% Features ≤ 0.05
LIME	0.9705	0.650	+0.3205	94.7%
SHAP	0.9496	0.685	+0.2646	91.3%
xNIDS	0.8530	0.774	+0.0790	79.5%
LEMNA	0.2182	0.542	-0.3238	0.0%
Troubleshooting & Known Notes
Colab Restart in Milestones 1–2: condacolab.install() intentionally crashes/restarts the Colab kernel to activate Conda. Simply run Cell 2 onward once the session reconnects.

Harmless Warnings in Milestones 1–2:

conda: error: argument COMMAND: invalid choice: 'tos' can be safely ignored (|| true handles it).

pip's dependency conflict warning regarding typing-extensions after installing jupyter does not affect TensorFlow execution.

TensorFlow CUDA stub messages are expected when running Milestones 1–2 on a CPU runtime.

UCI Streaming in Milestone 4: If the UCI ML Repository is slow or times out while streaming Mirai_dataset.csv.gz, download the dataset manually, mount Google Drive, and set LOCAL_DATA_CSV and LOCAL_LABELS_CSV in Cell 2.

References
xNIDS Paper: Wei et al., "xNIDS: Explaining Deep Learning-based Network Intrusion Detection Systems for Active Intrusion Responses," USENIX Security Symposium, 2023.   
GitHub

Upstream Code: CactiLab/code-xNIDS   
GitHub

Datasets: NSL-KDD | Kitsune Network Attack Dataset (UCI)   
USENIX
