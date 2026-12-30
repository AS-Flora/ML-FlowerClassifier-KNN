# 🌸 Flower Classification using K-Nearest Neighbors (KNN)

**University of Global Village (UGV) — Machine Learning Sessional**  
**Project 01**

---

## 📌 Project Overview

This project implements a machine learning model for classifying Iris flowers using the **K-Nearest Neighbors (KNN)** algorithm.

The model uses the measurements of Iris flowers to predict their species.

The project demonstrates a complete basic machine learning workflow:

1. Loading the dataset
2. Exploring the data
3. Separating features and target
4. Splitting the dataset into training and testing sets
5. Feature scaling
6. Training a KNN classifier
7. Making predictions
8. Evaluating the model
9. Predicting the species of a new flower

---

## 🎯 Objective

The main objective of this project is to understand and implement the **K-Nearest Neighbors classification algorithm** using Python and Scikit-learn.

The model learns from existing Iris flower measurements and predicts the species of previously unseen flowers.

---

## 🌼 Dataset

This project uses the built-in **Iris dataset** provided by Scikit-learn.

The dataset contains measurements of three Iris flower species:

- Iris setosa
- Iris versicolor
- Iris virginica

Each flower contains four features:

- Sepal length
- Sepal width
- Petal length
- Petal width

The Iris dataset is loaded directly using Scikit-learn, so no external dataset download is required.

---

## 🤖 Machine Learning Algorithm

### K-Nearest Neighbors (KNN)

KNN is a supervised machine learning algorithm used for classification.

For this project, the model uses:

```text
n_neighbors = 3
````

This means that when making a prediction, the model considers the **3 nearest training examples** and uses them to determine the predicted class.

---

## ⚙️ Machine Learning Workflow

### 1. Load the Dataset

The Iris dataset is loaded using:

```python
from sklearn.datasets import load_iris

iris = load_iris()
```

The dataset is then converted into a Pandas DataFrame.

---

### 2. Data Exploration

The project examines the first few records of the dataset and checks for missing values.

---

### 3. Feature and Target Separation

The flower measurements are used as input features (`X`), while the flower species is used as the target (`y`).

```text
X → Flower measurements
y → Flower species
```

---

### 4. Train-Test Split

The dataset is divided into:

* **80% training data**
* **20% testing data**

A fixed random state is used to make the experiment reproducible.

---

### 5. Feature Scaling

Feature scaling is important for KNN because KNN uses distance to determine neighboring observations.

The project uses `StandardScaler` to standardize the features.

The scaler is fitted only on the training data and then applied to the test data.

---

### 6. Model Training

A KNN classifier is created with:

```python
KNeighborsClassifier(n_neighbors=3)
```

The model is then trained using the scaled training data.

---

### 7. Prediction

The trained model predicts the flower species for the test dataset.

---

### 8. Model Evaluation

The project evaluates the model using:

* Accuracy
* Classification report
* Confusion matrix

The classification report provides:

* Precision
* Recall
* F1-score

---

### 9. New Flower Prediction

The project also demonstrates how the trained model can predict the species of a completely new flower based on its measurements.

Example:

```text
Sepal Length = 5.1
Sepal Width  = 3.5
Petal Length = 1.4
Petal Width  = 0.2
```

The new input is scaled using the **same scaler learned from the training data** before making the prediction.

---

## 🛠️ Technologies Used

* **Python**
* **NumPy**
* **Pandas**
* **Scikit-learn**
* **Jupyter Notebook**
* **VS Code**

---

## 📁 Project Structure

```text
P1_FlowerClassifierKNN/
│
├── .venv/
│
├── data/
│
├── models/
│
├── notebooks/
│   └── flower_classifier.ipynb
│
├── results/
│
├── src/
│   └── flower_classifier.py
│
├── .gitignore
├── README.md
└── requirements.txt
```

### Folder Description

| Folder/File        | Purpose                                     |
| ------------------ | ------------------------------------------- |
| `.venv/`           | Project-specific Python virtual environment |
| `data/`            | Dataset-related files                       |
| `models/`          | Saved machine learning models               |
| `notebooks/`       | Jupyter notebooks and experiments           |
| `results/`         | Experiment results and generated outputs    |
| `src/`             | Python source code                          |
| `.gitignore`       | Files and folders excluded from Git         |
| `README.md`        | Project documentation                       |
| `requirements.txt` | Python package dependencies                 |

---

## 🚀 Setup and Installation

### 1. Clone or open the project

Open the project folder in VS Code.

### 2. Create a virtual environment

```powershell
python -m venv .venv
```

### 3. Activate the virtual environment

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks the activation script, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Then activate the environment again:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```powershell
pip install -r requirements.txt
```

### 5. Select the Python environment in VS Code

Open:

```text
notebooks/flower_classifier.ipynb
```

Select the project's:

```text
P1_FlowerClassifierKNN\.venv
```

Python environment as the Jupyter kernel.

---

## ▶️ Running the Project

Open:

```text
notebooks/flower_classifier.ipynb
```

Run the notebook cells from top to bottom.

The notebook contains the complete machine learning workflow, including data loading, preprocessing, model training, evaluation, and new flower prediction.

---

## 📊 Evaluation

The model is evaluated using:

```text
Accuracy
Classification Report
Confusion Matrix
```

The exact evaluation results are generated when the notebook is executed.

---

## 📚 Learning Outcomes

Through this project, the following concepts are practiced:

* Supervised machine learning
* Classification
* K-Nearest Neighbors
* Feature and target separation
* Train-test splitting
* Feature scaling
* Model training
* Model prediction
* Accuracy measurement
* Precision, recall, and F1-score
* Confusion matrix
* Making predictions on new data
* Python virtual environments
* Jupyter notebooks
* Basic machine learning project organization

---

## 🔮 Future Improvements

Possible future improvements include:

* Experimenting with different values of `k`
* Comparing KNN with other classification algorithms
* Visualizing the Iris dataset
* Visualizing the confusion matrix
* Comparing model performance with and without feature scaling
* Performing cross-validation
* Adding hyperparameter tuning
* Saving the trained model
* Creating a simple user interface for flower prediction

---

## 👩‍💻 Author

**Anita Sultana Flora**

Computer Science Student
University of Global Village (UGV)

---

## 📄 License

This project is created for educational and academic purposes.
