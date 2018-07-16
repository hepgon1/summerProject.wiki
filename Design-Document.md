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

In the end, we found 33 columns that were valid choices for predictors. Three of the columns will be removed because they are either the response or the name of the person/anime.

### Data Cleansing
We chose to:
(NEED TO FILL THIS IN)
  
## Responses and Actions

## Deliverable