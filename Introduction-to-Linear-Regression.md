# R Basics - Introduction of Linear Regression model (lm)
1. Open RGui
2. Create new script and rearange page
3. Menu and shortcuts >>
   Create new sript
   Run line or selection /Ctr + R
4. Load data set and try ->>
   data() >>to see list of R public data sets
   data(airquality) >>load aiquality datasets
   names(airquality) >>see the variables of the datasets
   ให้ comment ด้วย #[1] "Ozone" "Solar.R" "Wind" "Temp" "Month" "Day"
5. Graphs and calculate some R analysis >>
   plot(Ozone~Solar.R,data=airquality)
   mean(airquality$Ozone) >>> NA there are missing data from this ariable
   airquality$Ozone >>> NA there are missing data from this variable airquality
   mean(airquality$Ozone, na.rm=T) >>>42.xxx

   click on the Windows look for Graphics Device to see the graph, data could be mean
   
   #calculation mean ozone concentration (na's removed)
   mean.Ozone = mean(airquality$Ozone, na.rm=T)

   abline(h=mean.Ozone) >>>draw a horizontal line of the graph

6. Regression
   ให้ comment ด้วย #use lm command to fit a regression line through these data

   model1=lm(Ozone~Solar.R,data=airquality) >>to calculate and fit the Regression model of the Ozone and Solar.R
   model1 >>> to see the Call detail
              list of Coefficients
              Intercepts เส้นตัด Y Sorlar.R คือ Slope
   abline(model1,col="red") >>>วาดเส้น model1

7. Regression Residuals Graphs
plot(model1) >>>Waiting for something, then click on the graph
Residuals vs Fitted >> show the rest of the graphs
Residuals definition>>The difference between the observed value of the dependent variable (y) and the predicted value (ŷ) is called the residual (e). Each data point has one residual. Residual = Observed value - Predicted value. e = y - ŷ Both the sum and the mean of the residuals are equal to zero.
Nex plots are not that important
-Normal Q-Q >>Residuals distributions, deviation above the line, the distribution is a little bit above the line but OK
-Scale location
-Residules vs Leverage
termplot(model1)>>draw a corellation graph
Regression model summary
summary(model1) >>> stat info for the regression model
กิจกรรม Go through each one, research and try to explain each one and the above residuals graphs