# ☕ Starbucks Beverage Nutritional Insights — Power BI Dashboard

![Dashboard Preview](Screenshot%202026-12-02%20163434.png)

## 📌 Project Overview
An interactive **Business Intelligence & Data Visualization** dashboard built in **Microsoft Power BI** to analyze the nutritional profile of **242 Starbucks beverages**. The dashboard uncovers trends across calories, sugar, caffeine, and protein content across different beverage categories and milk/size preparation styles.

---

## 🎯 Key Business & Analytical Insights
- **Menu Coverage:** Analyzed **242** distinct Starbucks beverage items across 9 categories.
- **Nutritional Averages:**
  - **Average Sugar:** `33 g`
  - **Average Calories:** `193.87 kcal`
  - **Average Caffeine:** `89.52 mg`
- **Highest Calorie & Caffeine Drivers:**
  - *Classic Espresso Drinks* and *Tazo® Tea Drinks* account for the largest share of menu offerings.
  - *Coffee* leads all categories in average caffeine intensity, followed by *Shaken Iced Beverages* and *Classic Espresso Drinks*.
  - *Whole Milk* and *Venti Nonfat Milk* preparations show the highest combined sugar and calorie levels.

---

## 🛠️ Tools & Techniques Used
- **Microsoft Power BI Desktop** — Interactive report design, custom branding, and visual storytelling.
- **Power Query Editor** — Data cleaning, whitespace trimming, resolving type mismatches (`Total Fat (g)` formatting fixes and handling `'Varies'` text entries in `Caffeine (mg)` as `null`), and schema validation.
- **DAX (Data Analysis Expressions)** — Custom measures for `Total Beverages`, `Avg Sugar`, `Avg Calories`, and `Avg Caffeine`.
- **Interactive Slicers** — Dynamic filtering by **Protein (g)** range slider and **Beverage Preparation** dropdown.

---

## 📂 Repository Structure
```text
├── Starbucks_Beverage_Insights_Dashboard.pbix   # Complete Power BI Desktop report & data model
├── starbucks_drinkMenu_expanded.csv             # Cleaned Starbucks nutritional dataset (242 records)
├── Screenshot 2026-12-02 163434.png           # High-resolution dashboard preview
└── README.md                                    # Project documentation



🚀 How to View & Interact
Download Starbucks_Beverage_Insights_Dashboard.pbix from this repository.

Open the file using Microsoft Power BI Desktop (free download from Microsoft).

Use the Protein (g) slider and Beverage_prep dropdown at the top to dynamically filter all KPIs and visuals.

👤 Author
M. Abubakar Ul Hassan

GitHub: @Bakar-24
