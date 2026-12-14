# Team-25
## 1. Question
How does the relationship between political misinformation and life satisfaction change across demographics?

## 2. Dataset Information 
### Politifact Dataset: 
With 2520 claims that have been curated from Politifact, a prominent fact-checking organisation in the United States.

| Variable | Explanation |
|----------|-------------|
| 'statement'| the statement to be fact-checked |
| 'author' | who posted the statement or where it originated |
| 'date_stated' | date where the statement was made |
| 'source' | where the statement was made |
| 'label' | the truth score given by Politifact under their truth-o-meter scoring system (see below for details) | 
| 'fact_checker' | who did the fact-checking | 
| 'article_url' | the link to the original statement |

### YouGov Poll: 
A weekly annonymous Life satisfaction poll  from 2020 to 2026, split by age bracket, ethnicity, education and gender. 

Question asked: Overall, how satisfied are you with your life nowadays? To be answered on a scale of 0-10, where 0 is not at all and 10 is completely. 

Data is a percentage of respondents for every number on the scale of 0-10, with information about the number of respondents for the month below. 

| Variable | Explanation |
|----------|-------------|
| 'Overall, how satisfied are you with your life nowadays?'| Allows the subject to answer on a scale of 0 to 10, where 0 is “not at all” and 10 is “completely”. |
| 'date' | Every week from 2020-11-26 to 2026-11-18 |
| 'Unweighted base' | Actual number of respondents |


## 3. Dataset Cleaning
### Politifact Dataset
- Checked dataset for missing values
- Renamed 'barely-true' to 'mostly-false' as it was a barely used label
- Removed 'full-flop' and 'half-flip' as it measures change in position, not accuracy of statement
- Changed the format of the date column into ISO 8601 (YYYY-MM-DD)
- Recoded the truth-o-meter data into numbers represented as such:

| Truth-o-meter | Score|
|--------------|------|
| true         | 6    |
| mostly-true  | 5    |
| half-true    | 4    |
| mostly-false | 3    |
| false        | 2    |
| pants-fire   | 1    |

- The percentage of false claims with score 1-3 out of all evaluated claims were calculated for every month

### YouGov Poll 
- Checked for missing values and impossible entries
- Took the mean weighted by score of all responses to produce one data point per month of average life satisfaction for that demographic
- Demographics covered are:
  - Age: 18-29, 30-44, 45-64, 65-79
  - Gender: Male, Female
  - Education: No high school, high school grad, some college, 2 years (of college), 4 years (of college), post grad
  - Ethnicity: White, Black, Hispanic, Asian, Native American, Middle Eastern, 2 or more ethnicities, Other

### The key issues with our data
1. Too few respondents
2. Only had access to aggregated data, thus unable to match the different characteristics to one single person and build a profile on which to analyse.
-> Analysis must be done within one characteristic to avoid double counting
3. Claims sent to be fact-checked tend to already be dubious, creating bias
4. Distribution of false-rated claims are concentrated in the upper quartile
5. Polling data is very subjective and can vary between individuals

### Merging the datasets
- Datasets were (inner) joined on month to obtain a table of the percentage of false claims and average life satisfaction for that demographic

### Focusing on Education 
Chose education as it had the second most number of categories and a large number of respondents per category

Exported all merged datasets relating to education as excel sheets, then combined them into one sheet based on the level of education. 

Added a category column to filter the data based on education level in order to get more data points. Pre-merge, the number of data points was 30+, post-merge it was 181.  

# 4. Data Visualisation
Scatterplots were used to look at the relationship between life satisfaction and percentage of false claims across demographics.

## Gender

<img width="494" height="435" alt="image" src="https://github.com/user-attachments/assets/ba71405b-5456-45ca-93bb-24f62efd6403" />

<img width="502" height="435" alt="image" src="https://github.com/user-attachments/assets/43b70d55-6bc7-4aff-8e9f-50f4c9348746" />

## Education

<img width="1190" height="990" alt="image" src="https://github.com/user-attachments/assets/8d0b9f50-198a-42d1-a7f4-a08123716485" />

<img width="494" height="435" alt="image" src="https://github.com/user-attachments/assets/8a352c3d-4552-4b7b-8c59-8ff9e40053d5" />

<img width="494" height="435" alt="image" src="https://github.com/user-attachments/assets/6c8a33cd-e693-45a1-9d9d-a1e996d5f6e6" />

## Ethnicity

<img width="1189" height="990" alt="image" src="https://github.com/user-attachments/assets/0396f298-3a66-4988-a528-03efc5535e60" />

<img width="1189" height="990" alt="image" src="https://github.com/user-attachments/assets/32d5c92d-4f03-4c8c-bb40-62f94926dce0" />

## Percentage of False-rated (score 1-3) claims over all claims

<img width="630" height="470" alt="image" src="https://github.com/user-attachments/assets/749bf159-5225-4296-a6cf-fdc9d4c925dd" />

## Focusing on education 

<img width="494" height="435" alt="image" src="https://github.com/user-attachments/assets/2195be49-7506-48e4-a5e8-c12dade630f4" />

After merging the datasets based on education level, we tried to see if the greater number of data points would reveal a stronger correlation or relationship between false-rated claims and life satisfaction. 

There is a gap between the 75-85% false-rated claims due to the distribution of false-rated claims as seen on the graph directly above this. 

# 5. Building the Model
- using scikit-learn
- tested both random forest and linear regression model
- linear regression had a lower error relative to a dumb model that always guesses the median

# 6. Conclusions
1. Guessing life satisfaction based on education alone results in an average error of about 0.0205 points
2. When misinformation is added to the model, the error decreases by only 0.002 points
3. We can’t say that there is a significant link between misinformation and life satisfaction

The major influence on life satisfaction based on our analysis is education

The average difference of life satisfaction between postgrads and people without a high school diploma is 1.35 points


# 7. AI Use Statement
AI used for draft code, debugging and error explanation. All AI generated code was explained, reviewed and modified to fit project purposes.
