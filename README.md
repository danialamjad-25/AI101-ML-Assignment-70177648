# AI-101 Machine Learning Portfolio Assignment (Fall 2026)

Student Name: Danial Amjad
Roll Number:70177648
Section:A
Course:AI-101 - Introduction to Artificial Intelligence
Institution: Department of Intelligent Systems, The University of Lahore
Instructor:Dr. Muhammad Awais
GitHub Repository:https://github.com/DanialAmjad-32/AI101-ML-Assignment-70177648

## Summary of Completed Tasks

| Pool | Task ID | Problem Title | Dataset | Best Model / Pipeline | Primary Test Metric | Report PDF |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A** (Tabular) | **A1** | Breast Cancer Diagnosis | Wisconsin Breast Cancer (569 samples, 30 features) | Logistic Regression ($C=1.0$, $\tau=0.490$) | **ROC-AUC: 0.9960** \| Recall: 0.9524 \| F1: 0.9524 | [`70177648_A1_Report.pdf`](A1_Breast_Cancer/report/70177648_A1_Report.pdf) |
| **Pool B** (Text / Tabular) | **B1** | Fraudulent Job Posting Detection | EMSCAD (17,880 postings, 19.6:1 imbalance) | Calibrated Linear SVM ($C=2.0$, $\tau=0.320$) | **PR-AUC: 0.9523** \| F1: 0.9112 \| Acc: 0.9916 | [`70177648_B1_Report.pdf`](B1_Fake_Jobs/report/70177648_B1_Report.pdf) |
| **Pool C** (Multimodal Seq2Seq) | **C3** | Automatic Image Captioning | Flickr8k (8,000 images, 40,000 captions) | ResNet-50 + 1-Layer GRU + Beam ($k=3$) | **BLEU-1: 0.6188** \| **BLEU-4: 0.2028** | [`70177648_C3_Report.pdf`](C3_Image_Captioning/report/70177648_C3_Report.pdf) |

---

## Repository Structure

AI101-ML-Assignment-70177648/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/ (A1_eda_corr.png, A1_roc_cm.png)
│   └── report/ (70177648_A1_Report.pdf, source/70177648_A1_Report.tex)
├── B1_Fake_Jobs/
│   ├── B1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/ (download.png, download (1).png)
│   └── report/ (70177648_B1_Report.pdf, source/70177648_B1_Report.tex)
└── C3_Image_Captioning/
    ├── C3_notebook.ipynb
    ├── data/README.md
    ├── figures/ (C3_eda_samples.png, C3_results_qualitative.png)
    └── report/ (70177648_C3_Report.pdf, source/70177648_C3_Report.tex)

 Environment & Reproducibility

1. **Install Dependencies:** `pip install -r requirements.txt`
2. **Run Notebooks:** Each task folder contains a self-contained Colab notebook (`A1_notebook.ipynb`, `B1_notebook.ipynb`, `C3_notebook.ipynb`) with fixed random seeds (`SEED = 42`) and leak-free preprocessing pipelines. Task **C3** was executed on an NVIDIA Tesla T4 GPU.
3. **Compile LaTeX Reports:** All IEEE two-column `.tex` sources reside in each task's `report/source/` folder and compile in Overleaf via `pdflatex`.
