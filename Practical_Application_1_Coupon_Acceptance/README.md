# Will a Customer Accept the Coupon?

**Practical Application 1: a nontechnical report**

## The short version

Most drivers in the survey (about 57%) said they would accept a coupon, either right away or before it expired. Whether they accepted depended mostly on **what the coupon was for**, **how often the driver already visits that type of business**, **who is in the car**, and **how long the coupon lasts**.

* **Easiest to sell:** carry-out and cheap restaurant coupons (about 74% and 71% accepted).
* **Hardest to sell:** bar coupons (41%) and expensive restaurant coupons (45%).
* **Coffee house coupons** sit near a coin flip (50%), but they split sharply by visit habits.

## What separates accepters from decliners

**1\. Habit is the biggest signal.** Drivers who already go to that type of place accept far more often.

* Bar coupons: drivers who go to a bar more than 3 times a month accept 76% of the time. Drivers who go 3 or fewer times accept 37%. Drivers who never go to bars accept only 19%.
* Coffee house coupons: drivers who never visit a coffee house accept about 18%. Drivers who visit at least once a month accept about 65 to 68%.

**2\. Age and passengers matter for bar coupons.**

* Drivers over 25 who visit bars more than once a month accept 69%, compared with 34% for everyone else.
* Drivers with kids in the car accept bar coupons only about 21% of the time. Drivers with friends accept more often (57%) than drivers alone (41%).

**3\. Context changes the answer.**

* Drivers with no urgent destination accept more often than drivers heading home or to work (63% vs. about 51%).
* A one-day expiration beats a two-hour expiration (63% vs. 50% overall). The gap is large for carry-out, restaurant, and coffee house coupons, and small for bar coupons.

**4\. Income matters less than habit.** Drivers who eat at cheap restaurants often and earn under $50K accept at about 46%. That is below the rate for bar regulars, so visit habits predict acceptance better than income does.

## Recommendations

1. **Target bar coupons** at drivers who visit bars at least monthly and are over 25. Skip drivers who never visit bars.
2. **Hold back bar and coffee house offers when children are in the car.**
3. **Lead broad campaigns with carry-out and cheap restaurant offers.** They have the widest appeal.
4. **Use one-day expiration windows** for restaurant and coffee house coupons. Bar coupons show little difference.
5. **Test before rolling out.** Run a small controlled pilot to confirm that these targeting rules increase real redemptions.
6. **Improve the data next time.** Record a respondent ID and actual redemption results. That would let us check duplicates and compare survey answers to real behavior.

## Limitations

* The survey asked what people *would* do, not what they actually did. Real behavior may differ.
* "Yes" combines people who would act right away with people who would act before the coupon expires.
* Some groups are small. For example, some occupations have fewer than 30 bar-coupon responses, so those rates are rough.
* These are associations. They show what goes together, not what causes acceptance.

## Data notes

* **Source:** UCI Machine Learning Repository driving-coupon survey (Amazon Mechanical Turk). Each row is one driving scenario with one answer.
* **Rows:** 12,684 in the original file; 12,079 after cleaning.
* **Cleaning:** removed the `car` column (99% blank). Removed 605 rows (about 5%) with a blank coupon-frequency answer. Kept 74 exact duplicate rows, since the file has no respondent ID.

## Files


| File                                              | What it is                                               |
| ------------------------------------------------- | -------------------------------------------------------- |
| `Practical_Application_1_Coupon_Acceptance.ipynb` | Jupyter notebook with the analysis, charts, and findings |
| `README.md`                                       | This nontechnical report                                 |
| `data/coupons.csv`                                | The survey data                                          |


To rerun the analysis, open the notebook in Jupyter with `data/coupons.csv` in the `data` folder next to it. It needs pandas, numpy, matplotlib, and seaborn.