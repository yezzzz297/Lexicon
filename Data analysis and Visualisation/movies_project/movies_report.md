# Movies project

Budgets, ratings and genre groups

## My questions

I chose movies because I wanted to compare money and ratings. My questions are: Do films with bigger budgets earn more worldwide? Do critics and audiences give similar ratings? How do earnings and ratings differ between genre groups?

## The data

The main table has 3,201 rows and 16 columns. One row is one film. The second table puts 12 genres into five groups. The files were provided for the project and the main data comes from the Vega Datasets collection. The money unit is not explained in the CSV or source page, so I use millions of recorded currency units.

## What I cleaned

I kept the original tables and worked on copies. I changed 3,201 text dates into dates. Sixteen dates were after 27 November 2026, the fixed analysis date, so I marked them as missing instead of guessing the correct year. I also changed two unclear MPAA values, Open, to missing, and filled one missing title with Unknown title. There were no exact duplicate rows.

## Missing values and the merge

DVD sales are missing for 2,637 films (82.4%) and running time for 1,992 (62.2%), so I did not use these columns for my questions. I left 880 missing critics’ ratings and 213 missing IMDB ratings empty. A missing rating is not a zero rating. I used only films with both values for each comparison.
The left merge kept all 3,201 films and the same total gross. There were 275 films with no genre match, which I labelled Unknown. I kept 47 zero grosses because I could not tell whether they were real zeros or missing information.

## Typical worldwide gross

For 3,194 films with a gross recorded, the median is 31.17 million and the mean is 85.34 million. The standard deviation is 149.95 million. The middle half is between 8.03 and 97.28 million. There are 315 high outliers using the IQR rule. I kept them because a large value is not always a mistake. I would report the median for a typical film because a few very high grosses pull the mean upwards.

## Finding 1: budget and gross

For 3,193 films with both values, the correlation is 0.666. The scatter plot shows that bigger budgets usually go with higher worldwide gross, but there is a lot of spread. Films with budgets over 50 million have a median gross of 164.53 million (619 films). Films with budgets up to 10 million have a median gross of 6.52 million (1,068 films).

## Finding 2: critics and audiences

There are 2,260 films with both ratings. Their correlation is 0.743, and the chart shows the scores rising together. However, they do not always agree and they use different scales and methods. The 941 films missing at least one score are not included in this comparison.

## Finding 3: genre groups

Action & adventure has the highest median gross among known genre groups: 88.86 million from 730 films. Non-fiction has 2.72 million from 48 films. However, Non-fiction has a higher median IMDB rating: 7.4 from 41 ratings, compared with 6.4 from 678 Action & adventure ratings. The group earning the most is not the group with the highest ratings. The small Non-fiction group makes its result less certain.

## Limits and source

The Vega movies page does not say who originally collected the data, when it was collected, or its dataset licence. I checked it on 27 November 2026. I cannot confirm the currency or whether amounts account for inflation. We do not know which films were left out. Missing values may affect the results. Ratings represent people who chose to give a rating, not everyone who watched a film. Gross is not profit, because not all costs or revenue shares are included.

## Conclusion

Bigger budgets and higher gross are linked in this table, and critics’ and audiences’ ratings often move together. Genre groups differ in both earnings and ratings. These results describe this sample; they do not prove that spending more causes a film to succeed.

## Sources

Vega movies: https://vega.github.io/vega-datasets/datasets/movies/
Repository: https://github.com/vega/vega-datasets
The project brief supplied the genre mapping and dataset choice.
