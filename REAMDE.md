Final takeaways and important figures will be included below for a summary of initial findings. The full data analysis can be seen in the 'enrollment_analysis.ipynb' notebook.

The data are not included in this repo.

# Enrollment Analysis

## Historical Hypothesis

The initial hypothesis was that the effect of the Vietnam War and the draft would be visible in US enrollment data from the data set. College enrollment allowed for deffered enlistment, so the thought was that the war and draft would be followed by a spike in enrolment.

## US Enrollment Findings

The two figures below illustrate university enrollment in the US expressed in both total enrollment numbers and as percentage year to year growth.

![Total Enrollment](figures/total_enrollment_by_year.png)

![Enrollment Growth Rate](figures/enrollment_growth_rate_by_year.png)

* Total enrollment depicts a general trend of growth from year to year.
  * This indicates that examining the rate of growth and identifying deviations there may be a more promising line of analysis.
* Rate of enrollment growth spikes sharply in 1960 (to just shy of 60%), possibly indicating some major event.
* However, the Vietnam War and draft did not begin for another four years.
* Our event does not seem to be observable in the data through this line of analysis.

# GDP <-> Enrollment Relationship

The following figure is a scatterplot depicting the relationship between GDP and Enrollment (calculated as total enrollment by country by year).

![GDP <-> Enrollment](figures/enrollment_vs_gdp.png)

* We can observe a meaningful positive correlation between GDP and Enrollment.
* There is not an obvious mathematical relationship (e.g., linear, exponential, etc.)
* This correlation coefficient is calculated at 0.678.
  * This falls just short of 0.7, which would be considered a strong positive correlation.
* There seem to be some points that collectively make smoother lines
  * Potential avenue for future explotation to see if more concrete relationship emerges when grouped by country