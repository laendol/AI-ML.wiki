[Original source](https://www.statology.org/cohens-kappa-statistic/)
# Cohen's Kappa
![image](https://user-images.githubusercontent.com/15357871/201087265-3c3e9023-9c71-41b0-87fc-dd74eb324d2d.png)

## Calculation

Suppose two museum curators are asked to rate 70 paintings on whether they’re good enough to be hung in a new exhibit.
The following 2×2 table shows the results of the ratings:

![image](https://user-images.githubusercontent.com/15357871/201087512-fd7acdf1-42d2-4e36-9749-6b323719dd7b.png)

## Step 1: Calculate relative agreement (po) between raters.

First, we’ll calculate the relative agreement between the raters. 
This is simply the proportion of total ratings that the raters both said “Yes” or both said “No” on. 

* po = (Both said Yes + Both said No) / (Total Ratings)
* po = (25 + 20) / (70) = 0.6429

## Step 2: Calculate the hypothetical probability of chance agreement (pe) between raters.

* P(“Yes”) = ((25+10)/70) * ((25+15)/70) = 0.285714
* P(“No”) = ((15+20)/70) * ((10+20)/70) = 0.214285
* pe = 0.285714 + 0.214285 = 0.5

## Step 3: Calculate Cohen’s Kappa

* k = (po – pe) / (1 – pe)
* k = (0.6429 – 0.5) / (1 – 0.5)
* k = 0.2857

Cohen’s Kappa turns out to be 0.2857. 
Based on the table from earlier, we would say that the two raters only had a “fair” level of agreement.