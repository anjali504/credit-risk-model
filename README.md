I worked on a Credit Risk Analysis project using Python and Jupyter Notebook. My goal was to clean, explore, and understand credit-risk data before building a prediction model.

I used:

pandas and numpy for data manipulation

matplotlib and seaborn for visualization

scikit-learn for preprocessing and (later) modeling

warnings, os, and pathlib for setup and file handling

Steps I Completed

Data Loading:
I loaded the dataset from my local drive using pandas.

Data Cleaning:
I checked for duplicates and missing values, then removed duplicates.
I filled missing values in person_emp_length and loan_int_rate with their median.
I also filtered out unrealistic ages (kept person_age < 100).

Feature Engineering:
I created two new categorical features:

income_group_custom (Low, Medium, High) based on income range

emp_length_group (Short, Medium, Long) based on years of employment.

Exploratory Data Analysis (EDA):
I explored patterns through visualizations — distributions of income, age, loan grade, and home ownership; relationships between loan defaults, income, and employment length.
These plots helped me see that lower income and shorter employment history were linked with higher default rates, and prior defaults were a strong predictor of new defaults.
