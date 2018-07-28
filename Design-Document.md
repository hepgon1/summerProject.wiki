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
Support Vector Machine

Random Forest
  The Random Forest method 


K-Nearest Neighbor

Logistic Regression