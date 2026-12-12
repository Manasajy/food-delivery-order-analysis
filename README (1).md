# Food Delivery Order Analysis (Zomato/Swiggy-style)

Tools: Excel (PivotTables, PivotCharts, formulas) | **Data:** simulated orders from Kaggle

![Dashboard](dashboard.png)

## Business question

Where can a food delivery business serve customers better and avoid wasting money? I broke this into smaller questions:

- When do orders peak, and does the kitchen cope with the rush?
- Which restaurants bring the revenue?
- Do customers come back?
- What do discounts cost, and do they go with bigger orders?

## Dataset

- Source: Kaggle, `order_history_kaggle_data.csv` (https://www.kaggle.com/datasets/sujalsuthar/food-delivery-order-history-data)
- Size 21,321 orders from 1 Sep 2024 to 31 Jan 2025, across 6 imaginary restaurants
- Important: the data is **simulated**, so these are practice findings, not real company results
- Key columns: restaurant, city, order time, items, bill subtotal, four discount columns, total, rating, cancellation reason, kitchen prep time (KPT), rider wait time, customer ID

## Approach

1. Understood the data: one row = one order; checked column types and what each column records.
2. Checked quality:
   - Found blanks in kitchen prep time (294) and rider wait time (167); kept them blank so averages stay correct.
   - Checked minimum and maximum values for odd numbers.
   - Found that 3 columns were misaligned after a sort (delivered orders showed cancellation reasons), rebuilt the sheet from a fresh copy, and confirmed the fix with a PivotTable cross-check.
3. Cleaned only what the questions needed:
   - Converted the date and time text into real date and time columns, then added hour, weekday and month.
   - Grouped the messy discount labels into flat off, percentage off, buy 1 get 1 and no discount.
   - Added a total discount per order by summing the four discount columns, and cross-checked it against bill + packaging - total.
4. Analysed with PivotTables** and built an Excel dashboard of PivotCharts.

## Key findings

1. Dinner rush: 7 to 9 PM brings about 36% of all orders (peak hour: 8 PM, 2,912 orders). Saturday (3,923 orders) is about 79% busier than Monday (2,196). Monthly orders are steady (4,011 to 4,491).
2. The kitchen copes at peak: average kitchen prep time is 17.3 minutes overall and 18.4 minutes at 8 PM. Riders wait less at peak (4.0 minutes) than at 2 PM (5.2).
3. Customers rarely come back: 66% of 11,608 customers ordered only once. The top 5 customers bring under 1% of revenue, so growth depends on the many, not a few big customers.
4. Two restaurants carry the business: Aura Pizzas (about 10.8M) and Swaad (about 3.5M) bring about 98% of revenue. The other four restaurants share only 441 orders.
5. Discounts cost about 13% of bill value (about 100 per order), almost all from the two restaurant discount columns. Flat-offer orders had about 20% larger bills than no-discount orders in both Aura Pizzas and Swaad.
6. Cancellations are rare: 186 orders (0.9%) carry a cancellation reason. About half were on the platform or restaurant side (97) and about half by customers (89).

## Recommendations

- Add riders and kitchen staff for 7 to 9 PM and weekends; run offers on Mondays and in quiet hours.
- Target one-time customers with a second-order offer.
- Reduce dependence on two restaurants by growing or reviewing the small ones.
- Track discount cost per order, and test flat offers in some areas before concluding they raise order size.

## Limitations

- Simulated data, so findings show the method and not real business results.
- No profit or cost data, so bill size is compared and not profit.
- No total delivery time column, so delivery speed is measured through kitchen prep and rider wait only.
- The flat-offer finding is a link, not proof of cause.
- The cost of buy 1 get 1 offers is not recorded in the data.
- The four small restaurants have too few orders to compare fairly.

