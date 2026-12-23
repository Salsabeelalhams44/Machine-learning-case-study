# Machine Learning Case Studies
Two group projects from machine learning coursework at the University of Glasgow. We used Python to classify heartbeats from ECG signals and identify lower-spine vertebrae from 3D shapes.

## 1. ECG heartbeat classification
   
We used the MIT-BIH Arrhythmia Database to classify eight heartbeat types. We cut the ECG signals into short segments centred on each heartbeat's R peak. We balanced the training data because some beat types were much rarer than others. We left the test data unchanged.

We compared a support vector machine (SVM) with an RBF kernel and a random forest. We tested them in two ways: by holding out individual beats and by holding out all beats from selected patients. We also shuffled short sections of the ECG to see which parts mattered most to the models. This is called permutation feature importance.

 What we found:
With the patient split, both models reached about 94% accuracy. But the SVM's macro F1 fell from 0.82 with the beat split to 0.56 with the patient split. The random forest reached 0.63 on the patient split. Macro F1 gives each scored beat type equal weight, so it helps show what accuracy can hide. Three beat types were absent from the patient test set. The region around the R peak, within the QRS complex, mattered most to both models.

## 2. 3D lumbar vertebra classification

We used 150 3D meshes from 30 people to identify which level of the lower spine each vertebra came from (L1 to L5). Each mesh had 4,000 points, giving 12,000 coordinates. We kept each person's meshes together when splitting the data into training and test sets.

We used principal component analysis (PCA) to represent each shape with fewer features. We compared k-nearest neighbours (KNN), a linear SVM and logistic regression. We also visualised how changing the first two principal components changed the shape.

What we found: A linear SVM with 30 PCA components correctly classified 42 of 45 test meshes (93.33%). The linear SVM without PCA got 40 of 45 correct (88.89%). That is two more correct predictions on one test split. More testing is needed to see if the improvement holds.

# Tools
- Python and Jupyter Notebook
- NumPy, pandas and scikit-learn for data preparation and modelling
- Matplotlib and seaborn for plots
- WFDB and BioSPPy for ECG data; PyVista for 3D meshes
  
# Notebooks
ECG: Start with the preprocessing notebook, then open the split and resampling notebook, then the classification and explainability notebook.

3D shapes: Open the main notebook for mesh preparation, PCA visualisations and model comparisons.

