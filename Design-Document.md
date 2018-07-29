# High Rating Predictions for Anime
#### Heather Garcia and Tyler Reed

## Hypothesis Statement
H0: We can predict users rating an anime high (9-10) better than random

H1: We cannot predict users rating an anime high (9-10) better than random


## Background
We chose this challenge because both of our children have an interest in Anime which causes us to know about it.  We chose to see if we could predict how users would rate the site. 

### Dataset Review
We picked three different Kaggle datasets to look at and determine if we can use all of them in our project for predicting how users will rate anime.  

1. My Anime List ([here](https://www.kaggle.com/azathoth42/myanimelist/home)) 
2. Anime Recommendations Database ([here](https://www.kaggle.com/CooperUnion/anime-recommendations-database))
3. Anime Data (Score, Staff, Synopsis, and Genre) ([here](https://www.kaggle.com/canggih/anime-data-score-staff-synopsis-and-genre#datatitle-all-share-new.csv))

After reviewing all three datasets, we found that all of them are from the same website: [MyAnimeList.net](https://myanimelist.net/), and the other two and three are a subset of My Anime List.  With this, we chose not to use the other two datasets that we found.

## Challenges Overcome
### Dataset Versions
We decided to use the unaltered version of the data because we wanted to clean the data ourselves to gain insight to what might have been cleaned by the original designer of the datasets.  

### Large Volumes
Our dataset consisted of three files, one of which, the User ratings of Anime, was over 64 Million rows.  We had to figure out a way to get a random sample. What we decided to do, was to read in 2000 rows at a time and get 20 random rows from the file.  This gave us 660,000 rows to work with.  We then joined the output to the other two files.  Now we had a nice sized random file that we can split into training and test and make several different types of models to look at the data. 

### Choosing Predictors

We started with 54 possible predictors.  We eliminated several.  Here is the criteria for elimination:
1. Near zero variance.  We had a few columns in the anime and the user dataset that had little variance.
2. Columns that were repeats of another column.  We had several versions of the title of the anime and we eliminated those columns.
3. Columns that required text mining.  For the purpose of this project and our short deadlines, we chose not to text mine the fields.  
4. Columns that had no documentation.  We had several columns we could not decipher what the column was for or how it was created.  Some of the columns did not have associated documentation on either the Kaggle site or on the GitHub site.  We eliminated the ones that we did not understand.    
5. ID fields.  We removed the Identification fields.

### Exploration of the Joined Dataset
We further explored the dataset to find skewness, to understand if we needed to center and scale the data later, and to find near zero variance of the data.  We found that all of our continuous predictors are skewed and will need to be centered and scaled.  

In the end, we found 26 columns that were valid choices for predictors. 

### Data Cleansing
We chose to:
We had several columns that were categorical and had thousand or more categories.  We binned these into bins of no more than 6 categories each. 

1. last_online: We used only the year and binned accordingly 
* blank or 1900 into Not reported or 1900
* Greater than 1900 to 2017 into Before 2018
* Equal to 2018 into 2018

2. join_date: We used only the year and binned them accordingly
* Early - before 2009
* Middle = 2009 - 2012
* Late = 2012 - current

3. Gender: We moved all the blanks to Non-Binary category

4. Anime Source: We created bins of Book, Game, Manga, Original, or Other and binned the sources accordingly

5. duration: We binned duration according to minutes and hours
* 1-20 minutes
* 21-40 minutes
* 40-60 minutes
* 1 hour
* Movie length
* Unknown

6. Related: The related category was binned according to the type of relations
* Adaptations
* Relatives
* Alternatives
* Other

7. Licensor

8. Studio

9. Producer

10. Broadcast

11. Response Variable - My_Score: we binned the response variable into two categories
* High - 8 to 10 score
* Low - 7 and below score

## Models

We chose to use four different models

###Linear Discriminant Analysis 

13005 samples
   17 predictor
    2 classes: 'high', 'low' 

Pre-processing: centered (31), scaled (31) 
Resampling: Cross-Validated (10 fold) 
Summary of sample sizes: 11704, 11704, 11704, 11705, 11705, 11704, ... 
Resampling results:

  ROC        Sens      Spec     
  0.7249404  0.730963  0.5900854

###Prediction for LDA:

Confusion Matrix and Statistics

          Reference
Prediction high  low
      high 1607  846
      low   642 1238
                                          
               Accuracy : 0.6566          
                 95% CI : (0.6422, 0.6707)
    No Information Rate : 0.519           
    P-Value [Acc > NIR] : < 2.2e-16       
                                          
                  Kappa : 0.3097          
 Mcnemar's Test P-Value : 1.421e-07       
                                          
            Sensitivity : 0.7145          
            Specificity : 0.5940          
         Pos Pred Value : 0.6551          
         Neg Pred Value : 0.6585          
             Prevalence : 0.5190          
         Detection Rate : 0.3709          
   Detection Prevalence : 0.5661          
      Balanced Accuracy : 0.6543          
                                          
       'Positive' Class : high    

###Random Forest
13005 samples
   17 predictor
    2 classes: 'high', 'low' 

No pre-processing
Resampling: Cross-Validated (10 fold) 
Summary of sample sizes: 11705, 11704, 11705, 11704, 11704, 11705, ... 
Resampling results across tuning parameters:

  mtry  ROC        Sens       Spec     
   1    0.7089433  0.7694815  0.5253316
   2    0.7348069  0.7131852  0.6260537
   3    0.7409408  0.7134815  0.6319688
   4    0.7411425  0.7099259  0.6374060
   5    0.7420836  0.7103704  0.6383647
   6    0.7414349  0.7131852  0.6390045
   7    0.7402239  0.7108148  0.6351668
   8    0.7414083  0.7146667  0.6358091
   9    0.7411436  0.7121481  0.6425240
  10    0.7408649  0.7108148  0.6385245
  11    0.7411478  0.7124444  0.6396478
  12    0.7409817  0.7154074  0.6378883
  13    0.7411690  0.7170370  0.6382073
  14    0.7416448  0.7177778  0.6388475
  15    0.7409475  0.7160000  0.6372458

ROC was used to select the optimal model using the largest value.
The final value used for the model was mtry = 5.

###Prediction for Random Forest

Confusion Matrix and Statistics

          Reference
Prediction high  low
      high 1558  747
      low   691 1337
                                          
               Accuracy : 0.6681          
                 95% CI : (0.6539, 0.6821)
    No Information Rate : 0.519           
    P-Value [Acc > NIR] : <2e-16          
                                          
                  Kappa : 0.3346          
 Mcnemar's Test P-Value : 0.147           
                                          
            Sensitivity : 0.6928          
            Specificity : 0.6416          
         Pos Pred Value : 0.6759          
         Neg Pred Value : 0.6593          
             Prevalence : 0.5190          
         Detection Rate : 0.3596          
   Detection Prevalence : 0.5320          
      Balanced Accuracy : 0.6672          
                                          
       'Positive' Class : high    

###K-Nearest Neighbor
k-Nearest Neighbors 

13005 samples
   17 predictor
    2 classes: 'high', 'low' 

Pre-processing: centered (31), scaled (31) 
Resampling: Cross-Validated (10 fold) 
Summary of sample sizes: 11705, 11704, 11704, 11704, 11704, 11705, ... 
Resampling results across tuning parameters:

  k   ROC        Sens       Spec     
  35  0.6922927  0.7222222  0.5509186
  36  0.6922308  0.7197037  0.5489983
  37  0.6928322  0.7229630  0.5490009
  38  0.6935481  0.7244444  0.5458037
  39  0.6936271  0.7284444  0.5477229
  40  0.6941220  0.7317037  0.5483640
  41  0.6940125  0.7317037  0.5480442
  42  0.6947401  0.7334815  0.5459668
  43  0.6946593  0.7325926  0.5470814
  44  0.6946258  0.7308148  0.5461219
  45  0.6950272  0.7322963  0.5462840
  46  0.6958734  0.7328889  0.5458035
  47  0.6958329  0.7364444  0.5480404
  48  0.6956580  0.7376296  0.5493222
  49  0.6959785  0.7367407  0.5499594
  50  0.6964822  0.7364444  0.5474004
  51  0.6961736  0.7358519  0.5469191
  52  0.6959468  0.7334815  0.5472422
  53  0.6956240  0.7334815  0.5478794
  54  0.6960195  0.7325926  0.5458017
  55  0.6957067  0.7360000  0.5432455

ROC was used to select the optimal model using the largest value.
The final value used for the model was k = 50.

###Prediction for KNN
Confusion Matrix and Statistics

          Reference
Prediction high  low
      high 1626  941
      low   623 1143
                                          
               Accuracy : 0.639           
                 95% CI : (0.6245, 0.6534)
    No Information Rate : 0.519           
    P-Value [Acc > NIR] : < 2.2e-16       
                                          
                  Kappa : 0.273           
 Mcnemar's Test P-Value : 1.095e-15       
                                          
            Sensitivity : 0.7230          
            Specificity : 0.5485          
         Pos Pred Value : 0.6334          
         Neg Pred Value : 0.6472          
             Prevalence : 0.5190          
         Detection Rate : 0.3753          
   Detection Prevalence : 0.5924          
      Balanced Accuracy : 0.6357          
                                          
       'Positive' Class : high        


###Logistic Regression:
Generalized Linear Model 

13005 samples
   17 predictor
    2 classes: 'high', 'low' 

Pre-processing: centered (31), scaled (31) 
Resampling: Cross-Validated (10 fold) 
Summary of sample sizes: 11705, 11704, 11705, 11704, 11704, 11704, ... 
Resampling results:

  ROC        Sens       Spec     
  0.7289973  0.7054815  0.6282957

Call:
NULL

Deviance Residuals: 
    Min       1Q   Median       3Q      Max  
-3.9857  -1.0199  -0.5171   1.0585   4.0637  

Coefficients:
                                      Estimate Std. Error z value Pr(>|z|)
(Intercept)                         -0.0418765  0.0206818  -2.025 0.042888
anime_srcGame                        0.0096596  0.0203922   0.474 0.635721
anime_srcManga                       0.0540042  0.0239570   2.254 0.024183
anime_srcOther                       0.0435201  0.0249922   1.741 0.081622
`anime_len21-40`                    -0.0084018  0.0325771  -0.258 0.796480
`anime_len41-60`                    -0.0128955  0.0224941  -0.573 0.566454
anime_lenhour                        0.0022118  0.0282156   0.078 0.937518
anime_lenmovie                      -0.0543903  0.0254785  -2.135 0.032781
`rateR+`                            -0.0299046  0.0199912  -1.496 0.134683
score                               -1.2297513  0.0955654 -12.868  < 2e-16
scored_by                           -0.0176270  0.0432166  -0.408 0.683366
rank                                -0.3033165  0.0881405  -3.441 0.000579
popularity                          -0.0044259  0.0340702  -0.130 0.896642
favorites                            0.0646943  0.0467372   1.384 0.166293
user_watching                       -0.2418952  0.0336717  -7.184 6.77e-13
user_completed                       0.2171446  0.0333572   6.510 7.53e-11
user_onhold                          0.0323330  0.0221283   1.461 0.143971
user_dropped                         0.4934869  0.1176941   4.193 2.75e-05
user_plantowatch                    -0.0167476  0.0212571  -0.788 0.430778
`lst_online_yrBefore 2018`          -0.1463909  0.0252089  -5.807 6.36e-09
`lst_online_yrNot Reported or 1900` -0.0746465  0.0236245  -3.160 0.001579
join_yrLate                          0.0805235  0.0254124   3.169 0.001531
join_yrMiddle                       -0.0241239  0.0242735  -0.994 0.320302
gnd_grpMale                          0.0084097  0.0232226   0.362 0.717253
`gnd_grpNon-Binary`                  0.0285517  0.0233086   1.225 0.220597
broadcastedMonday                    0.0052386  0.0225122   0.233 0.815994
broadcastedOther                    -0.0192955  0.0359190  -0.537 0.591133
broadcastedSaturday                 -0.0166911  0.0245437  -0.680 0.496469
broadcastedSunday                   -0.0204476  0.0256083  -0.798 0.424595
broadcastedThursday                 -0.0114896  0.0233662  -0.492 0.622919
broadcastedTuesday                  -0.0003899  0.0231429  -0.017 0.986557
broadcastedWednesday                 0.0283572  0.0236155   1.201 0.229833
                                       
(Intercept)                         *  
anime_srcGame                          
anime_srcManga                      *  
anime_srcOther                      .  
`anime_len21-40`                       
`anime_len41-60`                       
anime_lenhour                          
anime_lenmovie                      *  
`rateR+`                               
score                               ***
scored_by                              
rank                                ***
popularity                             
favorites                              
user_watching                       ***
user_completed                      ***
user_onhold                            
user_dropped                        ***
user_plantowatch                       
`lst_online_yrBefore 2018`          ***
`lst_online_yrNot Reported or 1900` ** 
join_yrLate                         ** 
join_yrMiddle                          
gnd_grpMale                            
`gnd_grpNon-Binary`                    
broadcastedMonday                      
broadcastedOther                       
broadcastedSaturday                    
broadcastedSunday                      
broadcastedThursday                    
broadcastedTuesday                     
broadcastedWednesday                   
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for binomial family taken to be 1)

    Null deviance: 18010  on 13004  degrees of freedom
Residual deviance: 15762  on 12973  degrees of freedom
AIC: 15826

Number of Fisher Scoring iterations: 7

Prediction for Logistic Regression
Confusion Matrix and Statistics

          Reference
Prediction high  low
      high 1544  761
      low   705 1323
                                          
               Accuracy : 0.6617          
                 95% CI : (0.6474, 0.6758)
    No Information Rate : 0.519           
    P-Value [Acc > NIR] : <2e-16          
                                          
                  Kappa : 0.3217          
 Mcnemar's Test P-Value : 0.1509          
                                          
            Sensitivity : 0.6865          
            Specificity : 0.6348          
         Pos Pred Value : 0.6698          
         Neg Pred Value : 0.6524          
             Prevalence : 0.5190          
         Detection Rate : 0.3563          
   Detection Prevalence : 0.5320          
      Balanced Accuracy : 0.6607          
                                          
       'Positive' Class : high   

###Stepwise AIC
Final Model features:
[1] ".outcome"                         
 [2] "anime_srcManga"                   
 [3] "anime_srcOther"                   
 [4] "anime_lenmovie"                   
 [5] "rateR+"                           
 [6] "score"                            
 [7] "scored_by"                        
 [8] "rank"                             
 [9] "popularity"                       
[10] "favorites"                        
[11] "user_watching"                    
[12] "user_completed"                   
[13] "user_onhold"                      
[14] "user_dropped"                     
[15] "user_plantowatch"                 
[16] "lst_online_yrBefore 2018"         
[17] "lst_online_yrNot Reported or 1900"
[18] "join_yrLate"                      
[19] "gnd_grpNon-Binary"                
[20] "broadcastedSunday"        

Generalized Linear Model with Stepwise Feature Selection 

13005 samples
   25 predictor
    2 classes: 'high', 'low' 

Pre-processing: centered (45), scaled (45) 
Resampling: Bootstrapped (25 reps) 
Summary of sample sizes: 13005, 13005, 13005, 13005, 13005, 13005, ... 
Resampling results:

  Accuracy   Kappa    
  0.6658858  0.3292602
