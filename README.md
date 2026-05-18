# Neural Network Exercises – Census Income Classification

## Overview
This project implements a neural network using **PyTorch** to perform **binary classification** on the Census Income dataset from the UCI Machine Learning Repository.

The objective is to predict whether an individual's annual income exceeds **$50,000** based on demographic and employment-related features.

Dataset source: http://archive.ics.uci.edu/ml/datasets/Adult

---

## Features

- Binary income classification
- Handling categorical and continuous variables
- Category encoding
- Embedding layers for categorical features
- Neural network implementation using PyTorch
- Training and evaluation workflow
- Data preprocessing with Pandas and NumPy
- Visualization support using Matplotlib

---

## Dataset Structure

The dataset includes:

### Categorical Features
Examples:
- Workclass
- Education
- Marital Status
- Occupation
- Relationship

### Continuous Features
Examples:
- Age
- Hours per week

### Target Label
- `label`
    - `<=50K`
    - `>50K`

---

## Project Workflow

1. Load Census Income dataset
2. Separate:
   - categorical columns
   - continuous columns
   - target label
3. Convert categorical features into category codes
4. Create embedding sizes
5. Build tensors
6. Train neural network
7. Evaluate performance
8. Test predictions

---

## Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Project Files

```text
Neural-Network-Exercises.ipynb
income.csv
README.md
requirements.txt
