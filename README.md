## Zomato Data Analysis Project
## Exploratory Data Analysis using Python
## Project Overview
This project explores a Zomato restaurant dataset using Python. It examines restaurant categories, customer votes, ratings, online ordering, table booking, and the approximate cost for two people. Pandas is used to prepare and summarize the data, while Matplotlib and Seaborn are used to visualize patterns.
## Objectives
- Inspect the dataset structure and summary statistics.
- Prepare rating values and column names for analysis.
- Check missing values and duplicate records.
- Compare restaurant types by votes, count, average rating, and estimated cost.
- Explore the relationship between ratings, votes, and online-ordering availability.
## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
## Dataset Overview
The supplied CSV contains 148 rows and 7 columns. Each row represents a restaurant record.
Column	Description
Restaurant Name	Restaurant name
Online_Order	Online order availability
Book_Table	Table booking availability
Rate	Restaurant rating in x/5 format
Votes	Number of customer votes
Approx_Cost(For Two People)	Approximate cost for two
Listed_In(Type)	Restaurant category
## Data Cleaning
- Converted ratings from text (for example, 4.1/5) to numeric values by extracting the value before /.
- Converted column names to lowercase.
- Renamed approx_cost(for two people) to approx_cost.
- Checked for missing values and duplicate rows.
- The checks found no missing values and no fully duplicated rows.
## EDA Questions
The analysis explores these ten questions:
1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?
## Key Findings
- Dining is the most common category, representing 110 of 148 records (74.3%).
- Dining restaurants received the highest total votes: 20,363.
- Table booking is uncommon: 8 records (5.4%) offer it, while 140 (94.6%) do not.
- Empire Restaurant has the highest vote count (4,884), followed by Meghana Foods (4,401). Onesta appears twice among the top five records.
- Ratings and votes have a moderate positive correlation (r ≈ 0.49); this association does not imply causation.
- The other category has the highest average rating (3.91/5), followed by Buffet (3.84), Cafes (3.77), and Dining (3.57).
- The overall mean rating is 3.63, the median is 3.7, and the mode is 3.8. Observed ratings range from 2.6 to 4.6.
- Buffet has the highest average approximate cost for two (671.43).
- Records with online ordering have a higher average rating (3.86) than records without online ordering (3.49).
- Dining has the most records without online ordering: 77.
## Conclusion
In this dataset, Dining is the largest restaurant category and has the highest total customer votes, while Buffet has the highest average approximate cost for two. The other category has the highest mean rating, though it includes fewer records. Table booking is uncommon, and online-ordering availability is associated with higher ratings in this sample.

These findings describe only the 148 supplied records and should not be generalized to all Zomato restaurants.
