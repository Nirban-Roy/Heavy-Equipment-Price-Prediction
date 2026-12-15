<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16222a,100:3a6073&height=180&section=header&text=Heavy%20Equipment%20Price%20Prediction&fontColor=ffffff&fontSize=38&fontAlignY=35&desc=IIT%20Madras%20Machine%20Learning%20Practice%20Project&descAlignY=58" alt="Heavy Equipment Price Prediction" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=for-the-badge&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

**[🚀 Live demo](https://nirban-roy.github.io/Heavy-Equipment-Price-Prediction/)**

Predicts the auction selling price of used heavy construction equipment.

</div>

🎓 This was my **IIT Madras BS Degree** project for the course *Machine Learning Practice*.

📄 **[Read the project report](Project_Report.pdf)**

## ✨ Features

| Feature | What it does |
| --- | --- |
| 🔍 Exploration | Price distribution, missing values and key relationships |
| 🛠️ New features | Sale date parts, equipment age, hours per year and age group |
| 🧹 Preprocessing | Fills missing values and encodes categories in one pipeline |
| 🌲 Five models | LightGBM, Gradient Boosting, AdaBoost, Extra Trees and SVM |
| 🎛️ Tuning | Randomized search for Gradient Boosting |
| 🧪 Stacking | Ridge regression combines the five predictions |

## 🔄 How it works

```mermaid
%%{init: {"layout": "dagre"}}%%
flowchart LR
    A[("Auction sales data")] --> F["New features"]
    F --> P["Impute and encode"]
    P --> L["LightGBM"]
    P --> G["Gradient Boosting"]
    P --> B["AdaBoost"]
    P --> T["Extra Trees"]
    P --> S["SVM"]
    L --> E["Ridge stacking"]
    G --> E
    B --> E
    T --> E
    S --> E
    E --> O["Predicted price"]

    classDef input fill:#1D4ED8,stroke:#1D4ED8,color:#fff
    classDef process fill:#6D28D9,stroke:#6D28D9,color:#fff
    classDef data fill:#047857,stroke:#047857,color:#fff
    classDef output fill:#B45309,stroke:#B45309,color:#fff
    class A input
    class F,P,L,G,B,T,S process
    class E data
    class O output
```

## ▶️ Run it

1. Open `heavy_equipment_price_prediction.ipynb` on Kaggle.
2. Attach the competition data.
3. Run all the cells. The predictions are saved in `submission.csv`.

## 🗂️ Directory structure

```text
Heavy-Equipment-Price-Prediction/
├── figures/                                  plots used in the report
├── heavy_equipment_price_prediction.ipynb    final notebook
├── Project_Report.pdf                        final project report
└── README.md
```

---

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
