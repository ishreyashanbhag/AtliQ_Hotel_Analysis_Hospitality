# AtliQ Hospitality Analysis | Power BI

An interactive Power BI dashboard analysing revenue, occupancy and booking performance for AtliQ Hotels across four Indian cities (Mumbai, Bangalore, Hyderabad, Delhi). It tracks RevPAR, ADR, occupancy and realization, and shows where revenue is gained or lost by property, room class and day type.


## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Dashboard Preview](#dashboard-preview)
4. [Dataset](#dataset)
5. [Data Model](#data-model)
6. [KPIs and Definitions](#kpis-and-definitions)
7. [Tools and Skills](#tools-and-skills)
8. [Key Insights](#key-insights)
9. [Recommendations](#recommendations)
10. [Assumptions and Data Quality](#assumptions-and-data-quality)
11. [Author and Contact](#author-and-contact)

## Project Overview

The dashboard answers these questions for hotel management:

- How much revenue are we earning, and how much is lost to cancellations and no-shows?
- How do RevPAR, ADR and occupancy move week over week and month over month?
- Which cities, properties and room classes drive revenue?
- How do weekdays and weekends compare on a per-room basis?

Data covers **May to July 2022** , for **properties** in **4 cities**.

## Business Problem

AtliQ Grands, a luxury and business hotel chain, faces rising competition and falling revenue and market share. Without an in-house analytics team, management asked for a dashboard to understand where revenue is earned and lost and which levers (pricing, occupancy, cancellations, property quality) to act on.

This project builds that dashboard and turns it into recommendations. 

## Dashboard Preview
![Home_Page](Home_Page.png)
![Performance Analysis](Performance_Analysis.png)
![Revenue_Analysis](Revenue_Analysis.png)
![Booking_Analysis](Booking_Analysis.png)

| Page | What it shows |
|---|---|
| Performance Analysis | Revenue, RevPAR, DSRN, Occupancy %, ADR and Realization % with week-over-week change; revenue by city and category; weekly trend |
| Revenue_Analysis | Realization % and ADR by booking_platform, Revenue by day, property name, weekno, room_class, Revenue generated and realied by booking platform|
| Booking_Analysis| Total successful bookings, cancelled bookings, no show bookings, checkout bookings, cancelled % by month & city, booking trend by week, bookings by property_name and platform |

## Dataset

| Table | Type | Description |
|---|---|---|
| `dim_hotels` | Dimension | Property_id, name, category, city |
| `dim_rooms` | Dimension | Room_id and room_class |
| `dim_date` | Dimension | Date, month, week number, day type,wn |
| `fact_aggregated_bookings` | Fact | Daily capacity and successful bookings per property and room category |
| `fact_bookings` | Fact | Booking-level records: dates, platform, ratings, status, revenue generated and realized |


## Data Model

![Data model](data_model.png)

- Star-style model: `fact_bookings` and `fact_aggregated_bookings` connect to `dim_hotels`, `dim_rooms` and `dim_date` through one-to-many, single-direction relationships.
- Measures live in a dedicated **Measures Table**.


## KPIs and Definitions

| KPI | Definition |
|---|---|
| **Revenue** | Total revenue|
| **DSRN** | Daily Sellable Room Nights: room capacity available per day |
| **DBRN** | Daily Booked Room Nights: bookings per day |
| **DURN** | Daily Utilized Room Nights: bookings that were actually used (checked out) |
| **Occupancy %** | Total Successful Booking / Total Capacity |
| **ADR** | Average Daily Rate |
| **RevPAR** | Revenue per Available Room |
| **WoW change** | Week over Week Change |

## Tools and Skills

- **Power BI:** dashboard design, custom theme, tooltips, slicers
- **DAX:** measures for RevPAR, ADR, occupancy, realization and week-over-week change
- **Power Query:** cleaning, type fixes, merges
- **Data modelling:** star schema, relationships, date table
- **Excel / CSV:** source data

## Key Insights

1. **Mumbai leads revenue** with about 0.2bn (around 39%); Delhi is lowest at about 0.29bn (around 17%).
2. **Luxury properties earn 61.6%** of revenue and Business properties 38.4%.
3. **Weekends outperform weekdays per available room:** RevPAR is about 7,972 on weekends vs 7,101 on weekdays, and occupancy is 62.6% vs 56.0%. ADR is almost identical (about 12.7K), so the weekend advantage comes from occupancy, not price. 
4. **About 30% of booked room nights are lost** (Realization is 70.15%), so cancellations and no-shows are a major revenue leak.
5. **Occupancy slips from 58.6% (May) to 57.5% (July)** while monthly revenue stays near 0.55-0.58bn.
6. **Average rating is 3.62**, and the properties with the lowest ratings (around 2.3) 

## Recommendations

1. **Cut the cancellation leak:** introduce deposits, tighter cancellation windows or confirmation reminders to lift Realization above 70%.
2. **Lift weekday occupancy** (about 56%) with corporate and business-travel packages, since weekday demand is the weaker side per room.
3. **Investigate Delhi** and low-rated properties for service quality, pricing and marketing gaps.
4. **Protect ADR:** weekend demand holds at the same rate, so grow occupancy through packages rather than discounts.


## Assumptions and Data Quality

- Date range is limited to 3 months, so conclusions are about this period only.
- Partial weeks at the start and end of the range can distort weekly trends. 


## Author and Contact

- Email: [shreyashanbhag2401@gmail.com]
- LinkedIn: [www.linkedin.com/in/shreya-shanbhag7b7902284]
