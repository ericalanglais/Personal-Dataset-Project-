## Motivation
The question I wanted to explore was how hospital admissions varied across New York State. I decided to answer this question at the county-wide level, specifically those in the Upper and Mid-Hudson region valley: Dutchess, Orange, Putnam, Rockland, Ulster, and Westchester County. 
## Data  
To answer my question, I used the dataset "Hospital Inpatient Discharges (SPARCS De-Identified): Adult Prevention Quality Indicators (PQI) by County: Beginning 2009" from the New York State's Health Data website (https://health.data.ny.gov/Health/Hospital-Inpatient-Discharges-SPARCS-De-Identified/iqp6-vdi4/about_data). This dataset tracks the rate of individuals per 100,000 people in a county who went to the hospital for a condition that could have been prevented or made less severe if treated earlier. I also used the dataset "2025 New York Data" from https://www.countyhealthrankings.org/health-data/new-york/data-and-resources. Because of the unique segmentation of the Excel sheet, R was not able to make meaning of the .csv. Thus, I manually created a new dataframe with just the ratios of the number of individuals person per one primary care provider in each county. 
## Data Cleaning
Because of the rates of admission had decimal points in them, they were treated as a character data type by R. I converted both rate observed and expected rate columns to integers, and then filtered out the NA values. Then, I filtered the data to keep only the rows that had the counties I wanted to look at, which were Dutchess, Orange, Putnam, Rockland, Ulster, and Westchester. Next, some entries had inconsistent capitalization of PQIs that led to R treating them as different types of admissions, so I made the data consistent by changing all instances of the words "Short-Term" and "Long-Term" to "Short-term" and "Long-term", respectively. Additionally, I changed the PQI name from "Chronic Obstructive Pulmonary Disease (COPD) or Asthma in Older Adults" to the shorter "COPD or Asthma in Older Adults." I also changed the column 'Patient.County' name to 'County'. Lastly, I created a new column called "Prediction.Error" that subtracted the expected rate from the observed rate. 
In the provider data, I created a new column called "Provider.Per.100.000" that converted the provider ratio from number of individuals per one primary care provider to number of primary care providers per 100,000 people, to match the rate in the PQI data. I did this by dividing 100,000 by each initial ratio. Then, I left-joined this this table to the PQI table. 
## Prevention Quality Indicator 
<img width="1400" height="865" alt="image" src="https://github.com/user-attachments/assets/3ac27316-3830-4cda-ba6c-6d285ba0b009" />
&nbsp;
The first graph I created was a scatterplot of observed vs expected number of hospital admissions per 100,000 people across all conditions, which showed a very strong, linear  relationship.
I fit a linear model to the data, and the resulting equation was Predicted Observed Rate = 2.631606 + 0.897179 * Expected Rate, with an R-squared value of 0.9208, further verifying that there
is a good match between expected outcomes and observed outcomes. I noticed that certain counties seemed to have different trends --- counties like Ulster and Orange seem to have higher observed
rates compared to their expected, while counties like Putnam and Rockland seemed to have lower observed rates compared to their expected rates. Whether or not this disparity has anything to do
with median income is a question that lead me to do additional analysis, which I will upload at for the final submission! Along with the county difference, I noticed two different "groupings", 
so I plotted the same information with the colors being the specific conditions instead.

&nbsp;
<img width="1400" height="865" alt="image" src="https://github.com/user-attachments/assets/0ffc32b5-a2cb-4433-a03d-e8b2afdc62ee" />
&nbsp;
Because of the number of unique conditions, as well as the length of their names, this graph was messy. However, what I took away was that most of the points on the right forming a clump were
composite scores, which made sense that these numbers would be higher because they compiled, for example, all rates for chronic conditions. 

## Prediction Error 
<img width="1400" height="865" alt="image" src="https://github.com/user-attachments/assets/6948eb07-d32e-4b93-9f63-c4de8f4d5ff4" />
Though I got a large correlation coefficent when applying a linear model to the expected versus observed Prevention Quality Indicators, because of the potential patterns I wanted to look at prediction error across years for each country. First, I plotted the prediction error of all PQI over time, with points colored by years. Similar to the first figure, I saw that Ulster (blue) tended to underpredict the rate of hospital admissions, while Rockland (teal) tended to overpredict. Noticed the spike in prediction error around 2016 for Ulster, I filtered the data to find the rows where the prediction error was over 200 all were for Prevention Quality Acute Composite. 
<img width="1400" height="865" alt="image" src="https://github.com/user-attachments/assets/3cae2576-7528-4b6b-9c6a-c48070f811c3" />
To look closer at this trend, I made a lineplot of prediction errors for the Prevention Quality Acute Composite measure. After a spike in 2016, Ulster appears to return to an error similar to the other counties. However, it appears that they settle into two groups --- Orange, Rockland, and Ulster all have positive errors (meaning underestimated) while Dutchess, Westchester, and Putnam all have negative errors (meaning overestimated). 
## Accounting for Availability of Providers 
<img width="1400" height="865" alt="image" src="https://github.com/user-attachments/assets/a0b0b8a5-e41b-4e37-96cc-d2962333b1b1" />
After joining the providers per 100,000 individuals into my table, as described in my data methods section, I plotted the providers versus the prediction errors for Prevention Quality Acute Composite. 
<img width="1400" height="865" alt="image" src="https://github.com/user-attachments/assets/5d71bc43-8c58-44eb-bdb2-8337645e11ab" />
Considering that PCP numbers may more directly affect chronic conditions because they require more regular care, I plotted the providers versus the prediction errors for Prevention Quality Chronic Composite. 

