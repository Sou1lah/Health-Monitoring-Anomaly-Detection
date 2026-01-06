## **To-Do List: Health Monitoring Anomaly Detection**

### Summary (quick status)
- ✅ Data loading, basic exploration, outlier removal, scaling, PCA/UMAP/t-SNE embeddings and 3D plots are implemented in `notebook/load_vital_signs.ipynb`.
- ⚠️ Missing-value imputation, anomaly detection modeling, scoring, thresholding and evaluation are **not yet implemented** and are the immediate next steps.

---

### **1. Data Preparation** 🔧
- [x] Load patient vitals dataset (notebook: `load_vital_signs.ipynb`) ✅
- [x] Explore data: ranges, missing values, outliers ✅
- [ ] Finalize missing-value handling (e.g., median imputation or interpolation) ⚠️
- [x] Normalize / standardize features and save scaled datasets ✅
- [ ] Optional: create time windows for temporal analysis (future)

---

### **2. Model Selection**

* [ ]  Decide on method:
  * Classical: Isolation Forest, One-Class SVM, Z-score
  * Neural: Autoencoder (recommended for multi-feature vitals)
* [ ]  Set model hyperparameters (layers, latent size for autoencoder; n\_estimators for Isolation Forest)

---

### **3. Training**

* [ ]  Train model on “normal” patient data (or entire dataset if labels unknown)
* [ ]  Monitor training loss (for autoencoder)

---

### **4. Anomaly Detection**

* [ ]  Compute anomaly scores:
  * Autoencoder → reconstruction error
  * Isolation Forest / One-Class SVM → anomaly score
* [ ]  Set threshold for anomalies (e.g., 95th percentile of training error)
* [ ]  Flag patient records exceeding threshold as anomalies

---

### **5. Evaluation**

* [ ]  If labeled anomalies exist: compute precision, recall, F1-score
* [ ]  Otherwise: visualize flagged anomalies to check plausibility

---

### **6. Visualization**

* [ ]  Plot time-series vitals highlighting anomalies
* [ ]  Optional: 2D/3D latent space visualization (PCA/t-SNE on autoencoder features)
* [ ]  Optional: real-time dashboard with `plotly` or `streamlit`

---

### **7. Engineering & Reproducibility** 🔁
- [ ] Refactor notebook into modular functions (data.load, data.clean, model.train, model.score, viz)
- [ ] Add `requirements.txt` and minimal test(s) to run the notebook end-to-end
- [ ] Add small CI or a script to run the notebook and verify outputs

---

### **8. Optional Enhancements** ✨
- [ ] Clustering + anomaly detection to identify anomaly types
- [ ] Alerts/streaming dashboard (Streamlit / Dash) for real-time monitoring

---

> Notes:
> - I marked the immediate implementation task (Isolation Forest baseline) **in progress** so we can begin experiments and iterate quickly.
> - If you want, I can: (a) implement the Isolation Forest baseline now in the notebook; or (b) implement the Autoencoder instead — tell me which you prefer as the next coding step.
