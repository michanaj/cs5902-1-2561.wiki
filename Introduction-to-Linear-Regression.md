# Simple Linear Regression - An example using R
Reference: https://rpubs.com/FelipeRego/SimpleLinearRegression

**Linear regression**
* a type of supervised statistical learning approach that is useful for predicting a quantitative response Y. 
* It can take the form of a single regression problem (where you use only a single predictor variable X) or a multiple regression (when more than one predictor is used in the model). 
* It is one of the simplest and most straightforward approaches available and it is a starting point for more advanced modelling and predictive exercises.

This example will illustrate the application of a linear regression exercise using one single predictor (Simple Linear Regression).

# The dataset:
* Prestige and comes from the car package library(car). 
* The Prestige dataset is a data frame with 102 rows and 6 columns. Each row is an observation that relates to an occupation. The columns relate to predictors such as average years of education, percentage of women in the occupation, prestige of the occupation, etc.

Let’s load the required libraries and inspect the dataset:

    # load the package that contains the full dataset and the data viz package.
    library(car)
    library(ggplot2) # for some nice looking graphs!
    library(MASS) # Another library for our box-cox transform down the end.
    
    # Inspect and summarize the data.
    head(Prestige,5)

    ##education income women prestige census type
    ## gov.administrators      13.11  12351 11.16     68.8   1113 prof
    ## general.managers        12.26  25879  4.02     69.1   1130 prof
    ## accountants             12.77   9271 15.70     63.4   1171 prof
    ## purchasing.officers     11.42   8865  9.11     56.8   1175 prof
    ## chemists                14.62   8403 11.68     73.5   2111 prof

