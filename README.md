# Sleep Duration and Academic Performance

**Research Project: Investigating the Relationship Between Sleep Duration and University Students' Academic Performance**

---


## 1. 基本資料
| 項目 | 內容 |
| :--- | :--- |
| 姓名 / Name | 李秋伶 |
| 系級 / Department & Year | 生命科學暨生物科技學系一大一 |
| 學校 / University | 臺灣海洋大學 |
| 家鄉 / Hometown | 雅加達，印尼 |
| 日期 / Date | 115年 12月 7日 |
| Email | kayminamegan@gmail.com |
| GitHub | [https://github.com/kayyminaa](https://github.com/kayyminaa) |


## 2. 關於我 About Me
Hello everyone, I am Li Chiu-ling, a first-year student in the Department of Life Sciences and Biotechnology at the National Taiwan Ocean University. I have a keen interest in the intersection of science and technology. I have always been fascinated by how computers and artificial intelligence can help us understand life and address real-world challenges. It is this curiosity that led me to choose Life Sciences and Biotechnology as my major. During my university studies, I aim to broaden my professional expertise, enhance my skills in programming and data analysis, and strengthen my critical thinking and problem-solving abilities. I look forward to acquiring new knowledge, challenging myself, and exploring future possibilities for integrating science with technology.

For this project, I wanted to explore the relationship between sleep habits and academic performance using Python and statistical analysis.

## 2. My Question

**Research Question: Does sleeping longer relate to better academic performance among university students?**

Sleep plays an important role in students' daily lives. University students often have to balance studying, assignments, examinations, and personal responsibilities, which can affect their sleeping habits.

The purpose of this project is to investigate whether students who sleep longer tend to achieve higher academic performance, measured using their term GPA.

## 3. My Dataset

This project uses the **CMU Sleep dataset**, which contains **634 observations**.

The analysis focuses on two main variables:

| Variable | Description |
|---|---|
| `TotalSleepTime` | Total sleep duration, originally measured in minutes and converted into hours |
| `term_gpa` | Students' academic performance measured through term GPA |

The dataset was prepared and analyzed using Python. I selected these two variables because they directly relate to my research question.

**Dataset file:** `data/cmu-sleep.csv`

## 4. Python Tools

The following Python tools and libraries were used:

- **Python:** Main programming language used for the project.
- **Pandas:** Used to load, organize, and manipulate the dataset.
- **NumPy:** Used for numerical calculations.
- **Matplotlib:** Used to create graphs and visualizations.
- **SciPy:** Used to perform Pearson correlation analysis.
- **Scikit-learn:** Used for linear regression analysis.

## 5. Results

The analysis revealed a statistically significant but weak positive relationship between sleep duration and academic performance.

### Figure 1: Sleep Duration vs. Term GPA

![Scatter plot showing sleep duration against term GPA](./figure1_scatterplot.png)

**Interpretation:**

The scatter plot shows a slight upward trend between sleep duration and term GPA. This suggests that students who sleep longer tend to have slightly higher GPAs. However, the relationship is weak, meaning sleep duration alone is not a strong predictor of academic performance.

### Figure 2: Distribution of Sleep Duration

![Histogram showing the distribution of sleep duration](./figure2_histogram.png)

**Interpretation:**

The histogram illustrates how sleep duration is distributed across the observations. The average sleep duration in the dataset is approximately 6.62 hours.

### Statistical Results

| Statistical Measure | Result |
|---|---:|
| Number of observations | 634 |
| Average sleep duration | 6.62 hours |
| Average term GPA | 3.45 |
| Pearson correlation | 0.2017 |
| P-value | < 0.001 |
| R-squared | 0.0407 (4.07%) |
| Regression slope | +0.1191 |

**What do these results mean?**

- The Pearson correlation of 0.2017 indicates a weak positive relationship.
- The p-value below 0.001 indicates that the observed correlation is statistically significant.
- The R-squared value of 4.07% means that the linear regression model explains only a small proportion of the variation in term GPA.
- The positive regression slope suggests that an additional hour of sleep is associated with an estimated 0.1191-point increase in term GPA.

Overall, the findings suggest a positive association between sleep duration and academic performance, but the relationship is relatively weak.

## 6. Code I Can Explain

Here are three important pieces of Python code used in this project.

### Code 1: Loading and Preparing the Dataset

```python
import pandas as pd

df = pd.read_csv("cmu-sleep.csv")

df["SleepHours"] = df["TotalSleepTime"] / 60

df = df[["SleepHours", "term_gpa"]].dropna()
```

**Explanation:**

First, I imported Pandas to work with the dataset. I then loaded the CSV file and converted total sleep time from minutes into hours by dividing it by 60. Finally, I selected the two variables needed for my research and removed rows with missing values.

### Code 2: Calculating Pearson Correlation

```python
from scipy.stats import pearsonr

correlation, p_value = pearsonr(
    df["SleepHours"],
    df["term_gpa"]
)

print("Correlation:", correlation)
print("P-value:", p_value)
```

**Explanation:**

I used Pearson correlation to measure the strength and direction of the relationship between sleep duration and term GPA. The correlation value indicates whether the relationship is positive or negative, while the p-value helps determine whether the result is statistically significant.

### Code 3: Linear Regression

```python
from sklearn.linear_model import LinearRegression

X = df[["SleepHours"]]
y = df["term_gpa"]

model = LinearRegression()
model.fit(X, y)

print("Slope:", model.coef_[0])
print("R-squared:", model.score(X, y))
```

**Explanation:**

I used linear regression to examine how sleep duration relates to term GPA. The model calculates a regression slope and an R-squared value. These results help explain the direction of the relationship and how much variation in GPA is explained by the model.

*Note: These are representative code examples. Make sure they match the final code in your Colab notebook before submission.*

## 7. How I Used GenAI

I used ChatGPT as an AI learning assistant throughout this project.

One important interaction was asking ChatGPT to help me understand and interpret the Pearson correlation, p-value, and R-squared results.

This helped me understand that statistical significance does not necessarily mean a relationship is strong. Although the correlation was statistically significant, the value of 0.2017 showed that the relationship between sleep duration and academic performance was weak.

I also learned that correlation does not prove causation. Therefore, I cannot conclude that sleeping longer directly causes students to achieve higher GPAs.

GenAI helped me understand the analysis, but I still needed to review the results and make sure my interpretations were appropriate.

## 8. What I Learned

Through this project, I learned how to use Python to analyze a real dataset and investigate a research question.

Some of the most important things I learned were:

1. How to load and manipulate datasets using Pandas.
2. How to clean data and select relevant variables.
3. How to create visualizations to understand patterns in data.
4. How to calculate and interpret Pearson correlation.
5. How to perform linear regression using Scikit-learn.
6. How to interpret statistical significance and R-squared.
7. Why correlation does not necessarily imply causation.

The biggest lesson was that data analysis is not just about calculating numbers. It is also about understanding what the results actually mean and recognizing the limitations of the analysis.

## 9. Notebook

The complete Python analysis can be accessed through the Google Colab notebook below.

**[Open My Google Colab Notebook](https://colab.research.google.com/drive/1_yqqYyP8NFWQMwOCCocRtm6et11TXRyw#scrollTo=O7P_BlCQMHrW)**

The notebook contains the data preparation, statistical calculations, regression analysis, and visualizations used in this research.

## 10. Project Demo Video

**Project demonstration video:** 

[▶ Watch the Project Demo](research-demonstration.mp4)

The demonstration video should briefly introduce the research question, explain the dataset, show the Python analysis and visualizations, and summarize the findings.

---

## Final Conclusion

Based on the analysis of 634 observations, there is a statistically significant but weak positive relationship between sleep duration and academic performance.

Although longer sleep duration is associated with slightly higher term GPA, the low R-squared value indicates that sleep duration alone explains very little of the variation in academic performance.

Other factors, such as study habits, stress, health, and time management, may also influence students' academic results.

This project demonstrates how Python and statistical analysis can be used to investigate real-world questions while recognizing the limitations of the data and methods used.

---

## 🌐 Project Website

Explore the interactive website for this research project:

### [Visit My Sleep Duration & Academic Performance Website](https://kayyminaa.github.io/sleep-duration-academic-performance/)

The website provides an overview of the research question, dataset, statistical analysis, visualizations, and final findings.
