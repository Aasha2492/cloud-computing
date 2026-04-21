# 🚀 Lab 32 — Cloud-Based Jupyter Environment & Machine Learning

**Course:** Data Science — Week 7  
**Topic:** Cloud Computing for Data Science  
**Platform:** Google Colab  
**Estimated Time:** 30–45 minutes  

---

## 📌 Description

A cloud-based ML lab using Google Colab to train a Random Forest on the Iris dataset, save the model to Drive, and explore GPU acceleration — no local setup needed.

---

## 🎯 Learning Objectives

By the end of this lab, students will be able to:

1. Launch and configure a Jupyter Notebook in the cloud using Google Colab
2. Enable and verify a free GPU runtime (NVIDIA T4)
3. Mount Google Drive to persist files across sessions
4. Install Python libraries in a cloud environment using `pip`
5. Load, explore, and visualize a real-world dataset
6. Train, evaluate, and save a machine learning model
7. Reload a saved model and make predictions on new data

---

## 📁 File Structure

```
Lab32/
├── Lab_Cloud_Jupyter_Setup.ipynb     # Main lab notebook (Steps 1–9)
├── Lab32_BonusChallenge.ipynb        # Bonus homework notebook (Tasks 1–5)
└── README.md                         # This file
```

---

## ⚙️ Prerequisites

| Requirement | Details |
|-------------|---------|
| Google Account | Required to access Colab and Drive |
| Browser | Chrome or Firefox recommended |
| Python knowledge | Basic (variables, functions, imports) |
| Local installation | ❌ None needed — everything runs in the cloud |

---

## 🔬 Lab Steps Overview

| Step | Title | What You Do |
|------|-------|-------------|
| 1 | Check the Machine | Inspect CPU, RAM, and disk via shell commands |
| 2 | Enable Free GPU | Switch runtime to T4 GPU; verify with `nvidia-smi` |
| 3 | Mount Google Drive | Connect Drive for permanent file storage |
| 4 | Install Libraries | Install `yellowbrick` using `!pip install` |
| 5 | Load Dataset | Load the Iris flower dataset via scikit-learn |
| 6 | Visualize Data | Create a seaborn pairplot colored by species |
| 7 | Train ML Model | Train a RandomForestClassifier (80/20 split) |
| 8 | Save the Model | Persist the trained model to Drive using `joblib` |
| 9 | Load & Predict | Reload the model and predict on new flower data |

---

## 🏆 Bonus Challenge (Homework)

| Task | Description | Key Concept |
|------|-------------|-------------|
| 1 | Swap in `LogisticRegression` | Model comparison |
| 2 | Change `test_size` to `0.5` | Train/test split effect |
| 3 | Repeat pipeline on Wine dataset | Dataset generalization |
| 4 | Plot `feature_importances_` | Feature analysis |
| 5 | Detect GPU with TensorFlow | Deep learning setup |

---

## 📦 Libraries Used

| Library | Purpose |
|---------|---------|
| `pandas` | Data manipulation and exploration |
| `numpy` | Numerical operations |
| `matplotlib` | Core plotting |
| `seaborn` | Statistical visualizations |
| `scikit-learn` | ML models, datasets, metrics |
| `joblib` | Saving and loading ML models |
| `yellowbrick` | ML visualization helpers |
| `tensorflow` | GPU detection (Bonus Task 5) |

---

## 🚀 How to Run

1. Go to [https://colab.research.google.com](https://colab.research.google.com)
2. Upload `Lab_Cloud_Jupyter_Setup.ipynb` via **File → Upload notebook**
3. Enable GPU: **Runtime → Change runtime type → T4 GPU → Save**
4. Click **File → Save a copy in Drive** to keep your own editable copy
5. Run cells top to bottom using `Shift + Enter`
6. For the bonus, open `Lab32_BonusChallenge.ipynb` and run the **Setup cell first**

---

## 💾 Output Files

After completing the lab, the following files will be saved to your Google Drive under `DS_Lab_Week7/`:

| File | Description |
|------|-------------|
| `iris_rf_model.pkl` | Trained RandomForest model on Iris dataset |
| `wine_rf_model.pkl` | Trained RandomForest model on Wine dataset (Bonus Task 3) |

---

## 📤 Submission

Save your completed notebook to Google Drive and share the link via the class portal.

**Filename format:**
```
Lab32_Cloud_YourName_RollNumber.ipynb
Lab32_Bonus_YourName_RollNumber.ipynb
```

---

## 📝 Notes

- Colab sessions reset after inactivity — always save to Drive before closing
- If `nvidia-smi` returns "command not found", GPU was not enabled correctly
- `random_state=42` is used throughout for reproducibility
- The Iris dataset has 150 samples; the Wine dataset has 178 samples across 3 classes

---

*Lab 32 — Data Science Week 7 | Cloud Computing for Data Science*
