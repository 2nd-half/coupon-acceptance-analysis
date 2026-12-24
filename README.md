# Will the Customer Accept the Coupon?

This analysis looks at which drivers accept a coupon sent to their phone while driving, and under what conditions. The coupons are for bars, coffee houses, takeaway, and restaurants.

**Notebook:** [prompt.ipynb](prompt.ipynb)

## Data

The data comes from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/603/in+vehicle+coupon+recommendation). It is a survey run on Amazon Mechanical Turk. Each respondent was shown a driving scenario and asked whether they would accept the coupon. The scenarios vary destination, time, weather, passenger, coupon type, and expiration. The data also records the driver's age, income, occupation, and how often they visit bars, coffee houses, and restaurants. In the target column `Y`, 1 means the driver would accept the coupon.

**Cleaning:**
- Dropped the `car` column, which is missing in 99% of rows.
- Filled the few missing values in the five visit-frequency columns with the most common answer.
- Removed 74 duplicate rows, leaving 12,610 observations.

## Overall

56.8% of all coupons were accepted. Acceptance varies by coupon type: coupons for cheap restaurants and takeaway are accepted most often, and bar coupons least often.

![Coupons by type](images/coupon_types.png)

## Bar coupons

41.0% of bar coupons were accepted.

| Group | Acceptance | Everyone else |
|---|---|---|
| Goes to a bar more than 3 times a month | 76.9% | 37.1% |
| Goes to a bar more than once a month and is over 25 | 69.5% | 33.5% |
| Goes to a bar more than once a month, no kids in the car, not in farming/fishing/forestry | 71.3% | 29.5% |
| Goes to a bar more than once a month and is under 30 | 72.2% | n/a |
| Eats at cheap restaurants more than 4 times a month and earns under $50K | 45.4% | n/a |

**Takeaway:** how often a driver already goes to bars is the strongest predictor. Next comes who is in the car: adult passengers or no passengers rather than kids. Income and cheap-restaurant habits matter much less.

## Coffee House coupons

49.9% of Coffee House coupons were accepted (n = 3,989).

![Acceptance by coffee house visits](images/coffee_by_visits.png)

- **Habit:** drivers who never visit coffee houses accepted only 18.9%. Drivers who visit at least once a month accepted 65–69%.
- **Time of day:** acceptance was highest at 10AM (64%) and 2PM (55%), and lower at 7AM, 6PM, and 10PM (41–45%).
- **Passengers:** drivers with friends (60%) or a partner (57%) accepted more often than drivers alone (44%).
- **Trip:** acceptance was 58% with no urgent destination, 45% when heading to work, and 36% when heading home. A 1-day expiration was accepted more often than a 2-hour one (58% vs. 43%).
- **Age:** drivers under 21 accepted most often (70%) and drivers 50+ least often (42%).

![Acceptance by time and passenger](images/coffee_by_time_passenger.png)

When the factors are combined, regular coffee drinkers at 10AM or 2PM with no urgent destination accepted **77%** of the time, or **81%** with a 1-day coupon. Everyone else accepted 43%.

## Recommendations

- Send coupons to people who already visit that kind of venue. Past behavior predicts acceptance better than demographics.
- Send coffee coupons mid-morning or early afternoon, when the driver isn't commuting.
- Use longer expiration windows (1 day) rather than 2 hours.
- Don't send bar coupons when kids are in the car.

## Next steps

- Fit a classification model, such as logistic regression or a decision tree, to estimate how much each factor contributes on its own.
- Repeat the analysis for the takeaway and restaurant coupons.
- Test whether the differences found here are statistically significant.
