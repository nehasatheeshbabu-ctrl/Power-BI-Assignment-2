# Power BI Data Analysis Assignment

This repository contains the Power BI Desktop report (`.pbix`) and supporting documentation for a five-part data ingestion, cleaning, visualization, calculated column, and DAX modeling assignment.

## Data Sources

* **`ListOfOrders`** (from `Amazingcart.xlsx`): Order records including `Order ID`, `Country`, and related order attributes.
* **`Customer_Data`** (from `Customer_Data.xlsx`): Customer order records including `Order ID`, `Order Date`, `Quantity`, `Unit Price`, and `Total Price`.
* **`Employee_Layoffs`** (from `Employee_Layoffs.xlsx`): Layoff records including `Location` and `Total_Laid_Off`.

## Data Cleaning & Preparation

* Cleaned `Customer_Data` in Power Query by resolving data type conversion errors (including removing non-numeric `"Quantity"` text labels) so numeric fields evaluate cleanly in calculations and visuals.

## Report Visuals

* **Page 1 — Clustered Column Chart:** Displays `Count of Order ID` by `Country` using `ListOfOrders`, sorted in descending order to highlight countries with the highest order placements.
* **Page 2 — Line Chart:** Displays `Count of Order ID` by `Order Date` using `Customer_Data` to show orders received over time.
* **Page 3 — Pie Chart:** Displays `Sum of Total_Laid_Off` by `Location` using `Employee_Layoffs` with percentage labels to highlight locations with the highest layoffs.

## Calculated Column & DAX Measures (`Customer Data`)

### Calculated Column

* **`Calculated Total`**: Created on `Customer Data` to calculate/replicate order total values without errors.

### DAX Measures

* **`Total Quantity`**: `SUM('Customer Data'[Quantity])`
* **`Total Rows`**: `COUNTROWS('Customer Data')`
* **`Valid Order IDs`**: `COUNTA('Customer Data'[Order ID])`
* **`Blank Order Dates`**: `COUNTBLANK('Customer Data'[Order Date])`
* **`Min Quantity`**: `MIN('Customer Data'[Quantity])`
* **`Max Quantity`**: `MAX('Customer Data'[Quantity])`
* **`Average Quantity`**: `AVERAGE('Customer Data'[Quantity])`

## How to View the Report

1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Browse **Page 1**, **Page 2**, and **Page 3** in **Report view**, or inspect the calculated column and DAX measures under **Customer Data** in **Data view** / the **Data** pane.
4.
