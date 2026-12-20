# car-sales-excel-dashboard
# 🚗 Car Sales Analytics Dashboard (Excel)

An interactive **Microsoft Excel** data analysis project built with **Pivot Tables**, **Pivot Charts**, **Slicers**, and a **Timeline** to monitor car sales performance, pricing, inventory volume, and dealer activity[cite: 1].

![Car Sales Analytics Dashboard][<img width="1637" height="612" alt="image" src="https://github.com/user-attachments/assets/ff39f2f6-bc17-4c5f-8f45-893af9c31075" />](https://github.com/ahmedmokhtar001/Excel_data-analysis-/blob/main/excel%20cars%20dashboard.png)


---

## 🎯 Project Overview
This project consolidates car sales data into an executive `dashboard` sheet so stakeholders can quickly track revenue, unit volume, pricing trends, and segment breakdowns while dynamically filtering by company, vehicle ID, and time period[cite: 1].

---

## 📌 Key KPIs (Snapshot)
* **Total Sales:** €83,778,661[cite: 1]
* **Sold Cars Volume:** 23,906 units *(formatted with `€` in the current sheet; see polish notes below)*[cite: 1]
* **Average Price:** €28,090.25[cite: 1]
* **Average Annual Metric:** €830,840.29[cite: 1]

---

## 📊 Dashboard Components & Visuals
* **Company Prices:** Column chart comparing total price value across manufacturers (e.g., Chevrolet, Dodge, Mitsubishi, Chrysler)[cite: 1].
* **Cars by Company (`no.company cars`):** Horizontal bar chart ranking vehicle counts by brand[cite: 1].
* **Body Count:** Doughnut chart showing distribution across vehicle body types[cite: 1].
* **Trend Over Months:** Line chart tracking monthly sales trajectory (May–Aug in the current view)[cite: 1].
* **Transmission Split:** Breakdown of transmission categories[cite: 1].
* **Models & Dealers:** Charts highlighting model-level volume and top-performing dealers (e.g., Star Enterprises Inc, Progressive, Race Car Help)[cite: 1].
* **Interactive Controls:** Slicers for **Company** and **Car_id**, plus a **Date** timeline for month-level filtering[cite: 1].

---

## 🛠️ Tools & Techniques Used
* **Microsoft Excel:** Pivot Tables, Pivot Charts, Slicers, Timeline, and custom number formatting[cite: 1].
* **Data Summarization:** Aggregations including sums and counts (e.g., `Sum of Price ($)` and `Count of Car_id`)[cite: 1].
* **Dashboard Design:** KPI summary cards paired with multi-dimensional visual drill-downs[cite: 1].

---

## 📁 Suggested Repository Structure
```text
car-sales-excel-dashboard/
├── data/
│   └── car_sales_raw.xlsx
├── dashboard/
│   └── car_sales_dashboard.xlsx
├── images/
│   └── excel-cars-dashboard.png
└── README.md
