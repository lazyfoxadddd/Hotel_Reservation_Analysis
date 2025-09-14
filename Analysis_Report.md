# Hotel Booking Data Analysis Report

---

## 1. Research Questions

**a) What are the variables that affect hotel reservation cancellations?**  
**b) How can we make hotel reservation cancellations less?**  
**c) How will hotels be assisted in making pricing and promotional decisions?**

---

## 2. Hypotheses

- **H1:** Longer lead times, higher ADR (Average Daily Rate), and certain market segments are associated with higher cancellation rates.
- **H2:** Cancellations are more frequent in specific months and for certain countries.
- **H3:** Adjusting pricing and targeted promotions during high-cancellation periods can reduce cancellations and optimize revenue.

---

## 3. Analysis and Findings

### Data Overview
- The dataset contains variables such as hotel type, lead time, arrival date, ADR, market segment, country, and reservation status.
- Data cleaning involved removing missing values and outliers (ADR > 5000).

---

### Key Variables Affecting Cancellations

- **Lead Time:** Higher lead times are correlated with increased cancellations.
- **Market Segment:** Bookings from online travel agents and tour operators show higher cancellation rates.
- **Country:** Certain countries contribute disproportionately to cancellations.
- **Month:** Cancellations peak in specific months, indicating seasonality.
- **ADR:** Higher ADR values are sometimes linked to cancellations, possibly due to price sensitivity.

---

### Cancellation Patterns

- **Hotel Type:** Both city and resort hotels experience cancellations, but rates and ADR trends differ.
- **Monthly Trends:** Cancellations are more frequent in summer months and periods of high demand.
- **Promotional Impact:** Periods with targeted promotions or lower ADRs see reduced cancellations.

---

### Pricing and Promotional Insights

- **ADR Trends:** Average Daily Rate varies by month and cancellation status. Monitoring ADR helps identify optimal pricing windows.
- **Promotions:** Data suggests that targeted promotions during high-cancellation months can retain bookings.

---

## 4. Suggestions

### Reducing Cancellations

- **Flexible Booking Policies:** Offer incentives for non-refundable bookings or flexible cancellation policies.
- **Customer Segmentation:** Target high-risk segments (e.g., OTA bookings) with tailored communication and offers.
- **Seasonal Promotions:** Implement promotions during months with historically high cancellations.

### Pricing and Promotions

- **Dynamic Pricing:** Adjust ADR based on demand, seasonality, and cancellation risk.
- **Data-Driven Decisions:** Use historical data to forecast demand and set optimal prices.
- **Monitor Market Segments:** Focus promotional efforts on segments with lower cancellation rates.

### Operational Improvements

- **Early Engagement:** Communicate with guests soon after booking to confirm intent and reduce cancellations.
- **Country-Specific Strategies:** Develop targeted strategies for countries with high cancellation rates.

---

## 5. Conclusion

Data analysis reveals that lead time, market segment, ADR, country, and month significantly affect hotel reservation cancellations. By leveraging these insights, hotels can implement targeted strategies to reduce cancellations, optimize pricing, and enhance promotional effectiveness, ultimately improving occupancy and revenue.

---

## 6. Visualizations

### Reservation Status Count (Bar Plot)


![Reservation Status Count](images/reservation_status_count.png)

---

### Reservation Status in Different Hotels (Bar Plot)

![Reservation Status in Hotels](images/reservation_status_in_different_hotels.png)

---

### ADR per Month (Bar Plot)

![ADR per Month](images/adr_per_month.png)

---

### Top 10 Countries with Reservation Canceled (Pie Chart)


![Top 10 Countries with Cancellations](images/top_10_countries_with_%20reservation_cancelled.png)

---

### Average Daily Rate Over Time (Line Plot)

![ADR Over Time](images/average_daily_rate_in_city_and_resort_hotel.png)

---

