# hcde-410-final
The USDA has stopped collecting food insecurity data, which means the data we currently have is a valuable resource to understanding current trends, especially as SNAP is currently undergoing cuts. My reserach aims to understand how food insecurity rates and the share of food insecure individuals eligible for SNAP benefits has changed in Washington State down to the county level from 2018-2024. My research shows that food insecurity is coninuing to rise and the share of food insecure individuals eligible for SNAP benifits are decreasing. 

## Research Questions
1. How has food insecurity changed over time on the county level in Washington from 2018-2024?
2. How has the share of food insecure individuals eligible for SNAP benefits changed from 2018-2024?
3. Is there a correlation between a county's food insecurity rate and the share of its food insecure individuals who are eligible for SNAP from 2018-2024?
4. How has the average county meal cost changed over time? Does this change correlate with changes in food insecurity rates from 2018-2022?

## How to run
- Run the code in A7.ipynb from top to bottom. 
- Python version: 3.13.13
- Packages: pandas, numpy, matplotlib, plotly, and ipywidgets. 
- The code uses the CSV files 2018-2024FI.csv (county level data), and State_Level_FI_2018-2024.csv (state level data), which need to sit in the same folder as the notebook.

Run creates the charts and the pages in docs/ (https://ellagebers-uw.github.io/hcde-410-final/index.html)
GitHub Pages must deploed from the main branch, /docs folder

## Data Sources:
- Feeding America, "Map the Meal Gap" interactive map: https://map.feedingamerica.org/county/2024/overall/washington
- Feeding America, "Map the Meal Gap" full dataset (received on Nov 9, 2026), which can be accesed here: https://www.feedingamerica.org/research/map-the-meal-gap/by-county
- The dataset is publicly available and can be used for research, non-commercial, and educational use, with the “hope that the nationwide network of food banks, statewide state associations, food pantries and meal programs, as well as people facing food insecurity, policymakers, organizations and supporters will use this information and engage in the movement to end hunger.” The csv files I recived from Feeding America were used to create the csv files used in this project.

## References
[1] Coulson, M. (2025, October 29). *What is SNAP? And why does it matter?* Johns Hopkins Bloomberg School of Public Health. https://publichealth.jhu.edu/2025/what-is-snap-and-why-does-it-matter

[2] Feeding America. (n.d.). *Hunger and food insecurity*. https://www.feedingamerica.org/hunger-in-america/food-insecurity

[3] Feeding America. (2022, September 8). *Reduced food insecurity in 2021*. https://www.feedingamerica.org/about-us/press-room/USDA-Report-for-2021

[4] Nchako, C. (2024, September 6). *Food insecurity rises for the second year in a row*. Center on Budget and Policy Priorities. https://www.cbpp.org/blog/food-insecurity-rises-for-the-second-year-in-a-row

[5] Qiu, L. (2026, November 10). Trump administration moves to further limit SNAP eligibility, affecting millions. *The New York Times*. https://www.nytimes.com/2026/11/10/us/snap-eligibility-food-stamps-trump.html

[6] U.S. Department of Agriculture, Economic Research Service. (2026, March 30). *Food security in the U.S.: Definitions of food security*. https://www.ers.usda.gov/topics/food-nutrition-assistance/food-security-in-the-us/definitions-of-food-security

## Licensing
See LICENSE file for information

## AI Use
Claude was used to write the data charts and html page code. I checked it's outputs against the CSV files and analyzed the data implications myself. Claude was also used to check my README file work and format citations.