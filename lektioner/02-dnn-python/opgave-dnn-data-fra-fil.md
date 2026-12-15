# Deep Neural Network, data from file

> Konverteret fra Google Docs. Billeder er ikke med. Se [originalen](https://docs.google.com/document/d/1WprDzr0s8U5zhPn0LcIx8eGCoyIArnY5bZyp6EMUTZQ/edit).

**Start her:** se video (link i originalen)

At arbejde med store CSV-filer og Keras giver jer praktisk erfaring med at forbehandle og optimere data fra den virkelige verden. Ved at bruge Keras får I praktisk erfaring med at bygge og finjustere neurale netværk, hvilket fremmer hurtig prototyping og færdigheder, der er relevante for softwarebranchen. Denne end-to-end-tilgang sikrer, at I forstår hele maskinlæringspipelinen, hvilket styrker jeres problemløsningsfærdigheder og forbereder jer godt til virkelige anvendelser.

## Videoer (Jon)
1. Clone repo, load file: https://screenpal.com/watch/c0QjjZVCXSc (+ link to imports)
2. Remove rows with missing data: https://screenpal.com/watch/c0QjQYVCl12
3. Extract X and y from dataFrame: https://screenpal.com/watch/c0QjQMVClXT
4. get_dummies: https://screenpal.com/watch/c0Q2XrVCvbR
5. ColumnNames, NumPy array: https://screenpal.com/watch/c0Q2FvVCwG9
6. StandardScaler: https://screenpal.com/watch/c0Q2qZVCw8c
7. Split data: https://somup.com/c0Q2q9AN3C
8. Create and train model: https://screenpal.com/watch/c0Qrj7VC73g
9. Evaluate model: https://screenpal.com/watch/c0QrQFVC7td
10. Predict new customer and save model: https://screenpal.com/watch/c0QrQvVC7vV

## Exercise: customer staying or not

**Data file 1:** Customers staying or not? ([CSV-filer](https://github.com/joneikholmkea/machine-learning/tree/main/spring26/lektion2))

Use the multi-step guide ([DNN-guide](../../guides/dnn-guide.md)) to prepare and train a model with the given data. Then answer these questions:

1. What is the best accuracy you can get?
2. Will the following NEW customer leave the company?
   - Geography: France
   - Credit Score: 600
   - Gender: Male
   - Age: 40
   - Tenure: 3 years
   - Balance: $60000
   - Number of Products: 2
   - Does this customer have a credit card? Yes
   - Is this customer an Active Member? Yes
   - Estimated Salary: $50000

*The correct answer is that the customer does NOT exit.*

**Hand in** a screenshot of your Google Colab solution where the following are visible:
- code
- data preparation
- training
- prediction

The hand-in link is next to the exercise in the course document. If you also make Optional 1 and/or Optional 2, include those as well.

## Extra Exercise 1: Student grade predictor
**Data:** Kaggle page with data and info (link in the original)

Again, use the 17-step guide to prepare and train a model with the given data. Then answer these questions:

1. What is the best accuracy you can get?
2. Fix the category problem (numbers into text…)
3. Enter data about yourself (as well as you can). What grade is predicted?
4. Try changing some of the inputs in 3 to see what influences the grade.

## Extra Exercise 2 (freestyle)
Find a dataset to work with. For example, look at these two resources:
- Kaggle classification datasets (3000+)
- Kaggle linear regression datasets (500+)

Train the model and see what accuracy you can get.

*jone@kea.dk 2026*
