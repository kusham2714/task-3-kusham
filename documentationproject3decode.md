# Project 3: Coffee Recommendation System

## Introduction

In this project, I created a simple Coffee Recommendation System using Python and a coffee sales dataset. The system recommends a coffee based on the user's preferred time of the day. Instead of using hardcoded recommendations, the system uses real data from the dataset to find the most popular coffee for the selected time period.

## Objective

The main objective of this project is to understand the basic concept of recommendation systems by using user preferences and historical data.

## Tools and Technologies Used

* Python
* Pandas
* Jupyter Notebook / VS Code

## Dataset Information

The dataset contains information related to coffee sales, including:

* Coffee Name
* Time of Day
* Weekday
* Month Name
* Sales Amount
* Payment Type
* Date and Time

The dataset was used to identify which coffee types are most popular during different times of the day.

## Working of the Project

### Step 1: Load the Dataset

The coffee sales dataset was loaded using the Pandas library.

### Step 2: Take User Input

The user is asked to enter their preferred time of the day:

* Morning
* Afternoon
* Night

### Step 3: Filter the Dataset

The dataset is filtered according to the user's selected time preference.

### Step 4: Generate Recommendation

After filtering the data, the most frequently sold coffee is identified using the mode() function.

### Step 5: Display Recommendation

The recommended coffee is displayed to the user.

## Example

User Input:

Afternoon

Output:

Recommended Coffee: Latte

## Logic Used

The recommendation is generated using frequency-based filtering.

* User selects a preferred time.
* Matching records are extracted from the dataset.
* The most common coffee in those records is selected.
* The selected coffee is recommended to the user.

## Skills Learned

Through this project, I learned:

* Working with datasets using Pandas
* Filtering data based on conditions
* Taking user input in Python
* Implementing recommendation logic
* Understanding basic recommendation systems

## Challenges Faced

One challenge was filtering the dataset correctly according to user preferences. I also learned how to extract the most frequently occurring value from a dataset using the mode() function.

## Future Improvements

In the future, this project can be improved by:

* Adding multiple user preferences such as weekday and budget
* Recommending the top three coffee options
* Creating a graphical user interface (GUI)
* Using machine learning-based recommendation techniques

## Conclusion

This project helped me understand how recommendation systems work using real-world data. By combining user preferences with historical coffee sales data, I was able to build a simple recommendation system that provides personalized coffee suggestions.
