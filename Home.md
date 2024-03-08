Dementia defined: Impairment to memory and other cognitive abilities, which interferes with daily life. Dementia is caused by abnormal alterations in the brain (alz.org, n.d.). 

I came across a dataset in Kaggle that applied Random Forest, Decision Tree and Gradient Boosting models to ‘Oasis_2’ Dementia data (Klymentiev, 2018). The set was obtained from an open-source platform that provides MRI, clinical assessment and questionnaire metrics from participants enrolled in brain imaging studies. One-hundred and fifty right-handed subjects, from ages sixty to ninety-six, were repeatedly scanned and asked to complete cognitive impairment assessments over the course of a year. The participants also submitted answers to questions relating to income and their level-of-education (oasis-brains, n.d.).  Classification with ML is fulfilling a growing need for medical diagnostic tools. And, it often either matches, or exceeds, clinician diagnostic performance (Martin, 2023).

The question I wanted to answer was: what other models could be applied to improve diagnosis classification accuracy? A previous effort on Kaggle produced an accuracy score of ~70% with a Random Forest model (Klymentiev, 2018). 
During this analysis, a Sklearn Pipeline was employed to decipher which model would result in the highest accuracy. Then, Grid Search and Cross Validation were applied to generate the best parameter values and to evaluate performance.  MLP ended up with the highest F1 and Accuracy Scores. MLP also generated the greatest percentages of ‘Area under the Curve’.

Multi-layer perceptrons (MLP) is a ‘feed-forward’ neural network. It uses linear regressions to compute weighted sums from input features influencing a main target. Similarly, MLP will weigh the input features against ‘hidden’ targets, or intermediary nodes/units. Next, weighted sums are calculated between these hidden units and the main target. And, more ‘layers’ of hidden units can be added to refine the decision boundary.  Finally, the weighted results, or coefficients, are subjected to a non-linear model (often rectifying nonlinearity, or ‘relu’, and tangens hyperbolicus, or ‘tanh’) that derives the segments of the classification boundary. ‘Relu’ discounts values below zero and ‘tanh’ pulls coefficients towards either ‘-1’, for low values, and ‘+1’, for the higher values. MLP is capable of producing accurate decision boundaries for classification and its hidden layers can accommodate large and small datasets by adjusting the number of hidden units and layers (Muller & Guido, 2016).  

![](https://ibb.co/KFQYc5C)

Multilayer Perceptron (Bento, 2021 Sept 21st, towardsdatascience.com)

MLP received the highest F1 and Accuracy Score (83%). And the highest AUC Accuracy:

![](https://ibb.co/QnwwfZj)
