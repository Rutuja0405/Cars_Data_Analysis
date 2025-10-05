 Cars Data Analysis Project

This is one of my beginner-friendly projects where I am learning Data Analysis with Python.  
In this project, I worked on a dataset containing information about different cars.  
The main goal was to **practice data cleaning, filtering, and analysis using Python and Pandas.

---

## What I Learned
While working on this project, I learned how to:
- Import and work with CSV files in Jupyter Notebook
- Clean data by handling missing values
- Filter rows based on conditions
- Use different Pandas functions to explore and manipulate data

Here are some of the important commands I used:

- `import pandas as pd` → to import the Pandas library  
- `pd.read_csv()` → to load the CSV file into a DataFrame  
- `head()` → to display the first few rows of the data (default is 5)  
- `shape` → to check the number of rows and columns  
- `df.isnull().sum()` → to find missing values in each column  
- `fillna()` → to fill missing values with a specific value (like the mean)  
- `value_counts()` → to see all unique values in a column with their counts  
- `isin()` → to filter records that match specific values  
- `apply()` → to apply a custom function to a column

---

## Questions I Solved

Here are the steps and questions I worked on during this project:

1. **Data Cleaning**  
   - Find all the missing values in the dataset.
   - If any column has missing values, fill them with the **mean** of that column.

2. **Exploring the Data**  
   - Check all the unique car **Makes** in the dataset.
   - Find how many times each car Make appears (its count).

3. **Filtering Records**  
   - Show only the records where the **Origin** is either *Asia* or *Europe*.

4. **Removing Unwanted Data**  
   - Remove all rows where the **Weight** of the car is greater than 4000.

5. **Applying a Function**  
   - Increase all values in the `MPG_City` column by **3**.