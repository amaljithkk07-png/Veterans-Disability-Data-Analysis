**VETERANS DISABILITY COMPENSATION ANALYSIS**

**Project Documentation – README**

**Project Title:** Veterans Disability Compensation Analysis

**Author:** Amaljith K K

**Project Type:** Data Analytics Project

**Tools:** Python, Jupyter Notebook

**Dataset:** Veterans Disability Compensation Dataset

1. **PROBLEM DEFINITION**

Veterans disability compensation data contains information about the number of beneficiaries across different counties, disability rating categories, age groups, and gender.

However, understanding the distribution and variation of disability compensation recipients across counties can be challenging when the dataset contains multiple numerical and categorical variables.

This project focuses on analysing the Veterans Disability Compensation dataset to identify patterns, compare beneficiary distributions, examine variations across disability rating categories, and understand how recipient counts differ by age group and gender.

The analysis uses Python-based data analysis techniques, including data cleaning, outlier detection, exploratory data analysis, and data visualization, to derive meaningful insights from the dataset.

2. **DATASET DESCRIPTION**

The dataset used in this project is the Veterans Disability Compensation dataset. It contains county-level information about veterans receiving disability compensation across different regions.

The dataset includes 3,148 records and 14 columns in its original form. It contains information related to county identification, state, county name, total disability compensation recipients, disability rating categories, age groups, and gender.

The dataset contains the following major attributes:

- FIPS Code
- State
- County Name
- Total Disability Compensation Recipients
- SCD Rating Categories (0%–20%, 30%–40%, 50%–60%, 70%–90%, and 100%)
- Age Groups (17–44, 45–64, and 65 or older)
- Male and Female Recipients

The dataset was processed using Python to improve data quality and prepare it for further analysis.

3. **TOOLS AND LIBRARIES USED**

The project was developed using Python and Jupyter Notebook for data processing, analysis, and visualization.

**Tools Used**

- Python: Used as the primary programming language for data analysis.
- Jupyter Notebook: Used as the development environment to write and execute Python code.

**Libraries Used**

- Pandas: Used for data loading, cleaning, manipulation, and analysis.
- NumPy: Used for numerical operations and data processing.
- Matplotlib: Used to create charts and visualizations.
- Seaborn: Used for statistical data visualization.

4. **PROJECT WORKFLOW**

The project follows a systematic data analytics workflow to examine the Veterans Disability Compensation Dataset.

The major stages of the project are:

1. Data Selection and Import: Selecting the original dataset and importing it into the Jupyter Notebook environment.
2. Data Pre-processing and Cleaning: Inspecting the dataset, handling missing values, removing duplicate records, standardizing column names, and converting data types.
3. Exploratory Data Analysis (EDA): Performing descriptive statistical analysis and examining recipient distributions across age groups, gender, disability rating categories, and states.
4. Data Visualization: Creating charts and interactive visualizations to understand patterns, relationships, and variations in the dataset.
5. Summary and Conclusion: Interpreting the findings and presenting the major insights obtained from the analysis.

**5.DATA PRE-PROCESSING AND CLEANING**

The original dataset contained 3,148 records and 14 columns. Data preprocessing was performed to improve data quality and prepare the dataset for analysis.

The cleaning process included:

- Inspecting missing values and data types.
- Removing duplicate records.
- Standardizing column names and text values.
- Converting numerical attributes into appropriate numeric formats.
- Identifying records with no analytical values.
- Formatting FIPS codes consistently.

After preprocessing, the final dataset contained 2,652 records and 14 columns, with no missing values or duplicate records.

**6\. OUTLIER DETECTION**

The Interquartile Range (IQR) method was used to identify potential outliers in the numerical attributes of the cleaned dataset.

The FIPS code was excluded because it is an identification field rather than an analytical measurement.

Potential outliers were retained because variations in recipient counts across counties may represent genuine differences rather than data errors.

**7.OUTPUT AND VISUALIZATION**

The project produces statistical summaries, analytical results, and visual representations of the dataset.

The major outputs include:

- Descriptive statistical summaries.
- Age group distribution analysis.
- Gender-wise recipient analysis.
- Disability rating category analysis.
- State-wise recipient distribution.
- Correlation analysis and heatmaps.
- Bar charts, histograms, and scatter plots.
- Interactive visualizations using Plotly.

The cleaned dataset is also exported in CSV and Excel formats for further use.

**8.HOW TO RUN THE PROJECT**

1. Install Python and Jupyter Notebook.
2. Install the required Python libraries: Pandas, NumPy, Matplotlib, Seaborn, and Plotly.
3. Place the original dataset in the project working directory.
4. Open the Veterans_Disability_Analysis.ipynb file using Jupyter Notebook.
5. Execute the notebook cells in the correct sequence.
6. Review the generated analytical results and visualizations.

Note: The cleaned dataset is also available as a separate Excel file.

**9.AUTHOR**

**Project Title:** Veterans Disability Compensation Analysis

**Author Name:** Amaljith K K

**Project Type:** Data Analytics Project

**Programming Language:** Python

**Development Environment:** Jupyter Notebook

**Dataset:** Veterans Disability Compensation Dataset