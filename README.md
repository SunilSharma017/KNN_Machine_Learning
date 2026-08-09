# KNN Machine Learning - Real-Time Classification Project

## 📌 Overview
This repository contains a complete implementation of the K-Nearest Neighbors (KNN) machine learning algorithm using real-time datasets. The project demonstrates how KNN can be effectively used for classification tasks with multiple input features and a single output column.

## 🎯 Key Features
- Real-time dataset for practical learning
- KNN implementation from scratch and using scikit-learn
- Multiple input features (2-4 columns) with 1 output column
- Comprehensive visualization of classification boundaries
- Model evaluation with accuracy metrics and confusion matrix

## 📊 Dataset Information
The dataset used in this project contains real-world data with the following structure:

### Input Features (4 columns):
| Column Name | Description | Data Type |
|-------------|-------------|-----------|
| feature_1 | First input attribute | Numeric |
| feature_2 | Second input attribute | Numeric |
| feature_3 | Third input attribute | Numeric |
| feature_4 | Fourth input attribute | Numeric |

### Output Column (1 column):
| Column Name | Description | Data Type |
|-------------|-------------|-----------|
| target_class | Predicted class label | Categorical |

### Sample Data:
feature_1, feature_2, feature_3, feature_4, target_class
5.1, 3.5, 1.4, 0.2, 0
4.9, 3.0, 1.4, 0.2, 0
6.2, 2.8, 4.8, 1.8, 1
5.7, 2.8, 4.1, 1.3, 1
6.3, 3.3, 6.0, 2.5, 2

## 📸 Class Screenshots
The following visualizations demonstrate the class distribution and model performance:

### 1. Data Visualization
![Data Visualization](screenshots/data_visualization.png)
*Scatter plot showing the distribution of classes based on input features*

### 2. KNN Classification Results
![KNN Classification](screenshots/knn_classification.png)
*Visualization of KNN classification boundaries for different K values*

### 3. Confusion Matrix
![Confusion Matrix](screenshots/confusion_matrix.png)
*Confusion matrix showing model performance across all classes*

### 4. Accuracy Comparison
![Accuracy Comparison](screenshots/accuracy_comparison.png)
*Comparison of accuracy for different K values*

## 🛠️ Python Files

### 1. knn_implementation.py
This file contains the core KNN implementation from scratch.

Key Functions:
- calculate_distance(): Computes Euclidean distance between data points
- predict(): Predicts class for new data points using KNN algorithm
- evaluate(): Calculates model accuracy and other metrics

Key Features:
- Manual implementation of KNN algorithm
- Customizable distance metrics (Euclidean, Manhattan)
- Cross-validation support

### 2. knn_scikit_learn.py
Implementation using scikit-learn library for comparison.

Key Functions:
- train_model(): Trains KNN model using scikit-learn
- predict_labels(): Makes predictions on test data
- evaluate_model(): Evaluates model performance

Key Features:
- Uses scikit-learn's KNeighborsClassifier
- Feature scaling with StandardScaler
- Grid search for optimal K value

### 3. data_preprocessing.py
Data preprocessing and feature engineering.

Key Functions:
- load_data(): Loads the dataset from CSV file
- preprocess_data(): Handles missing values and scaling
- split_data(): Splits data into train/test sets

Key Features:
- Feature scaling (MinMaxScaler, StandardScaler)
- Train-test split (80-20 ratio)
- Handle missing values
- Feature selection

### 4. visualization.py
Visualization and plotting functions.

Key Functions:
- plot_class_distribution(): Shows class distribution in dataset
- plot_decision_boundary(): Visualizes classification boundaries
- plot_confusion_matrix(): Displays confusion matrix

Key Features:
- Matplotlib and seaborn based visualizations
- Decision boundary plotting
- Performance metrics visualization

### 5. main.py
Main script to run the entire pipeline.

Key Functions:
- run_pipeline(): Executes complete workflow
- compare_models(): Compares different implementations

Key Features:
- End-to-end workflow
- Model comparison
- Output generation

## 🚀 Getting Started

### Prerequisites
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
