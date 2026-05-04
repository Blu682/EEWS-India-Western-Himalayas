### A Deep Learning Prediction Model for On-Site Earthquake Early Warning System in India

This notebook (`executable.ipynb`) loads a trained deep-learning model (`EEWS_Himalayas.pkl`) to predict **5%-damped elastic response spectral acceleration, Sa(T)** from early P-wave parameters for on-site earthquake early warning applications.

---

#### Required Files

| File | Description |
|------|-------------|
| executable.ipynb | Main executable notebook used to generate predictions |
| EEWS_Himalayas.pkl | Trained deep learning model (required) |
| InputFormat_Option2.xlsx | Sample batch input format (optional) |

---
---

#### Execution Modes

When the notebook starts, choose:

**A.** Local environment / local machine  
**B.** Google Colab  

---

###### A. Local Environment 

Choose file source:

**i.** Clone from GitHub   
**ii.** Enter custom folder path  
**iii.** Use current folder  

---

###### B. Google Colab

Choose:

**a.** Clone from GitHub  
**b.** Use Google Drive  
**c.** Use current /content folder  

---
---

#### Platform-Specific Setup

---

###### Windows 10 / 11

-Install Python 3.12  
https://www.python.org/downloads/

-Install dependencies:

pip install cloudpickle pandas numpy openpyxl scikit-learn==1.6.1 jupyter

-Run:

jupyter notebook

---

###### macOS (Intel / Apple Silicon)

-Install Python:

brew install python@3.12

-Create environment:

python3.12 -m venv eews_env
source eews_env/bin/activate

-Install dependencies:

pip install cloudpickle pandas numpy openpyxl scikit-learn==1.6.1 jupyter

-Run:

jupyter notebook

---

###### Linux (Ubuntu)

sudo apt install python3.12 python3.12-venv

python3.12 -m venv eews_env
source eews_env/bin/activate

pip install cloudpickle pandas numpy openpyxl scikit-learn==1.6.1 jupyter

---
---

#### Prediction Modes

Option 1 — Single sample prediction  
Option 2 — Batch prediction (Excel/CSV)

-Required batch columns:

PGA, PGD, CAV, Ia, Fp, Tsig, Sc, dir

---
---

#### Output

Predicted Sa(T) values at 27 periods (g) saved as Excel file in working directory.

---
---

#### Key Notes

• Python 3.12.x is recommended  
• Python 3.13+ may cause model loading errors  
• Place model file in same folder for easiest execution  
• GitHub repository is provided for easy cloning  
• Supplementary executable notebook is recommended for use  

---
---

#### Citation

If you use this model or code, please cite:

Podili, B., Neelamraju, P. M., Basu, J., & Raghukanth, S. T. G., (2026) "*A deep learning prediction model for on-site earthquake early warning system in India.*", Journal of Seismology 

---
---

#### Alternative Repository

https://github.com/PavanMohanN/EEW_system_Variational
