Store Sales Data Analysis

This project is about analyzing the sales data of a store using python. Questions range from understanding time series data, performing Statical inference to understand the data, relationship between variables, and the trend.

The data is stored in a csv file and the analysis is done using pandas, numpy, matplotlib, seaborn, statsmodels.

Data: Weekly sales data stored in a csv file in the datasets folder.
<br>images folder contains the images of the analysis. It shows the trends and relationships between the variables.
sales_data_analysis.ipynb is the jupyter notebook that contains the analysis.

Key Insights:
1. We see sudden increase in sales on April 29, 2013, amongst both the genders of purchasers.
2. Change in sales is statistically significant when you compare the sales before and after that date. Used t-test to compare the means of the two groups.
3. Sales for female purchases drop over time, while sales for male purchases increase over time.
4. While sudden increase in sales was noticed in both the genders, change in proportions of sales in male and female purchases before and after the event date is statistically significant. Used z test for proportions to compare the proportions of the two groups.
5. Analyzed how the sales are distributed over the day. Noticed 39.41% sales in afternoon time, 30.76% sales in morning time, 20.95% sales in evening time, and 8.95% sales in night time.
    dayparts	sales_percentage
    0	afternoon	39.413397
    1	evening	20.858517
    2	morning	30.769005
    3	night	8.959081