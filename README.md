# AI-101 Machine Learning Assignment — Fall 2026

- **Student Name:** Danial
- **Roll No:** 70177648
- **Section:** A
- **Course:** AI-101: Introduction to Artificial Intelligence (Department of Intelligent Systems, The University of Lahore)
- **Instructor:** Dr. Muhammad Awais
- **GitHub Repository:** [https://github.com/danialamjad-25/AI101-ML-Assignment-70177648](https://github.com/danialamjad-25/AI101-ML-Assignment-70177648)

---

## Summary of Completed Tasks

| Task ID | Pool | Task & Dataset | Best Model | Key Held-Out Test Metrics | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | Pool A (Core) | Breast Cancer Diagnosis (`569` samples, `30` features) | L2 Logistic Regression | **ROC-AUC:** `0.9960`, **F1:** `0.9756` ($\tau=0.50$), **Recall:** `0.9762` ($\tau=0.25$) | [`70177648_A1_Report.pdf`](https://github.com/danialamjad-25/AI101-ML-Assignment-70177648/blob/main/A1_BREAST%20CANCER/REPORT/70177648_A1_Report.pdf.pdf) |
| **A2** | Pool A (Bonus) | Concrete Compressive Strength (`1,005` deduplicated mixes, `8` features) | Gradient Boosting Regressor | **RMSE:** `4.574 MPa`, **MAE:** `2.847 MPa`, **$R^2$:** `0.9194` | [`70177648_A2_Report.pdf`](https://github.com/danialamjad-25/AI101-ML-Assignment-70177648/blob/main/A2_Concrete_Strength/report/A2_Concrete_Strengthreport70177648_A2_Report.pdf.pdf) |
| **A3** | Pool A (Bonus) | California Housing Valuation (`20,640` block groups, `8` raw + `5` spatial/ratio features) | HistGradientBoosting + Spatial/Ratio Features | **RMSE:** `0.4503` (`$45.03k`), **MAE:** `0.2907` (`$29.07k`), **$R^2$:** `0.8463` | [`70177648_A3_Report.pdf`](https://github.com/danialamjad-25/AI101-ML-Assignment-70177648/blob/main/A3_California_Housing/report/report70177648_A3_Report.pdf) |
| **B1** | Pool B (Core) | Fake Job Postings Detection (`17,880` postings, TF-IDF + metadata) | Calibrated Linear SVM | **PR-AUC:** `0.9523`, **F1:** `0.9112` ($\tau=0.320$) | [`70177648_B1_Report.pdf`](https://github.com/danialamjad-25/AI101-ML-Assignment-70177648/blob/main/B1_Fake_Jobs/report/B1_Fake_Jobsreport70177648_B1_Report.pdf) |
| **C3** | Pool C (Core) | Flickr8k Image Captioning (`8,091` images, `40,455` captions) | ResNet-50 + 1-Layer GRU + Beam Search ($k=3$) | **BLEU-1:** `0.6188`, **BLEU-4:** `0.2028` | [`70177648_C3_Report.pdf`](https://github.com/danialamjad-25/AI101-ML-Assignment-70177648/blob/main/C3_Image_Captioning/report/C3_Image_Captioningreport70177648_C3_Report.pdf) |

---

## Repository Structure

```text
AI101-ML-Assignment-70177648/
├── .gitignore
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
│
├── A1_BREAST CANCER/
│   ├── A1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   │   ├── A1_eda_corr.png
│   │   └── A1_roc_cm.png
│   └── REPORT/
│       ├── 70177648_A1_Report.pdf.pdf
│       └── source/70177648_A1_Report.tex
│
├── A2_Concrete_Strength/
│   ├── A2_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   │   ├── A2_eda_corr.png
│   │   └── A2_pred_resid.png
│   └── report/
│       ├── A2_Concrete_Strengthreport70177648_A2_Report.pdf.pdf
│       └── source/70177648_A2_Report.tex
│
├── A3_California_Housing/
│   ├── A3_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   │   ├── A3_eda_geo.png
│   │   └── A3_pred_resid.png
│   └── report/
│       ├── report70177648_A3_Report.pdf
│       └── source/70177648_A3_Report.tex
│
├── B1_Fake_Jobs/
│   ├── B1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   │   ├── B1_eda_class_text.png
│   │   └── B1_pr_cm.png
│   └── report/
│       ├── B1_Fake_Jobsreport70177648_B1_Report.pdf
│       └── source/70177648_B1_Report.tex
│
└── C3_Image_Captioning/
    ├── C3_notebook.ipynb
    ├── data/README.md
    ├── figures/
    │   ├── C3_eda_lengths.png
    │   └── C3_loss_samples.png
    └── report/
        ├── C3_Image_Captioningreport70177648_C3_Report.pdf
        └── source/70177648_C3_Report.tex
