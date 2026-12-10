# AtliQ Grands: Hotel Revenue Analysis Dashboard

**Link:-https://drive.google.com/file/d/1DYNgwhEho1mV3-idx9i3OEdn5jGZyd9Z/view?usp=drive\_link**

An interactive Power BI dashboard that analyses hotel booking performance for **AtliQ Grands**, a fictional hotel chain with luxury and business properties across major Indian cities. The goal is to help management understand where revenue comes from and where the business is losing ground to competitors.

> AtliQ Grands is a fictional company from the Codebasics Resume Project Challenge, used here for practice and portfolio purposes.

\---

## Business Problem

AtliQ Grands has been losing market share and revenue to competitors. Management wants data-driven answers to questions such as:

* Which cities, properties and room categories generate the most revenue?
* How do occupancy, ADR and RevPAR change week by week?
* Which booking platforms perform best?
* How do weekdays compare with weekends?
* Which properties have high cancellation rates or low guest ratings?

\---

## Key Metrics

|Metric|Meaning|
|-|-|
|**Revenue**|Total revenue earned from bookings|
|**Occupancy %**|Share of available room nights that were booked|
|**RevPAR**|Revenue per available room|
|**ADR**|Average daily rate|
|**DSRN**|Daily sellable room nights|
|**DBRN**|Daily booked room nights|
|**DURN**|Daily utilised room nights|
|**Realisation %**|Share of bookings that were checked out (not cancelled or no-show)|
|**Cancellation %**|Share of bookings cancelled|
|**Avg Rating**|Average guest rating|

\---

## What the Dashboard Shows

* **KPI cards:** revenue, RevPAR, DSRN, occupancy %, ADR and realisation %, with change indicators
* **Revenue split by category:** Luxury vs Business
* **Weekly trends:** total revenue by week and room category, plus RevPAR, ADR and occupancy % by week
* **Weekday vs weekend analysis:** RevPAR, occupancy %, ADR and realisation %
* **Booking platform analysis:** realisation % and ADR across platforms (logtrip, journey, direct online, direct offline, makemytrip, tripster and others)
* **Property-wise table:** revenue, RevPAR, occupancy, ADR, cancellation % and average rating for each property and city
* **Filters:** city, room type, month and week number

\---

## Key Observations

* Luxury rooms contribute about **61.5%** of revenue, with Business rooms contributing about **38.5%** (in the filtered view).
* Weekends show higher RevPAR and occupancy than weekdays (in the filtered view).
* Weekly revenue drops sharply in the final weeks for both categories.
* Some properties have noticeably lower average ratings than others, which points to a quality issue worth investigating.

*(Add or adjust observations to match the filters you used.)*

\---

## Tools Used

* **Power BI Desktop** for data modelling, DAX measures and dashboard design
* *(Add Excel, SQL or Python here if you used them for data preparation)*

\---

## Repository Structure

```
AtliQ-Grands-Dashboard/
├── AtliQ\_Grands.pbix       # Power BI project file
├── images/                 # Dashboard screenshots
│   ├── atliq1.png
│   └── atliq2.png
└── README.md
```

\---

## How to Use

1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop** (free to download from Microsoft).
3. Use the city, room type, month and week filters to explore the data.

\---

## Author

**Sahebaj Siddique**
Aspiring Data Analyst

[LinkedIn](https://www.linkedin.com/in/sahebaj-siddique-82b26b363)

