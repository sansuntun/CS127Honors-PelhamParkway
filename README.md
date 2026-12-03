# CS127 Honors Project: Pelham Parkway by Sansu Tun 

## What is economic mobility? How does the Opportunity Atlas work? 

The Opportunity Atlas, the main database used in this analysis, studies intergenerational economic mobility. This refers to how children fare economically in reference to their parents' economic status, organized by their geographic location. Using anonymized Census and federal tax records, researchers identified children born between 1978 and 1983 whose parents' income was at the 25th percentile and measured their household income ranks in their mid-30s. The key variable, kfr_pooled_pooled_p25, captures the average adult income rank of these children (all races and genders combined) whose parents were at the 25th percentile, which they use as the main descriptor of mobility. The data is organized by census tracts, which are permanent subdivisions of counties with roughly 4,000 people (ranging from 1,200 to 8,000), allowing the Atlas to stay consistent with Census Bureau standards and update with each census cycle. Overall, the findings across the US show that outcomes vary dramatically by neighborhood, sometimes even between areas only a mile apart, driven by factors such as poverty rate, family structure, and school quality. In this website, we take a closer look at the mobility outcomes across census tracts in Pelham Parkway, a neighborhood in the Bronx. 

## Historical overview of economic mobility in the Bronx 
The Bronx is a large and diverse neighborhood with varying economic outcomes across the borough. The median household income in the Bronx is $51,360, but median household income ranges from $6,152 up to $250,001. The poverty rate can also vary greatly amongst neighborhoods, for example the poverty rate is 18.3% in Pelham Parkway, compared to 45.8% in Claremont Village-Claremont East. Opportunity in the Bronx has been shaped by many historical factors, including discriminatory redlining practices during the 1930's, housing disinvestment with the loss of about 100,000 housing units between 1970 and 1981, and construction of the Cross Bronx Expressway, which displaced 40,000 residents and disrupted existing communities. The Bronx regularly underperforms the rest of New York City, with a median household income in 2024 that was 43% less (at $47,600) than the citywide median ($83,970) and a poverty rate of 28.8%, compared to the citywide 18%. To address these economic disparities, there has been recent state legislation that attempts to target the Bronx, promoting economic growth and revitalization of infrastructure, such as the $20 million awarded to the neighborhood of Greater Morris Park as part of the Downtown Revitalization Initiative (DRI).

## Neighborhood demographics 

* Population: 2,367
* Racial composition: 35% white, 12% black, 11% Asian, 31% hispanic, 9% two,
and 1% other
* Median household income: $57,474, 18.6% persons below poverty line
* Gender: 53% Female, 47% Male

## Neighborhood Spotlight 

![Spotlight Map](PelhamParkwaySpotlight.png)

### Included Neighborhood Tracts in the Analysis: 22401,23200, 23600, 24000, 22403, 22404, 22800, 23000, 23800

## How Pelham Parkway compares to NYC 

![Spotlight Map](PP_NYC_Distribution.png)

In order to get a picture of how Pelham Parkway compares to the rest of New York City with regard to economic mobility, I overlaid the mean kfr_pooled_pooled variable for Pelham Parkway over the distribution of kfr_pooled_pooled values for all of New York City. As seen in the placement of the mean line around the center of the distribution, Pelham Parkway's economic mobility can be seen as average compared to the rest of the city.

## How Pelham Parkway compares to the rest of the Bronx 

![Spotlight Map](PP_NYC_Distribution.png)

In order to get a picture of how Pelham Parkway compares to the rest of New York City with regard to economic mobility, I overlaid the mean kfr_pooled_pooled variable for Pelham Parkway over the distribution of kfr_pooled_pooled values for all of New York City. As seen in the placement of the mean line around the center of the distribution, Pelham Parkway's economic mobility can be seen as average compared to the rest of the city.

## Mobility score distribution for Pelham Parkway 

![Spotlight Map](Mobility_Box_PP.png)

Through plotting the kfr_pooled_pooled values for Pelham Parkway in a boxplot, we are able to observe that there are two tracts that are considered outliers with regard to mobility, one at the minimum of the range and one at the maximum. Aside from these two outliers, the boxplot is relatively symmetrical about the median, indicating that the rest of the tracts fall within a normal distribution without a particular skew in a given direction, meaning that these tracts have a relatively equal distribution with regard to mobility.

## Mobility score comparison by tract across Pelham Parkway 

![Spotlight Map](Mobility_Box_PP.png)

In this bar chart, I was able to look at the economic mobility of each of the individual tracts in the neighborhood with more specificity. This revealed that tract 24000 was the tract with the minimum mobility value and tract 23200 was the tract with the highest mobility value. Revealing the individual tracts with the lowest and highest mobility, respectively, will allow us to explore the characteristics of those individual tracts and interrogate what disposes a particular tract in a neighborhood to skew lower with regard to economic mobility.


