# Iris Flower Species Classification Using Machine Learning

## Project Overview
This project predicts the species of an Iris flower from four measurements using two supervised machine-learning classifiers:
- Decision Tree Classifier
- K-Nearest Neighbors (KNN), with k=5

The project uses the built-in Iris dataset provided by scikit-learn.

## Dataset
- Dataset: Iris
- Records: 150
- Input features: sepal length, sepal width, petal length, and petal width (all in cm)
- Target classes: Setosa, Versicolor, and Virginica
- Dataset source: https://scikit-learn.org/stable/auto_examples/datasets/plot_iris_dataset.html

The dataset is loaded directly in the notebook using `sklearn.datasets.load_iris()`, so a separate dataset file is not required.

## Project Files
- `Iris_Flower_Classification.ipynb` — Jupyter Notebook containing the implementation and outputs.
- `bscs-24s-0165_Nosheen_ML_Project.pdf` — Project report.
- `decision_tree_model.pkl` — Saved Decision Tree model.
- `knn_model.pkl` — Saved KNN model.
- `scaler.pkl` — Saved StandardScaler used by KNN.
- `requirements.txt` — Python dependencies.

## Requirements
- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- Packages listed in `requirements.txt`

## Setup Instructions
1. Install Python.
2. Open a terminal in the project folder.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Iris_Flower_Classification.ipynb`.
6. Run the notebook cells from top to bottom.

## Method
1. Load and inspect the Iris dataset.
2. Separate the four input features (`X`) and target labels (`y`).
3. Split the data into 70% training and 30% testing sets using `random_state=42` and `stratify=y`.
4. Scale features using `StandardScaler` for KNN.
5. Train a Decision Tree model and a KNN model (`n_neighbors=5`).
6. Evaluate both models using accuracy, classification reports, and confusion matrices.

## Results From the Uploaded Notebook
- Decision Tree accuracy: **93.33%**
- KNN accuracy: **91.11%**

These results correspond to the notebook run with the specified train/test split. Results may differ if the split or model settings are changed.

## GitHub Repository
Add the URL of the published project repository here after creating it:
`[PASTE YOUR WORKING GITHUB REPOSITORY URL HERE]`

## Student Information
- Student: Nosheen
- Roll Number: bscs-24s-0165
- Program / Section: BS Computer Science / cs6
- Course: Machine Learning Lab — Assignment 4
- Instructor: Mam Hafsa Tariq
- Submission Date: 27-12-2026
