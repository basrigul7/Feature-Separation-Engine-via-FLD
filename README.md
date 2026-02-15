# Linear Discriminant Analysis & Fisher’s Projection Suite

NOTE: Use maini branch


This project explores high-dimensional data classification through **Fisher's Linear Discriminant (FLD)**. It focuses on finding the optimal projection vectors to maximize class separability and compares the efficiency of 1D linear projections against 2D feature space representations.

## 🎯 Overview
The core objective of this repository is to implement and analyze dimensionality reduction techniques. By using the Fisher Criterion, the project demonstrates how to project multi-feature data into a lower-dimensional space while preserving (or enhancing) the distinctness between different categories.

## 🚀 Key Features
* **Fisher’s Linear Discriminant Implementation:** Custom implementation of the FLD algorithm to compute optimal projection weights.
* **Dimensionality Reduction:** Techniques to reduce high-dimensional datasets while maintaining maximum variance between classes.
* **Comparative Analysis:** Detailed comparison between **1D FLD Projections** and **2D Feature Pairings**.
* **Advanced Visualizations:** Automated generation of class-separability histograms and scatter plots to evaluate model performance.

## 📊 Technical Insights
Based on the analysis conducted within the project:
* **1D Projection Efficiency:** The 1D Fisher projection provides a robust separation of class means, effectively condensing 6-dimensional information into a single axis with minimal overlap.
* **The 2D Trade-off:** While certain 2D feature pairs show high success, they often discard valuable information from other features.
* **True Separability Potential:** The FLD approach reflects the "true potential" of the dataset by utilizing the entire feature set, offering a more holistic classification than simple feature selection.

## 🛠️ Installation & Usage

### Prerequisites
Ensure you have Python installed along with the following libraries:
```bash
pip install numpy pandas matplotlib seaborn
