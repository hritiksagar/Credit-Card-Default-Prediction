Hi there, this is a project in which we test and use various machine learning models to detect fraudulent transactions.

I am using a dataset which contains transactions made by credit cards in September 2013 by European cardholders. This dataset has been taken from Kaggle.
Unfortunately, due to confidentiality issues, I could not get the original features and more background information about the data. Features V1, V2, … V28 are the principal components obtained with PCA, the only features which have not been transformed with PCA are 'Time' and 'Amount'.


There are two types of Scenarios for fraudulent transactions:

# 1. Card Present
-Lost or stolen card
-Counterfeited card
-Card not received

# 2. Card Not Present
-Card-not-present refers to the general category of fraud conducted remotely, either by mail, phone, or on the Internet, using only some of the information present on a card


To handle an unbalanced data like such, we can use various techniques such as:
# 1. Undersampling
# 2. Oversampling
# 3. Combination of Oversampling and Undersampling

In our modelling, we did a combination of oversampling and undersampling.

For modelling the best model that we got were Catboost and Randomforest from various models.
