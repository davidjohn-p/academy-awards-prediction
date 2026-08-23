## Entertainment 16: Can you predict Academy Award winning movies based on movie characteristics? (Could also be other awards or media formats too)  
# Groupmembers:


Delaney Kepsel - kepselde@msu.edu

David John - johndavi@msu.edu

Sabrina Duden - dudensab@msu.edu

Moon Tran - tranha1@msu.edu


# How to run code:

Our overall approach to data cleaning was to create a separate data frame to prepare the format for a logistic regression. Categorical variables were converted into numeric codes. The Genre column had multiple genres in one slot, so we created new columns to use a binary indicator for each movie. 
We also used the preliminary and exploratory data analysis to examine the relationships between these features and Oscar outcomes. The heat map is crucial in understanding these variables and their relationship with whether or not the movie is a winner. It also helps in selecting which variables are worth putting in the logistic regression.

1. Make sure to have the data file imported from: https://www.kaggle.com/datasets/martinmraz07/oscar-movies

2. Make sure to have all of these libraries imported:
pandas, numpy, matplotlib.pyplot 
seaborn 
collections 
pathlib 
statsmodels.api 
sklearn.model_selection, sklearn 

3. Run all cells from top to bottom as ordered

   1.Import libraries

   2. Load dataframe
   3. Clean and process data: drop columns, classify categorical    variables, create the is_winner column
   4. Show the new dataframe
   5. Comments on the dataframe format
   6. Plot the distribution of genres for winner vs nominees
   7. Plot the top 15 studies to appear if winner
   8. Plot the winner vs nominees for each content rating
   9. Plot out the distributions of winner and nominees for each variable
   10. Heatmap with is_winner to see the relationships


Next, we train and evaluate three logistic regression models to predict Best Picture winners:

- **Original model**: uses a selected subset of features that we chose to explore for significance in predicting
- **Reduced model**: uses a selected subset of the most relevant features from previous model
- **Full model**: uses all numeric variables used in the correlation heatmap

For all models, the data is split into training and testing sets using an 80/20 split. The models are fit using logistic regression, and predictions are generated on the test data. Model performance is evaluated using accuracy, and coefficient estimates with p-values are analyzed to determine the significance of features. 

- **Decades Analysis**: divided the data by decades, originally intending to do another logistic regression but the data was very small so we compared relevant factors found instead. 

# Group member contributions:

Delaney:
- Wrote questions and methodology portions of the report
- Wrote code for the reduced logistic regression model from the top selected features. 
- Wrote code for the full logistic model with all features in the data set.
- Question and Answers final presentation slides


Moon:

- Completed the data cleaning: Dropping unhelpful columns, turning data into strings into integers, creating winner/not winner columns, classifying other variables (content rating, tomato, audience), and creating a new column in the data frame
- Run preliminary analysis: distribution of genre (winner vs nominees), top 15 studios, content rating (winners vs nominees), distribution of winners vs nominees for major variables, heat map correlation with is_winner
- Completed the computational models used and the difficulties section of the presentation
  


David:
 - Wrote code for the initial logistic regression model using selected features
 - Completed the Results section of the report
 - Created and presented the Models slides in the final presentation


Sabrina:
- Wrote code for the logistic regression model and the decades section 
- Wrote the discussion part of the report
- Made final checks on code
- Decades analysis answer slide


