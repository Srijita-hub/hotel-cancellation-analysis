# Hotel Cancellation Analysis (Google Sheets)

An analysis of 119,208 hotel bookings to find out who cancels, how much booking value is at risk, and what the hotels could do about it.

**[Open the live Google Sheet](PASTE-YOUR-LINK-HERE)**

![Dashboard](dashboard.png)

## The question

A company runs one city hotel and one resort hotel. Management wants to know:

1. Which bookings are most likely to be cancelled?
2. How much booking value is at risk?
3. What should the hotels try first?

## Key findings

| Finding | Evidence |
|---|---|
| Online travel agents are the main priority | 36.8% cancelled, 61% of the value at risk |
| Earlier bookings are cancelled more often | 9.6% within 7 days, rising to 57.0% at 181+ days |
| Non-refundable bookings distort the results | 12% of bookings but 33% of cancellations |

Overall, 37.1% of bookings were cancelled, putting 16.7 million in booking value at risk.

### The result that changed my conclusion

Group bookings first looked like the riskiest segment, with 61.1% cancelled. But 99.4% of non-refundable bookings were cancelled, which is unusual, so I repeated the analysis without them:

| | All bookings | Without non-refundable |
|---|---|---|
| Groups | 61.1% | 28.1% |
| Online travel agents | 36.8% | 36.7% |
| Booked 181+ days ahead | 57.0% | 38.4% |

Online travel agents became the highest-risk segment, and the link with early booking remained.

## Recommendations

1. Test reminder and reconfirmation messages for online agent bookings made more than 30 days ahead (8.5 million at risk).
2. Test offers that encourage direct booking, where 15.4% are cancelled.
3. Check how non-refundable bookings are recorded before changing the deposit policy.

## Data cleaning

The raw file had 119,390 rows and 32 columns.

| Problem | Rows | Action |
|---|---|---|
| Identical rows | 31,994 | Kept, and tested the results without them |
| Missing values in `children` | 4 | Replaced with 0 |
| Missing values in `country` | 488 | Labelled as unknown |
| Missing values in `agent` | 16,340 | Labelled as none |
| Bookings with zero guests | 180 | Removed |
| Negative price | 1 | Removed |
| Price of 5,400 (extreme outlier) | 1 | Removed |

I also removed 14 columns that were not needed and added 7: total guests, arrival date, arrival month, nights, booking value, lost value and lead-time band.

## Limitations

- Without identical rows, the cancellation rate is 27.5%. There is no booking ID to confirm whether they are errors or real group bookings.
- Value at risk is not confirmed lost revenue, because some rooms may have been resold.
- The data covers two hotels from July 2015 to August 2017 and shows links, not causes.

## Tools and skills

Google Sheets: data cleaning, pivot tables, `SUMIFS`, `ARRAYFORMULA`, `MAP`/`LAMBDA`, dropdown-driven dashboard, charts.

## Data source

[Hotel Booking Demand on Kaggle](https://www.kaggle.com/jessemostipak/hotel-booking-demand)
