# Data Mining – Clustering & Classification

An interactive desktop application for exploring, comparing, and evaluating machine-learning algorithms. Developed by **Yasmine Saidj** as an academic Data Mining project at **USTHB – Faculty of Computer Science**.

The application brings together unsupervised clustering and supervised classification in one PyQt5 interface. Users can load datasets, preprocess data, run algorithms, inspect evaluation metrics, and explore visual results.

## Screenshots

### Main application interface

![Main application interface](assets/interface.png)

### Clustering evaluation

![Evaluation metrics and comparison](assets/clustering.png)

### Hierarchical clustering

![Dendrograms](assets/dendrograms.png)

### PCA explained variance

![PCA explained variance](assets/pca.png)

### Classification

![Classification interface](assets/classification.png)

![Classification results](assets/graphiques.png)

## Features

### Data loading and preprocessing

- Load datasets from CSV files and generate sample data for testing.
- Preview data and inspect descriptive statistics.
- Detect numerical columns and handle missing values using the mean, median, or mode.
- Normalize features using **Z-score** or **Min-Max** scaling.
- Reduce dimensionality with **Principal Component Analysis (PCA)**.

### Unsupervised learning – Clustering

Five clustering algorithms are available:

- **K-Means**
- **AGNES** (Agglomerative Hierarchical Clustering)
- **DBSCAN**
- **DIANA** (Divisive Analysis; simplified implementation)
- **K-Medoids**

The application also includes an Elbow Method tool to help choose the number of clusters.

### Supervised learning – Classification

The project report describes the following classification methods:

- **K-Nearest Neighbors (K-NN)**
- **Naive Bayes**
- **C4.5 Decision Tree**
- **Support Vector Machine (SVM)**

### Evaluation and visualization

- Silhouette Score
- Calinski–Harabasz Index
- Davies–Bouldin Index
- 2D and 3D scatter plots
- Dendrograms and cluster distribution histograms
- Elbow curve and PCA explained-variance visualization
- Export of clustered results to CSV

## Technologies

- **Python**
- **PyQt5** – desktop graphical interface
- **Pandas** and **NumPy** – data manipulation and numerical computing
- **Scikit-learn** – machine-learning algorithms and preprocessing
- **SciPy** – scientific and hierarchical clustering utilities
- **Matplotlib** and **Seaborn** – data visualization

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/data-mining-clustering-classification.git
cd data-mining-clustering-classification
```

### 2. Create and activate a virtual environment (recommended)

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install PyQt5 pandas numpy scikit-learn scipy matplotlib seaborn
```

### 4. Run the application

After adding the application source code to the repository, run its main Python file. For example, if the entry point is `main.py`:

```bash
python main.py
```

> **Note:** Update the entry-point command if your main Python file has a different name. The source code and dependency versions should be included in the repository for a fully reproducible setup.

## Author

- **Yasmine Saidj**

**Institution:** University of Science and Technology Houari Boumediene (USTHB)  
**Faculty:** Faculty of Computer Science  
**Module:** Data Mining  
**Academic project date:** December 2025

---

_Academic project – Data Mining._
