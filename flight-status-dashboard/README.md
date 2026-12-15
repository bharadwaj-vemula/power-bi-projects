# ✈️ Airlines Status Dashboard | Power BI

> An interactive Power BI dashboard that turns **1.9 million  flight records** into clear answers about delays, cancellations, and airline and airport performance.

![Flight Status Dashboard](dashboard.png)

📥 **[Download the Power BI report (.pbix)](https://drive.google.com/drive/folders/1dVSr5c9mHcvJEKpbJtVykAoWU3DIEFdN?usp=sharing)**  ·  📊 **[Dataset on Kaggle](https://www.kaggle.com/datasets/usdot/flight-delays)**

---

## 🎯 Problem Statement

Flight delays and cancellations cost airlines money and cost passengers time. But the raw data is hard to use: **1.9M+ rows** across four separate tables (flights, airlines, airports, cancellation codes), with no quick way to see where the problems are.

Leaders and analysts need answers to questions like:

1. How reliable are US flights overall? What share are on time, delayed, or cancelled?
2. Which **airlines** have the worst delay rates?
3. Which **airports** handle the most traffic, and where is the pressure?
4. **Why** do flights get cancelled: weather, the airline, or the air traffic system?
5. How do flights, delays, and cancellations **trend over time**?

## ✅ Solution

I built a single-page Power BI dashboard that answers these questions at a glance. It connects the four tables in a star-schema data model, calculates the KPIs with DAX, and presents everything in a dark-themed layout with KPI cards, sparklines, and ranked charts.

| Business question | How the dashboard answers it |
|---|---|
| How reliable are flights overall? | KPI cards and a status bar: **58.0% on-time, 40.6% delayed, 1.5% cancelled** |
| Which airlines are worst? | Ranked bar chart of **delay rate by airline** |
| Which airports are busiest? | Ranked bar chart of **flights by origin airport** (top 10) |
| Why are flights cancelled? | Donut chart of **cancellation reasons** |
| What are the trends? | Sparklines on each KPI card and a monthly cancellation bar chart |

---

## 💡 Key Insights

- **1.9M flights analyzed**: 58.0% on time, 40.6% delayed, and 1.5% cancelled (about 28.6K flights).
- **Atlanta and Chicago are the busiest airports**, with roughly 347K and 286K flights, followed by Dallas-Fort Worth, Denver, and Los Angeles.
- **United (53.5%), Southwest (51.4%), and Spirit (49.2%) have the highest delay rates**.
- **Hawaiian (24.2%) and Alaska (24.5%) are the most punctual airlines**, with delay rates less than half those of the worst performers.
- **Weather is the leading cause of cancellations**, ahead of airline/carrier issues and the National Air System. Security-related cancellations are almost negligible.

> 💼 **Business takeaway:** Delay performance varies by more than 2x between airlines, so carrier choice matters for passengers. Weather drives most cancellations, which suggests contingency planning for seasonal weather would have the biggest impact.

---

## 🛠️ Tools & Skills Demonstrated

| Area | Details |
|---|---|
| **Power BI Desktop** | Report design, KPI cards, sparklines, bar and donut charts |
| **Power Query** | Data cleaning and shaping of a 1.9M-row table |
| **Data modeling** | Star schema: one fact table with three lookup tables |
| **DAX** | Measures for total flights, delay %, cancellation %, and on-time % |
| **Visual design** | Dark theme, consistent color coding, and a clean single-page layout |

## 🗂️ Dataset

Source: [2015 Flight Delays and Cancellations](https://www.kaggle.com/datasets/usdot/flight-delays) (U.S. Department of Transportation, via Kaggle)

| Table | Description |
|---|---|
| `flights` | About 1.9M flight records: date, airline, origin and destination, delays, cancellation status |
| `airlines` | 14 airlines, with IATA code and full name |
| `airports` | Airport names and locations |
| `cancellation_codes` | Reason codes: Airline/Carrier, Weather, National Air System, Security |

The full `flights.csv` is about 246 MB, which is too large for GitHub. Download it from the Kaggle link above. The small lookup tables are included in this folder.

## 🔗 Data Model

```
airlines ──────────┐
                   │ AIRLINE (IATA code)
airports ──────── flights ──────── cancellation_codes
      ORIGIN_AIRPORT     CANCELLATION_REASON
```

<!-- Optional: add a screenshot of Power BI Model view -->
<!-- ![Data Model](../data-model.png) -->

## 🧮 Key DAX Measures

> Replace these with the exact measures from your report (Data pane → click a measure → copy the formula).

```DAX
Total Flights = COUNTROWS(flights)

Cancelled Flights = CALCULATE(COUNTROWS(flights), flights[CANCELLED] = 1)

Cancellation % = DIVIDE([Cancelled Flights], [Total Flights])

Delayed Flights = CALCULATE(COUNTROWS(flights), flights[ARRIVAL_DELAY] > 0)

Delay % = DIVIDE([Delayed Flights], [Total Flights])

On-Time % = 1 - [Delay %] - [Cancellation %]
```

---

## ▶️ How to Open the Report

1. Download `Flight_Status_Dashboard.pbix` using the link at the top.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Open the file. The data is already loaded inside it, so no extra setup is needed.

## 🚀 What I Learned / Next Steps

- Modeling a large fact table with several lookup tables for fast, accurate filtering
- Designing a dashboard around business questions rather than just charts
- **Next:** add slicers for month and airline, a route-level delay map, and a delay-cause breakdown (weather, late aircraft, air system, security)

## 👤 Author

**Bharadwaj Vemula**
[LinkedIn](https://linkedin.com/in/bharadwajvemula) · [GitHub](https://github.com/bharadwaj-vemula)
