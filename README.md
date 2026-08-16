# COVID-19 Impact Analysis

## Project Overview

COVID-19 Impact Analysis is a data analytics project focused on analyzing the global impact and progression of the COVID-19 pandemic using real-world data from the **Our World in Data (OWID)** dataset.

The project uses Python-based data analysis and interactive visualization techniques to identify trends and patterns in confirmed cases, new cases, deaths, case fatality rates, and other COVID-19-related indicators.

The analysis provides country-wise, year-wise, and India vs. World comparisons to generate meaningful data-driven insights.

---

## Objectives

* Analyze the global spread and impact of COVID-19.
* Understand trends in confirmed cases and new cases.
* Analyze COVID-19-related deaths and fatality rates.
* Compare COVID-19 trends across different countries.
* Analyze year-wise changes in COVID-19 cases and deaths.
* Compare India's COVID-19 trends with global trends.
* Create interactive and informative visualizations.
* Generate meaningful insights from real-world data.

---

## Dataset

The project uses the **Our World in Data COVID-19 dataset**.

Source:

https://github.com/owid/covid-19-data

Dataset:

https://covid.ourworldindata.org/data/owid-covid-data.csv

The dataset contains COVID-19-related information for countries and regions across different dates.

### Important Features Used

* `location`
* `date`
* `total_cases`
* `new_cases`
* `total_deaths`
* `new_deaths`
* `population`
* `people_vaccinated`
* `people_fully_vaccinated`

Additional features were derived during the analysis to support deeper insights.

---

## Technologies Used

| Technology   | Purpose                             |
| ------------ | ----------------------------------- |
| Python       | Data analysis and preprocessing     |
| Pandas       | Data manipulation and analysis      |
| NumPy        | Numerical operations                |
| Plotly       | Interactive data visualization      |
| Google Colab | Development environment             |
| GitHub       | Project version control and hosting |

---

## Data Analysis Process

The project follows a structured data analytics workflow:

### 1. Data Collection

The COVID-19 dataset was obtained from Our World in Data.

### 2. Data Cleaning

The dataset was inspected for:

* Missing values
* Unnecessary columns
* Incorrect data types
* Duplicate or irrelevant information

Missing-value percentages were calculated to understand data quality.

### 3. Data Preprocessing

The `date` column was converted into a datetime format.

Year information was extracted from the date field to perform year-wise analysis.

### 4. Exploratory Data Analysis

The dataset was explored to identify:

* COVID-19 case trends
* Daily new cases
* Death trends
* Country-wise differences
* Year-wise changes
* India's position compared with global trends

### 5. Feature Engineering

Additional analytical metrics were created, including:

**Recovery Rate**

Estimated recoveries divided by total cases.

**Case Growth Rate**

New cases divided by total cases.

**Vaccination Rate**

People fully vaccinated divided by population.

---

## Visualizations

Interactive visualizations were created using Plotly.

### Confirmed Cases Day-wise

Analyzes the progression of confirmed COVID-19 cases over time.

### Confirmed Cases Year-wise

Shows the maximum confirmed cases recorded across different years.

### New Cases Daily

Highlights daily fluctuations in newly reported COVID-19 cases.

### Country-wise Confirmed Cases

Compares COVID-19 cases across different countries.

### Top 10 Countries

Identifies countries with the highest number of confirmed COVID-19 cases.

### Choropleth Map

Provides a geographical representation of COVID-19 cases across countries.

### India vs World

Compares India's COVID-19 trends with global trends.

### Case Fatality Rate

Analyzes the relationship between confirmed cases and deaths using case fatality rate visualizations.

---

## Key Insights

The analysis helps identify:

* Significant variations in COVID-19 cases across countries.
* Changes in case growth across different periods.
* Countries with comparatively high numbers of confirmed cases.
* Major fluctuations in daily new cases.
* Differences between India's COVID-19 progression and global trends.
* The relationship between confirmed cases and reported deaths.
* The impact of vaccination and population differences on COVID-19 trends.

---



## How to Run the Project

### Using Google Colab

1. Open the `.ipynb` file in Google Colab.
2. Upload the dataset if required.
3. Run the notebook cells sequentially.
4. Explore the generated visualizations and insights.



## Skills Demonstrated

* Data Cleaning
* Data Preprocessing
* Exploratory Data Analysis
* Feature Engineering
* Data Manipulation
* Statistical Analysis
* Data Visualization
* Interactive Dashboard Development
* Trend Analysis
* Comparative Analysis
* Data-Driven Insights

---

## Future Improvements

The project can be further enhanced by:

* Adding a complete interactive **Power BI dashboard**.
* Including additional vaccination analysis.
* Applying predictive models for COVID-19 trend forecasting.
* Adding automated data updates.
* Performing correlation and statistical analysis.
* Deploying the dashboard as a web application.

---

## Conclusion

This project demonstrates how real-world COVID-19 data can be transformed into meaningful insights through data cleaning, exploratory analysis, feature engineering, and interactive visualization.

The analysis provides a comprehensive view of COVID-19 trends at global, country, and India-specific levels and demonstrates the practical application of Python and data analytics techniques.

---


## License

This project is intended for educational and analytical purposes.
