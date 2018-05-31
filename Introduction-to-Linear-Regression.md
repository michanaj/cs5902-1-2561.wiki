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

![](cs5902-1-2561/graph1.png)