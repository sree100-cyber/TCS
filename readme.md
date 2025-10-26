#  Retail Data Preprocessing & Visualization 

##  Project Overview
This project is part of **Apex FDP – AI Assignment Week 1**.  
It focuses on **data preprocessing** and **visualization** using a retail transaction dataset.

A retail chain wants to analyze customer purchase behavior, understand city-wise sales, and improve decision-making through clean, structured data insights.

---

## 📂 Dataset
**File:** `Retail_Transactions_2000.csv`  
Each row represents a transaction.

### Columns:
- `TransactionID` – Unique transaction ID  
- `CustomerID` – Unique customer ID  
- `Gender` – Male/Female/Other  
- `Age` – Age of customer  
- `City` – City where purchase occurred  
- `ProductCategory` – Product type (Electronics, Fashion, etc.)  
- `Quantity` – Units purchased  
- `Price` – Price per unit (₹)  
- `TotalAmount` – Quantity × Price  
- `PurchaseDate` – Date of purchase  
- `PaymentMode` – Cash, Card, UPI, Wallet  

---

##  Part A: Data Preprocessing

### Tasks Performed:
1. **Data Inspection**
   - Loaded dataset using `pandas`
   - Checked for missing values, duplicates, and structure

2. **Handling Missing Data**
   - Replaced missing `Age` with median
   - Replaced missing `City` with most frequent city
   - Dropped rows with missing `TransactionID` or `ProductCategory`

3. **Data Cleaning**
   - Removed duplicate rows  
   - Standardized categorical values (e.g., `m`, `MALE` → `Male`)  
   - Removed invalid (negative/zero) `Quantity` or `Price`

4. **Feature Engineering**
   - Derived `TotalAmount` = `Quantity × Price`  
   - Extracted `Month` and `DayOfWeek` from `PurchaseDate`  
   - Created `AgeGroup` (18–25, 26–40, 41–60, 60+)

5. **Final Verification**
   - Ensured no missing or invalid data  
   - Saved cleaned dataset as `Retail_Cleaned.csv`

---

##  Part B: Data Visualization

### Insights Visualized:
| Category | Visualization | Description |
|-----------|----------------|--------------|
| Customer Demographics | Histogram, Pie Charts | Age & Gender distribution, Top 10 cities |
| Sales Insights | Bar & Line Charts | Sales by product category and month |
| Payment Analysis | Pie Chart | Mode of payment usage |
| Advanced Insights | Bar & Heatmap | Avg spend by age group, city revenue, product vs payment mode |

All plots were created using **Matplotlib** and **Seaborn**.

---

##  How to Run

### install Requirements
```bash
pip install pandas matplotlib seaborn