# Methodology 

## Data Source(s)

- The data was downloaded from [CORGIS Cars Dataset](https://corgis-edu.github.io/corgis/csv/cars/) 
- The original CSV file contained 5,076 vehicle records and 18 columns.
- I mainly focused on car brands, engine types, city MPG, and highway MPG. 

## Data Preperation/Cleaning 

- I opened the CSV file using Python and seperated the data into lists.
- I checked that each row contained 18 columns.
- I used pandas to load the data into a DataFrame and check for missing values. No missing values were detected in the original columns.
- I found an unusual highway MPG value of 223 for a 2011 Cheverolet Silverado 1500 Hybrid.
- I removed this record from the analysis becasue it appeared to be a data entry error, leaving 5,075 records.
- I extracted engine sizes from the Engine Type column and converted them into numerical values.
- I excluded 60 records from the engine size comparison becasue their engine sizes could not be extracted.
- I used pandas to calculate averages and matplotlib to create three visualizations 

## Assumptions 

- I assumed that the city and highway MPG values were accurate, apart from the unusual value that was removed.
- I treated each vehicle record equally when calculating averages.
- I assumed that engine sizes listed with an L represented engine displacment in liters.
- I used average highway MPG to compare fuel efficiency between brands.

## Limitations

- The dataset does not represent every vehicle available today. 
- Different brands may have different numbers of vehicle records, which could affect the comparisons.
- Actual gas mileage can vary depending on driving habits, road conditions, and vehicle maintenance.
- Engine size could not be extracted from every vehicle record. 
- Engine size is not the only factor that affects gas mileage. 
- The relationship between engine size and MPG deos not necessarily prove that engine size alone causes lower fuel efficiency.






