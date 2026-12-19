# Task 11 – SVM Breast Cancer Classification

## Objective
To classify breast cancer as malignant or benign using Support Vector Machine (SVM).

## Dataset
Sklearn Breast Cancer Dataset (`load_breast_cancer()`)

## Steps Performed
- Data loading and inspection
- Feature scaling using StandardScaler
- SVM with Linear and RBF kernel
- Hyperparameter tuning using GridSearchCV
- Model evaluation using confusion matrix and classification report
- ROC curve and AUC calculation
- Model saving for reuse

## Results
- Best Model: SVM with RBF Kernel
- Evaluation Metric: Accuracy & AUC

## Tools Used
- Python
- Scikit-learn
- Matplotlib

## Recorded Notebook Results
- Linear SVM Accuracy: `0.9737`
- RBF SVM Accuracy: `0.9825`
- Best GridSearchCV Params: `{'svm__C': 10, 'svm__gamma': 0.01, 'svm__kernel': 'rbf'}`
- Best CV Accuracy: `0.9802`

*(Values taken directly from executed outputs in `Task11_SVM_Breast_Cancer_Classification.ipynb`; built-in `load_breast_cancer` dataset. Guided learning assignment — Elevate Labs AI & ML Internship.)*
