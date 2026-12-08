### Michael Pitts
Undergraduate at CU Boulder studying Geography w/ GIS emphasis, minor in Atmospheric and Oceanic Science. Currently working on GIS project for the community of Beulah Valley, Colorado to help recover after the Aspen Acres Fire. 

![Key West](https://www.keysseaplanes.com/wp-content/uploads/2017/11/key-west-feat-300-200.jpg "Key West")

### Contact Information
* michael.pitts@colorado.edu
* [www.linkedin.com/in/michaelpitts21](www.linkedin.com/in/)

### Lake Peachtree
Map of Lake Peachtree located in Peachtree City, Georgia.

<embed type="text/html" src="img/lakeptc.html" width="600" height="600">


# Portfolio Posts


## Temperature Trend in Peachtree City, Georgia

### Overview

This project examines long-term changes in annual average temperature in Peachtree City, Georgia. Historical climate observations from Atlanta Regional Airport-Falcon Field were used to calculate annual average temperature and identify if a long-term trend exists. Unfortunately, data at this site only goes back to 1994 but is the most reliable data source in Peachtree City. 

### Data and Methods

I used historical climate data from NOAA's National Centers for Environmental Information (NCEI) through the Climate Data Online (CDO) portal. Monthly average temperature observations were grouped by year to calculate annual average temperature. A linear regression was then used to estimate the long-term trend in annual temperature.

### Annual Temperature Trends

<img src="img/ptc_temp_trend.png" width="600">

**Figure 1. Annual average temperature in Peachtree City, Georgia.**

The annual temperature record shows year-to-year variability, but the overall trend is an increase in annual temperature. 
The linear regression indicates a change of approximately 0.06 degrees Celsius per year over the period analyzed. 

### Context

This site is located in an area where there has been minimal change in immediate surroundings as it is located at an airport and is the station used for the regional NWS office. While the period of record is short for most stations, this consistency of the site shows this increase in temperature over the last three decades is meaningful. However, there is one factor I believe should be considered for this site. As displayed by the graph above, average yearly temperatures were almost always below 17 Celsius prior to the mid-2010s. Starting in the mid-2010s, average yearly temperatures have all been right around or above 17 Celsius. This is significant because Lake Mcintosh, a 650 acres reservoir, reached full pool in the summer of 2013. Lake McIntosh is located immediately adjacent to the airport to the northwest, which is significant in proximity and also the fact that prevailing winds in this region are from the west and northwest. Winds typically are strongest in the fall through spring, which may lead to moderating temperatures locally especially during the cooler months of the year. Regardless, this station would likely show an overall increasing trend in temperature, but it could also be influenced by local changes.

<img src="img/ffc_lakemac.png" width="600">

**Figure 2. Lake Mcintosh proximity to airport.**

### Conclusion

Overall, the Peachtree City climate record shows an increase in temperature. However, this station may be biased post-mid-2010s due to changes in local geography with the introduction of Lake Mcintosh. A noticeable jump in temperature right after the reservoir filled gives reason to believe it may be influencing this site. I think it would be important to gather data from other stations in the area and compare to see if they had a similar jump in temperature around the same time in order to make a full conclusion about temperature trends in the area.



## American White Pelican Migration

### Species and Overview

American White Pelicans are one of the largest birds in North America. They spend their winters along the Gulf Coast, Mexico, Baja California, and California. When the weather warms, they migrate north to their nesting areas which include broad swaths of the Great Basin and the Great Plains, within the northern United States and into Canada (U.S. Army Corps of Engineers, St. Louis District, n.d.). This project displays the geographic distribution of American White Pelican occurrence records using an interactive map in 2024. The visualization uses georeferenced observations to explore spatial patterns across the species' range and examine how its distribution relates to seasonal migration.

### Data Sources

GBIF occurrence records provide georeferenced observations of the species. These records document reported locations rather than representing a complete census of the population. However, GBIF occurrence records are opportunistic observations and may be unevenly distributed. The map illustrates documented occurrences, not continuous migration routes or population abundance. Confirming seasonal migration patterns would require examining observation dates and comparing them with established research on the species.

### Methods

Occurrence records were retrieved from GBIF and processed using Python. Geographic data was prepared and combined with the occurrence records to produce visualization. The resulting map displays observations in their geographic context alongside ecoregion boundaries.

### Interactive Map

<embed type="text/html" src="img/pelicans6.html" width="600" height="600">

*American White Pelican occurrence records alongside ecoregion boundaries to provide geographic and ecological context*

### Key Observations

**Migration patterns and Geographic Distribution:**

- Winter (December–February): Observations of American White Pelicans are highly concentrated around the Gulf of Mexico, into Central America, around the Gulf of California, and have a notable presence in Cuba. Of these four regions, American White Pelicans are most concentrated around the Gulf of Mexico and the northern half of the Gulf of California. 

- Spring migration (March–April): Beginning in March, the highest values move to the northward to the lower Mississippi Valley and into the interior Great Basin. Come April, the highest concentrations have moved into the upper Mississippi Valley, spread further north in the Great Basin, and also have a notable presence in the Central Rockies and southern plains of Canada. 

- Nesting season (May–September): Observations become clearly concentrated in the northern Great Plains, Great Basin, and the interior Rockies from Colorado up to the Canadian border, as well as interior British Columbia. American White Pelicans also have a presence around the Great Lakes during this time, however more insignificant. In September, all of these areas continue to see concentrated observations, but these concentrations become less and have a shift southward as some White Pelicans begin to migrate back to more southerly latitudes. 

- Fall migration (October–November): In October, migration patterns are almost repeated exactly the same as in the spring migration. However, there does appear to be another path taken in the fall migration through the Central Valley in California, where water and food may be more available as compared to the Great Basin route at this time of year. 

**Research Context:** Previous research documented advances in American White Pelican spring migration timing between 2002 and 2011. King et al. (2017) found that spring departure and arrival dates became earlier over the study period, although the observed changes were not explained by winter temperature, precipitation, or vegetation green-up timing. These findings provide useful context for interpreting the seasonal distribution of occurrence records in this project. However, because this visualization represents observations from 2024 rather than tracked individuals across multiple years, it cannot determine whether the earlier migration trend continued or identify the environmental factors influencing migration timing.

**Limitations:** This data only covers 2024, so patterns may differ in other years or from the average trend. Additionally, these observations are observer based and can be biased based on population density and if people share what they see. A noticeable spike in May observations around the Great Lakes, followed by much fewer records in following months, may reflect differences in sampling effort, reporting activity, or actual seasonal distribution. Additional data would be needed to find the cause of this spike.

## References

GBIF.org (26 October 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.ae872n

King, D., Wang, G., Yang, Z. et al. Advances and Environmental Conditions of Spring Migration Phenology of American White Pelicans. Sci Rep 7, 40339 (2017). https://doi.org/10.1038/srep40339

U.S. Army Corps of Engineers, St. Louis District. (n.d.). Pelican migration sheet [PDF]. https://www.mvs.usace.army.mil/Portals/54/docs/recreation/rivers/Birds/Pelican%20Migration%20Sheet.pdf





## Great Smoky Mountains NP Vegetation Health and Response to the 2016 Drought

### Area Overview

Great Smoky Mountains National Park is located in the Southern Appalachian Mountains, where it straddles the Tennessee and North Carolina border approximately 25 miles to the south of Knoxville, Tennessee and 30 miles west of Asheville, North Carolina. The park spans over 800 square miles, or more than 500,000 acres and has elevations ranging from 875 feet to 6,643 feet at the summit of Kuwohi. Precipitation is plentiful within the park, with around 55 inches of annual precipitation at the lower elevations and up to 85 inches each year on the park's highest peaks and favored ridges. 

The diverse range of elevation and high precipitation totals in the continental United States outside of the Olympic Peninsula in Washington create an exceptional environment for biodiversity. The park is home to over 22,700 species, with around 1,000 of those being unique to the area. Due to an extremely moist climate, the park is home to 30 salamander species, the highest concentration in the world. The park has an exceptionally diverse plant community approaching 2,500 unique species, but in general is dominated by spruce-fir, pine-oak, and oak-hickory among others depending on elevation and aspect.

The park is also the most visited national park in the country, peaking at over 14 million visitors in 2021. This is mainly due to the fact the park is located close to major population centers such as Nashville, Charlotte, and Atlanta (Park Statistics).

### Data and Methods

* Study area: I used the boundary of Great Smoky Mountains National Park from the National Park Service's boundaries dataset, which I downloaded as a geodatabase from the NPS Data Store and loaded in Python.

* NDVI data: I used NDVI from MODIS, a sensor on NASA's Terra satellite. The product is MOD13Q1 (version 061), with 250 m pixels that combine 16 days of images into one. I downloaded July images for 2015-2017 using NASA's AppEEARS API. I used July every year so the years can be compared fairly at maximum vegetation extent.

* Change in NDVI: For each pixel, I averaged and compared the July images from 2015 and 2016, as well as 2015 and 2017, then subtracted the before map from the after map. Positive values mean greener vegetation, and negative values mean less green (Figure 2).

### Context

<img src="img/20161129_usdm.png" width="600">

**Figure 1. Drought monitor at the peak of the drought in GSMNP (U.S. Drought Monitor Map).**

As shown in the figure above, Great Smoky Mountains National Park was experiencing D3 and D4 drought conditions during late fall 2016. Regional soil moisture values had fallen to the second lowest level since 1895. Additionally, well above average fall temperatures led to headwater streams going dry, isolating fish and wildlife into pockets (Williams et al.). 

### Results

<embed type="text/html" src="img/gsmnp_dndvi1516.html" width="700" height="400">

**Figure 2. dNDVI from 2015 to 2016.**

The interactive map above shows the difference in NDVI across the park. The drought clearly has an immediate effect on vegetation, with values dropping notably across the park. The decline in vegetation health is much more prevalent in the northern two thirds of the park. 

<embed type="text/html" src="img/gsmnp_dndvi1517.html" width="700" height="400">

**Figure 3. dNDVI from 2015 to 2017.**

The interactive map above shows the difference in NDVI across the park. Come 2017, the majority of the park has rebounded to pre-drought levels of vegetation health. The only exception to this is in the north-central part of the park toward Gatlinburg, where the Chimney Tops 2 fire burned around 11,000 acres in November 2016. There are also isolated areas where vegetation health has failed to recover by July 2017.  

<img src="img/Screenshot%202026-11-24%20195320.png" width="600">

**Figure 4. NDVI values from 2015, 2016, and 2017.**

This table shows the quick recovery of vegetation in the park. Within months of the drought ending, NDVI values were back to where they were pre-drought, even with 11,000 acres in the park being burnt in 2016. 

### Conclusion

The immediate region around Great Smoky Mountains National Park experienced one of its worst droughts on record. The immediate short term impacts were felt especially along waterways and in animal behavior, yet it had minimal long term effects. Canopy health and overall vegetation health were back to pre-drought levels only months later. 

Timing is the main factor that contributed to such a quick recovery in vegetation health. The drought peaked in the fall, when radial and canopy development was done for the year ((Van Kampen et al.). Additionally, the spring and early summer was met with warm temperatures and plentiful rainfall. It has been demonstrated that subsequent-year spring weather accounts for upwards of 50% of ecosystem drought recovery speed. Normal or early warm spring conditions paired with moisture allows deciduous canopies to rebound within a single growing season, whereas delayed springs slow recovery (Li et al. 184). This was a perfect storm of one of the worst droughts in decades having little to no impact on vegetation health within the park.

Given more time, looking into the recovery around the Chimney Tops 2 fire would be a valuable topic. Fires of that size are rare in Appalachia, and would be a great case study in recovery and how to approach fires in the future in the area.

## References

Li, Yang, et al. "Widespread Spring Phenology Effects on Drought Recovery of Northern Hemisphere Ecosystems." Nature Climate Change, vol. 13, 2023, pp. 182-88. https://doi.org/10.1038/s41558-022-01584-2.

"Park Statistics." Great Smoky Mountains National Park, National Park Service, U.S. Department of the Interior, 2 June 2025, www.nps.gov/grsm/learn/management/statistics.htm. Accessed 24 Nov. 2026.

"U.S. Drought Monitor Map, November 29, 2016." U.S. Drought Monitor, National Drought Mitigation Center, University of Nebraska-Lincoln, December 1, 2016, droughtmonitor.unl.edu/Maps/MapArchive.aspx. Accessed 24 Nov. 2026.

Van Kampen, Ruth, et al. "Drought Timing and Species Growth Phenology Determine Intra-Annual Recovery of Tree Height and Diameter Growth." AoB Plants, vol. 14, no. 3, 18 Mar. 2022, article plac012. https://doi.org/10.1093/aobpla/plac012.

Williams, A. Park, et al. "The 2016 Southeastern US Drought: An Extreme Departure from Centennial Wetting and Cooling." Journal of Geophysical Research: Atmospheres, vol. 122, no. 20, 27 Oct. 2017, pp. 10888-905. https://doi.org/10.1002/2017JD027523.



## Temperature Trends in North-Central Georgia and the Impact of a Reservoir Near a Climate Station

### Introduction and Background 

Peachtree City, Georgia, and more specifically Atlanta Regional Airport-Falcon Field, is home to one of the few long term climate stations in the broader North-Central Georgia region. This station is particularly important because it is the official climate station at the regional National Weather Service Office, which is located at Falcon Field.

Through previous analysis, it appears the introduction of a reservoir (Lake Mcintosh) immediately to the north and west of Falcon Field may be influencing readings at the station. At the time of Lake McIntosh reaching full pool in 2013, average temperatures jumped over one degree Celsius and have stayed within that range post-2013. Winds in this region of the country typically come out of the west and northwest, which should lead to air temperatures being moderated to the east and southeast of the lake, which is where the climate station is located. Fall et al. (2011) notes that "the causes of biases are station relocations, changes in instrumentation, changes in observation practices, and evolution of the environment surrounding the station such as land use/cover change. Changes induce artificial trends or discontinuities in long-term temperature time series and can result in erroneous characterization of climate variability. Even if stations are initially placed at pristine locations, the surrounding region can develop over decades and alter the footprint of these measurements." Station bias is not an uncommon thing, but can fly under the radar and this station is certainly worth looking into. This study investigates whether the 2013 filling of Lake McIntosh caused a localized warming bias at Falcon Field relative to surrounding North-Central Georgia stations.

<img src="img/ptc_temp_trend.png" width="400">

**Figure 1. Average annual temperature at Falcon Field.**

As seen in figure 1, there is a steep warming trend of around 0.057 Celsius each year. However, there appears to be a cooler cluster of average temperatures pre-2013 and a warmer cluster post-2013. This indicates potential for an external environmental factor impacting temperature readings, which coincides perfectly with Lake McIntosh reaching full pool. 

### Motivation

Peachtree City is my hometown, and finding this strange trend and jump in average temperature made me want to investigate further. Additionally, I have always loved weather and climate and establishing what is really occurring in this region temperature wise is something I am extremely interested in. The fact that this station is also such an important climate station also adds to the equation in terms of importance, as this climate station is a baseline and finding any bias is important for understanding local impacts of climate change. 

### Data and Methods

I used historical climate data from NOAA's National Centers for Environmental Information (NCEI) through the Climate Data Online (CDO) portal. From 1995-2026, daily average temperature (TAVG) was taken and then averaged over the course of a year to provide an average yearly temperature for all years in the range. A linear regression was then used to estimate the long-term trend in annual temperature. In addition to this, I wanted to investigate the trend in high and low temperatures. Daily high and low temperatures were taken and then averaged into yearly averaged high and low temperatures. 

### Annual Temperature Trends at Other Stations in the Region

<img src="img/newnan_climate.png" width="400">

**Figure 2. Average annual temperature in Newnan. Increasing at 0.0052 C / Year.**

<img src="img/atl_climate.png" width="400">

**Figure 3. Average annual temperature at Hartsfield-Jackson. Increasing at 0.072 C / Year.**

<img src="img/carrollton_climate.png" width="400">

**Figure 4. Average annual temperature in Carrollton. Increasing at 0.029 C / Year.**

<img src="img/athens_climate.png" width="400">

**Figure 5. Average annual temperature in Athens. Increasing at 0.021 C / Year.**

### High and Low Temperature Trends at Falcon Field

<img src="img/ptc_high.png" width="400">

**Figure 6. Average annual high temperature at Falcon Field. Increasing at 0.055 C / Year.**

<img src="img/ptc_low.png" width="400">

**Figure 7. Average annual low temperature at Falcon Field. Increasing at 0.072 C / Year.**

### Results 

After looking at four more climate stations in the immediate region, it is clear that temperatures are increasing across the area. However, these four climate stations in addition to the Peachtree City-Falcon Field station paint a not so simple picture. Three stations, Newnan, Carrollton, and Athens, show a warming trend but one of much less significance as compared to Hartsfield-Jackson or Peachtree City.

Hartsfield-Jackson is the busiest airport in the world in one of the largest metropolises in the United States, and is heavily influenced by the urban heat island effect. The surrounding area and airport have grown significantly over the last several decades which has likely exacerbated the heating trend. Zhou and Shepherd (2010) observe that Atlanta is heavily impacted by the urban heat island effect as one of the nation's fastest growing urban areas, recording a climatological mean UHI magnitude of 1.31 C between Atlanta and suburban Athens (and higher relative to rural areas) over the 1984–2007 period, indicating a warming trend exceeding the regional baseline. It is highly likely this station is exhibiting a warming trend that is above the regional baseline. 

The Falcon Field-Peachtree City station is far more similar to the Carrolloton, Newnan, and Athens stations. The area around Falcon Field has changed minimally in the last couple of decades, and is flanked by wide swaths of forest to the immediate west. All four of these are located in smaller cities that have minimal urban heat island effect. However, the Peachtree City station exhibits a warming trend of twice the rate of the Carrollton and Athens stations. As shown in figure 6 and figure 7, the Peachtree City Station average highs are warming at a significant rate, and the lows at an even higher rate. This aligns with the hypothesis that Lake McIntosh is moderating temperatures at the Peachtree City station. When air temperatures drop in fall and winter, the surface water cools, becomes denser, and sinks. Turnover continuously brings warmer deep water up to the surface (Jacobs et al.). Lakes are constant heat sinks especially in the fall and winter, in addition to being warmer than overnight temperatures the vast majority of the time, which aligns with low temperatures increasing at a greater rate than high temperatures. 

### Interpretation

Considering the geographical similarities to the three stations that the Peachtree City station has, the warming trend it is showing is highly unlikely without some external environmental factor. Average temperatures rise around 2013, right when Lake Mcintosh hits full pool. Prevailing winds from the west and northwest likely advect milder air to the station, especially during the cooler months. A study done in Europe suggests by lakes daily highs reduce by 0.3-0.6 C, while nighttime lows rise by 0.5-1 C, with extremes of up to 10 C warmer on some nights as compared to without the lake (Iakunin et al.). This study lines up well with the temperature change seen in Peachtree City. As seen in figure 6, high temperatures averaged around 23.1 C prior to 2013 and roughly 23.8 C post-2013. Average low temperatures were around 9.8 C prior to 2013, and around 11.1 C post-2013. While these increases do not align exactly with what the study found, in the study low temperatures warmed by roughly double as compared to high temperatures, which is exactly what occurred at this station. There is a high likelihood that Lake McIntosh is impacting the readings at the Peachtree City station, and to a relatively significant degree. 

During this research, one thing that surprised me is that cooler clusters pre-2013 and warmer clusters post-2013 are present at both the Carrollton and Hartsfield-Jackson stations. I assumed these clusters were only evident at the Preachtree city station, so seeing them at other stations is extremely surprising. Hartsfield-Jackson's clusters likely can be explained by the urban heat island, further development, and ever increasing air traffic. However, the Carrollton station is a completely different story and that sudden jump in temperature after 2013 there is interesting. Considering that the Newnan and Athens stations do not have these clusters, it could mean that the Carrollton station also had an environmental factor change around 2013 as well. It is very odd that these clusters are visible though, and it would be worth investigating more stations within the broader region to see if they also see a spike in temperatures around 2013. 


## References

Fall, Souleymane, et al. "Analysis of the Impacts of Station Exposure on the U.S. Historical Climatology Network Temperatures and Temperature Trends." Journal of Geophysical Research: Atmospheres, vol. 116, no. D14, 2011, D14120, https://doi.org/10.1029/2010JD015146.

Jacobs, Adrie F G et al. “Diurnal temperature fluctuations in an artificial small shallow water body.” International journal of biometeorology vol. 52,4 (2008): 271-80. doi:10.1007/s00484-007-0121-8 

Lakunin, Maksim, et al. “Impact of a Large Artificial Lake on Regional Climate: A Typical Meteorological Year Meso-NH Simulation Results.” International Journal of Climatology, vol. 41, no. 12, 2021, pp. 5507–5522. https://doi.org/10.1002/joc.7299. 

National Centers for Environmental Information. Climate Data Online. National Oceanic and Atmospheric Administration, https://www.ncei.noaa.gov/cdo-web/. Accessed 1 Dec. 2026. 

Zhou, Yan, and J. Marshall Shepherd. "Atlanta's Urban Heat Island under Extreme Heat Conditions and Potential Mitigation Strategies." Natural Hazards, vol. 52, no. 3, 2010, pp. 639–668. SpringerLink, doi.org.
