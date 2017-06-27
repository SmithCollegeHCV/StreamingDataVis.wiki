## 06/27
- [ ] Use Tableau to analyze updated data 


## 06/26
The data contained information about cars entering and exiting the park from May 2015 to May 2016. I added three new columns to the dataset using R. `date` represents date acquired from the `timestamp` that has both the date and time. `dayOfWeek` represents which day of the week that date was so that we can see whether people were more concentrated on specific days of the week. `num.of.people.entered` represents the number of people that entered the entrance gate per day. This was done after grouping by IDs and date, so that we do not count more than one ID on the same day. 