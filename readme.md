**Name: Tejashri Kelhe**   

**Title: Census Income Classification and Marketing Segmentation**

This code solves two tasks on the Census CPS dataset:  
1\) Train and validate a classifier predicting whether income is \`\<=50K\` or \`\>50K\`  
2\) Build a segmentation model (marketing personas) for the same population

The implementation is in a single Jupyter/Colab notebook.

\---

**\#\# Files in this ZIP**  
\- census data.ipynb  
\- census\_clean.csv  
\- README.md  
\- report.pdf 

Important:  
The notebook currently contains Google Colab \+ Drive mounting code by default.  
For ZIP submission, you should run using the local CSV path described below.

\---

**\#\# Requirements**  
\- Python 3.9+  
\- Jupyter Notebook OR Google Colab

Python packages:  
\- numpy, pandas, matplotlib, scipy  
\- scikit-learn  
\- catboost, lightgbm, xgboost  
\- kmodes

\---

**\#\# How to Run**

**\#\#\# Option A: Local execution ( for ZIP)**  
1\) Unzip the folder.  
2\) Install dependencies:  
   pip install numpy pandas matplotlib scipy scikit-learn catboost lightgbm xgboost kmodes  
3\) Open the notebook:  
   jupyter notebook

4\) IMPORTANT: Update the dataset path inside the notebook:  
   Change:  
     dataset\_path \= "/content/drive/MyDrive/census\_clean.csv"  
   To:  
     dataset\_path \= "your\_file\_path/census\_clean.csv"

5\) Also comment out (or skip) the Google Drive mount cell if running locally:  
   from google.colab import drive  
   drive.mount('/content/drive')

6\) Run all cells top to bottom.

\---

**\#\#\# Option B: Google Colab**  
1\) Upload the ZIP contents (or upload the notebook \+ census\_clean.csv).  
2\) Run the first cell to install dependencies:  
   pip install catboost lightgbm xgboost kmodes  
3\) If using Google Drive, keep the existing mount code and ensure the CSV exists at:  
   /content/drive/MyDrive/census\_clean.csv  
   OR update dataset\_path to the uploaded file location.  
4\) Run all cells top to bottom.

\---

**\#\# What the Notebook Produces**

**\#\#\# Classification**  
\- Uses sample weights during training and evaluation  
\- Trains and compares:  
  \- RandomForest, XGBoost, LightGBM, CatBoost  
\- Selects best model by weighted PR-AUC (then weighted ROC-AUC)  
\- Tunes a validation threshold (default threshold search, then final evaluation)  
\- Reports weighted ROC-AUC, PR-AUC, precision, recall, F1, and confusion matrix  
\- Shows CatBoost feature importance

**\#\#\# Segmentation**  
\- Uses a reduced feature set driven by classifier feature importance  
\- Applies skew correction for highly skewed numeric fields (log1p)  
\- Evaluates clustering approaches:  
  \- KMeans (one-hot), GMM (SVD), K-Prototypes (mixed data)  
\- Default final selection in the notebook:  
  \- FINAL\_SEG\_MODEL \= kprototypes  
  \- FINAL\_K \= 8

\---

**\#\# Reproducibility**  
\- Random seed is fixed (RANDOM\_STATE \= 42\)  
\- Results should be reproducible when run end-to-end

\---

**\#\# Notes**  
\- census\_clean.csv is the cleaned dataset used by the notebook (40 features \+ weight \+ label).  
\- Some code for rebuilding the clean CSV from raw files exists in the notebook but is commented out.

