---
# Do not edit the text between these lines!
layout: default
---

# EX09: Data Analysis for Continuous Improvement

## My Idea

We analyzed whether students who rate quiz preparation as more effective also report stronger understanding of course material. Our goal was to see whether improving quiz effectiveness could be a meaningful way to improve student learning in COMP110.

---

## Summary of Analysis

To investigate this idea, we combined the two survey datasets and focused on the `qz_effective` and `understanding` columns.

First, we cleaned the data by removing empty responses and converting remaining values into integers.

Then, we created three visualizations:

1. A bar chart comparing average quiz effectiveness and average understanding ratings  
2. A count plot showing how quiz effectiveness ratings are distributed  
3. A boxplot showing the relationship between quiz effectiveness and understanding  

These graphs helped us identify patterns in how students perceive quizzes and learning.

---

## Results

The average quiz effectiveness rating was higher than the average understanding rating.

Most students rated quiz effectiveness relatively high, with ratings of 5, 6, and 7 appearing most frequently.

Most importantly, the boxplot suggests a positive relationship between quiz effectiveness and student understanding. Students who rated quiz preparation more highly generally also reported stronger understanding of course material.

---

## Visualizations

![Average Quiz Effectiveness and Understanding](avg_quiz_understanding.png)

![Distribution of Quiz Effectiveness Ratings](quiz_distribution.png)

![Student Understanding by Quiz Effectiveness Rating](quiz_vs_understanding_boxplot.png)

---

## Conclusion

The data suggests that quiz effectiveness is positively related to student understanding. Students who rated quizzes as more effective also reported higher levels of understanding.

This supports our idea that improving quiz design may help students learn course material more effectively.

However, this analysis does not prove that quizzes directly cause higher understanding. Other factors such as course difficulty, study habits, and prior experience may also influence student learning.

In the future, it would be helpful to compare quiz effectiveness with additional variables such as pace, difficulty, and recommendation ratings to better understand overall student experience.