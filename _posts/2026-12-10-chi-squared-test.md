#############################################
# AB Testing - Our Task for ABC Grocery
#############################################

# IMPORT REQUIRED PACKAGES

import pandas as pd
from scipy.stats import chi2_contingency, chi2

# IMPORT DATA

campaign_data = pd.read_excel("grocery_database.xlsx", sheet_name = "campaign_data")

# FILTER OUR DATA
# only want to compare mailer 1 and mailer 2 and not control so need to filter

campaign_data = campaign_data.loc[campaign_data["mailer_type"] != "Control"] # campaign data tab, the mailer type column, 
#this drops control rows in mailer type column

# SUMMARISE TO GET OUT OBSERVED FREQUENCIES

observed_values = pd.crosstab(campaign_data["mailer_type"], campaign_data["signup_flag"]).values
#data needs to be in form of an array to do x2 .values to return an array. Get your matrix of those two columns

observed_values = pd.crosstab(campaign_data["mailer_type"], campaign_data["signup_flag"]).values
mailer1_signup_rate = 123 / (252 + 123)
mailer2_signup_rate = 127 / (209 + 127)
print(mailer1_signup_rate, mailer2_signup_rate)
# tells you the signup % of mailer 1 and 2

# STATE HYPOTHESIS & SET ACCEPTANCE CRITERIA

null_hypothesis = "There is no relationship between mailer type and signup rate. They are independent"
alternate_hypothesis = "There is a relationship between mailer type and signup rate. They are not independent"
acceptance_criteria = 0.05 

# CALCULATE EXPECTED FREQUENCIES & CHI SQUARE STATISTIC

chi2_statistic, p_value, dof, expected_values = chi2_contingency(observed_values, correction = False) #yates correction if df is 1
print(chi2_statistic, p_value)
# as p 0.16 we can retain null hyp as p is > 0.05 no sig diff between sign up between m1 and m2
# can use critical value for chi2 statistic

# FIND THE CRITICAL VLAUE FOR OUR TEST

critical_value = chi2.ppf(1 - acceptance_criteria, dof)
print(critical_value)
# ppf is % point function, finds crit value along chi2 distribution based on acceptance criteria. use 1- acc criteria, pass dof to find right critical vlaue for our scenario.

# PRINT THE RESULTS (Chi Square Statistic)

if chi2_statistic >= critical_value:
    print(f"As our chi-square statistic of {chi2_statistic} is higher than our critical value of {critical_value} - we reject the null hypothesis, and conclude that : {alternate_hypothesis}")
else:
    print(f"As our chi-square statistic of {chi2_statistic} is lower than our critical value of {critical_value} - we retain the null hypothesis, and conclude that : {null_hypothesis}")
    

# PRINT THE RESULTS (p-value)

if p_value <= acceptance_criteria:
    print(f"As our p-value of {p_value} is lower than our acceptance_criteria of {acceptance_criteria} - we reject the null hypothesis, and conclude that : {alternate_hypothesis}")
else:
    print(f"As our p-value of {p_value} is higher than our acceptance_criteria of {acceptance_criteria} - we retain the null hypothesis, and conclude that : {null_hypothesis}")
























