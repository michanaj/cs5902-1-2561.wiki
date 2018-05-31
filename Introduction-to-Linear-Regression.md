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

    str(Prestige)
    ## 'data.frame':    102 obs. of  6 variables:
    ##  $ education: num  13.1 12.3 12.8 11.4 14.6 ...
    ##  $ income   : int  12351 25879 9271 8865 8403 11030 8258 14163 11377 11023 ...
    ##  $ women    : num  11.16 4.02 15.7 9.11 11.68 ...
    ##  $ prestige : num  68.8 69.1 63.4 56.8 73.5 77.6 72.6 78.1 73.1 68.8 ...
    ##  $ census   : int  1113 1130 1171 1175 2111 2113 2133 2141 2143 2153 ...
    ##  $ type     : Factor w/ 3 levels "bc","prof","wc": 2 2 2 2 2 2 2 2 2 2 ...

    summary(Prestige)
    
    ##    education          income          women           prestige    
    ##  Min.   : 6.380   Min.   :  611   Min.   : 0.000   Min.   :14.80  
    ##  1st Qu.: 8.445   1st Qu.: 4106   1st Qu.: 3.592   1st Qu.:35.23  
    ##  Median :10.540   Median : 5930   Median :13.600   Median :43.60  
    ##  Mean   :10.738   Mean   : 6798   Mean   :28.979   Mean   :46.83  
    ##  3rd Qu.:12.648   3rd Qu.: 8187   3rd Qu.:52.203   3rd Qu.:59.27  
    ##  Max.   :15.970   Max.   :25879   Max.   :97.510   Max.   :87.20  
    ##      census       type   
    ##  Min.   :1113   bc  :44  
    ##  1st Qu.:3120   prof:31  
    ##  Median :5135   wc  :23  
    ##  Mean   :5402   NA's: 4  
    ##  3rd Qu.:8312            
    ##  Max.   :9517

Since our focus in this example is the simple linear regression model, we’ll discard all other variables and keep only two: Income will be our target variable and education will be our predictor variable in the analysis.

    # Subset the data to capture only income and education.
    newdata = Prestige[,c(1:2)]
    summary(newdata)
    ##    education          income     
    ##  Min.   : 6.380   Min.   :  611  
    ##  1st Qu.: 8.445   1st Qu.: 4106  
    ##  Median :10.540   Median : 5930  
    ##  Mean   :10.738   Mean   : 6798  
    ##  3rd Qu.:12.648   3rd Qu.: 8187  
    ##  Max.   :15.970   Max.   :25879

Now that we have our example subset, let’s have a look at how each variable is distributed. Below is the histogram of education:

    # Histogram of Education
    qplot(education, data = newdata, geom="histogram", binwidth=1) +
      labs(title = "Historgram of Average Years of Education") +
      labs(x ="Average Years of Education") +
      labs(y = "Frequency") +
      scale_y_continuous(breaks = c(1:20), minor_breaks = NULL) +
      scale_x_continuous(breaks = c(6:16), minor_breaks = NULL) +
      geom_vline(xintercept = mean(newdata$education), show_guide=TRUE, color="red", labels="Average") +
      geom_vline(xintercept = median(newdata$education), show_guide=TRUE, color="blue", labels="Median")

![](data:image/png;base64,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)