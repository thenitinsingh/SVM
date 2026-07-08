# Mushroom Classification using Support Vector Machine (SVM) 
## Project Overview

This project demonstrates the implementation of a **Support Vector Machine (SVM)** classifier using Scikit-learn to predict whether a mushroom is **edible** or **poisonous**.

Since the dataset consists entirely of categorical features, Label Encoding is applied before training the model. The notebook also visualizes the SVM decision boundary using two selected features and Principal Component Analysis (PCA).

## Dataset
**Dataset:** `mushrooms.csv`
The dataset contains various physical characteristics of mushrooms, such as:

- Cap Shape
- Cap Color
- Odor
- Gill Color
- Habitat
- Population
- And many more...

### Target Variable

- `e` → Edible
- `p` → Poisonous

---

## Workflow

1. Import required libraries
2. Load the dataset
3. Perform data inspection
4. Handle categorical features using Label Encoding
5. Split data into training and testing sets
6. Train an SVM classifier
7. Evaluate model performance
8. Visualize the decision boundary
9. Apply PCA for 2D visualization

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Machine Learning Algorithm

Support Vector Machine (SVM)

Kernel used:
- RBF (Radial Basis Function)

---

## Project Structure

```
├── SVM.ipynb
├── mushrooms.csv
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone <repository-url>
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
SVM.ipynb
```

Run all cells sequentially.

---

## Output

The notebook provides:

- Training Accuracy
- Testing Accuracy
- SVM model training
- Decision boundary visualization
- PCA-based visualization of classification

---

## Learning Objectives

This project helps understand:

- Support Vector Machines
- Classification problems
- Label Encoding
- Train-Test Split
- Decision Boundary Visualization
- PCA for dimensionality reduction

---

## Author

Nitin Singh
