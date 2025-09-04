# ThyroidDiseasePredictor
Machine Learning model to predict and classify thyroid disorders using a patient hormone dataset(https://www.kaggle.com/datasets/emmanuelfwerr/thyroid-disease-data)

This projects goal is to reduce misdiagnosis, improve clinical intervention and expedite diagnoses in aiding candidate selection for clinical research(leads to advancements in treatment and potential cures). The model uses hormone data to classify a patient into normal, hyperthyroid, and hypothyroid conditions. It also captures the nuances of these disorders by including fine-grained subcategories.

Key moments of the project:
Data Preprocessing: Narrowed down dataset of 9172x31 to specific features by eliminating noises that might deter model from making correct classification. Removal of missing variables and features with confounding variables(patients who are on medication, received surgery, or age outliers). Box plots were utilized to visualize patterns in the hormones and their degree of predictability in determining whether ranges fall within what is expected for each thyroid condition

Models: Random Forest, k-Nearest Neighbors, MultiLayerPerceptron

Evaluation: trained models utilizing k-fold cross validation, confusion matrices and validation curves. Compared performances to find the best generalization for real world classification

Results: Broad classification achieved 93% accuracy(RF) and 87% accuracy(k-NN), fine-grained MLP had a 90% accuracy with effective performance on minor classes(holding a macro-average score of 0.59 compared to RF score of 0.49)

Future Research: Establishing a flagging system for seemingly normal patients
