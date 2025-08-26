# Project 
Impact of Thanksgiving on COVID-19 Cases in the United States 2020-2022. This goal of this project was to demonstrate learned skills in data cleaning, manipulation, visualization, and analysis. Using national and regional data from The New York Times COVID-19 dataset, this analysis compares trends in the cases and deaths before and after Thanksgiving Day and whether spikes vary by geographic region.

# Methods
Data preparation: data was imported, merged, and cleaned. Variables for incident cases and deaths were create at the national and regional (West, South, Northeast, North Central) levels as well as a Thanksgiving Day variable for each year.
Exploratory analysis: line plots of cumulative and incident cases and deaths over time were created to gauge general trends. Heatmaps, faceted line plots, and faceted bar plots show the trajectory of monthly incident cases and deaths by year and region. Regional daily incidence plots include a line to mark Thanksgiving day, visualizing general trends before and after the holiday. 
Model analysis: a negative binomial regression model was fit to assess the statistical significance of Thanksgiving Day by comparing overall versus the one month following the holiday. Models included an interaction term region*thanksgiving_period (1 month following) to measure regional difference.

# Key Findings
Data visualizations show relative peaks occurring November 2020-June 2021 and January 2022- May 2022 for cases and January--August 2021 and February-May 2022 for deaths. Months with the highest number of incident cases tend to fall in these peaks, with less extreme spikes throughout the year. Regions follow similar patterns, but the Southern region generally has more cases and deaths. Line and bar plots suggest spikes around November of each respective year, though regional and monthly variation make it difficult to decide conclusively. Negative binomial models confirm a significant spike following Thanksgiving day, with the 1-month period following the holiday increasing incident cases by a factor of 2.21. Statistical significance remains when controlling for region. Interaction terms suggest the effect of Thanksgiving is strongest in North Central and Northeast regions.

# Data Source
https://github.com/nytimes/covid-19-data
