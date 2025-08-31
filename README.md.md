\##Dementia Detection##



\#Description:

Training popular Machine Learning models to deduce predicted rate of cognitive decline for patients displaying learned symptoms . 



\#Summary:

This project makes use of information obtained from 2D mapped MRI scans available publicly via the OASIS dataset to compare the performances of and ultimately make predictions regarding dementia and cognitive decline in patients showing certain symptoms using popular machine learning models including but not limited to  XGBoost , Random Forests etc.





\#How to use:

1. The model was built and recommended to use in Python 3.11+
   
2. Following packages need to be installed :

* &nbsp;   NumPy
* &nbsp;   Pandas
* &nbsp;   Scikit-Learn
* &nbsp;   matplotlib
* &nbsp;   seaborn 



3.Installation : Clone the repository and install dependencies with :

&nbsp;'''bash

pip install -r requirements.txt

'''



4.Dataset obtained from the Open Access Series of Imaging Studies(OASIS) project via Kaggle made available by the Washington University Alzheimer's Disease Research Center,Dr. Randy Buckner at the Howard Hughes Medical Institute (HHMI)( at Harvard University, the Neuro-informatics Research Group (NRG) at Washington University School of Medicine, and the Biomedical Informatics Research Network (BIRN).





\#Workflow:

Exploratory Data Analysis conducted including :



1. Filling missing data with mean of respective column
2. Label Encoding binary categorical columns 
3. Grouping age brackets into discernable categories for refined representation
4. Detecting and eliminating outliers
5. Scaling all numerical columns to eliminate discrepancies
   

Splitting dataset using scikit-learn train-test-split feature


Sampling training dataset 



Generating correlation heatmap matrix to identify redundant features 



Define function for model deployment

&nbsp;

Compare performance metrics for imported models and make predictions on test set





\#Results:

Performance metrics table as follows:



&nbsp;                       accuracy  precision    recall        f1

RandomForestClassifier  0.980381   0.981137  0.980430  0.980364

DecisionTreeClassifier  0.973823   0.974779  0.973871  0.973803

XGBClassifier           0.973823   0.975089  0.973978  0.973803

LogisticRegression      0.973823   0.975041  0.973763  0.973778



Predictions result matrix as follows:

\[ True False  True False  True  True  True  True  True  True  True  True

&nbsp; True  True  True  True  True  True False  True  True  True  True  True

&nbsp; True  True  True  True  True  True  True  True  True  True  True  True

&nbsp; True  True  True  True  True  True  True  True  True  True  True  True

&nbsp; True  True  True  True  True  True  True  True  True  True  True  True

&nbsp; True  True  True  True  True  True  True  True  True]







\#Limitations and Future Work:

Dataset used was pre-cleaned and made available on Kaggle . 

Current project only uses the dataset for training/testing (no deployment).

Future work may include:

* Using raw source data to generate and clean dataset from scratch
* Testing on a different dataset or adding deployment (Flask/Streamlit app)







&nbsp;  



