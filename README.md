# Decision Tree Experiments for Machine Learning

This repository contains a collection of Python scripts demonstrating the implementation of **Decision Tree** algorithms on various datasets. The projects range from simple classification tasks (Iris, Play Tennis) to more complex sentiment analysis (IMDB).

## 📂 Project Structure

```
├── Dataset/                # Contains the dataset CSV files
│   ├── iris.csv
│   ├── Play Tennis.csv
│   └── IMDB Dataset (4).csv
├── decision_tree_iris.py   # Decision Tree on Iris dataset
├── decision_tree_tennis.py # ID3 Algorithm on Play Tennis dataset
├── decision_tree_imdb.py   # Sentiment Analysis on IMDB dataset using Decision Tree
└── README.md               # Project documentation
```

## 🚀 Getting Started

### Prerequisites

-   **Python 3.x**
-   Required libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `pydotplus`, `ipython`

You can install the dependencies using pip:

```bash
pip install pandas numpy scikit-learn matplotlib pydotplus ipython
```

Note: Accessing the `Dataset` folder requires the CSV files to be present in a subdirectory named `Dataset`.

---

## 🧪 Experiments

### 1. Iris Flower Classification
*   **File:** `decision_tree_iris.py`
*   **Description:** Classifies Iris flowers into three species (Setosa, Versicolor, Virginica) based on sepal and petal measurements.
*   **Key Features:**
    *   Loads `iris.csv`.
    *   Splits data into training and testing sets.
    *   Trains a Decision Tree Classifier.
    *   Evaluates accuracy.

**Run execution:**
```bash
python decision_tree_iris.py
```

### 2. Play Tennis Prediction
*   **File:** `decision_tree_tennis.py`
*   **Description:** Predicts whether to play tennis based on weather conditions (Outlook, Temperature, Humidity, Wind).
*   **Key Features:**
    *   Loads `Play Tennis.csv`.
    *   Encodes categorical data using `LabelEncoder`.
    *   Trains a Decision Tree Classifier using `entropy` criterion.
    *   Predicts outcomes for custom inputs.

**Run execution:**
```bash
python decision_tree_tennis.py
```

### 3. IMDB Sentiment Analysis
*   **File:** `decision_tree_imdb.py`
*   **Description:** Performs sentiment analysis on movie reviews to classify them as positive or negative.
*   **Key Features:**
    *   Loads `IMDB Dataset (4).csv` (latin-1 encoded).
    *   Preprocesses text (removes HTML tags, punctuation, special characters).
    *   Uses `CountVectorizer` and `TfidfVectorizer` for feature extraction.
    *   Compares `DecisionTreeClassifier` and `LogisticRegression`.

**Run execution:**
```bash
python decision_tree_imdb.py
```

## 📊 Results

Each script outputs the accuracy score of the trained model on the test set.
-   **Iris**: Typically achieves ~95-100% accuracy.
-   **Play Tennis**: Accuracy varies due to the small dataset size.
-   **IMDB**: Provides accuracy metrics for both Decision Tree and Logistic Regression models.

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements or bug fixes.


---
## Author

**Yeshwanth Goud**

*Data Scientist | Full Stack & ML Enthusiast*

*Created for educational purposes to demonstrate Machine Learning Concepts.*

