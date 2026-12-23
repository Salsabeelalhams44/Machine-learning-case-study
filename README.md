# Machine Learning Case Studies
Group projects from machine learning coursework at the University of Glasgow. We used Python to classify heartbeats from ECG signals.

## ECG heartbeat classification
   
We used the MIT-BIH Arrhythmia Database to classify eight heartbeat types. We cut the ECG signals into short segments centred on each heartbeat's R peak. We balanced the training data because some beat types were much rarer than others. We left the test data unchanged.

We compared a support vector machine (SVM) with an RBF kernel and a random forest. We tested them in two ways: by holding out individual beats and by holding out all beats from selected patients. We also shuffled short sections of the ECG to see which parts mattered most to the models. This is called permutation feature importance.

 What we found:
With the patient split, both models reached about 94% accuracy. But the SVM's macro F1 fell from 0.82 with the beat split to 0.56 with the patient split. The random forest reached 0.63 on the patient split. Macro F1 gives each scored beat type equal weight, so it helps show what accuracy can hide. Three beat types were absent from the patient test set. The region around the R peak, within the QRS complex, mattered most to both models.


# Tools
- Python and Jupyter Notebook
- NumPy, pandas and scikit-learn for data preparation and modelling
- Matplotlib and seaborn for plots

  
# Notebooks
ECG: Start with the preprocessing notebook, then open the split and resampling notebook, then the classification and explainability notebook.

## My contribution
I completed the classification of ECG beats using the holdout splitting method, including the data preprocessing, and wrote that part of the report.
