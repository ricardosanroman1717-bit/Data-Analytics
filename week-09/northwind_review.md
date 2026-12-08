# Northwind database review — Week 9 Lab 2.A

Sources: MySQL information_schema export (result.csv), Week 9 Lab Workbook pp. 12–15, and NorthwindTablesAndColumns.xlsx. Row counts are from the lab workbook, not independently measured in the export. Column examples are illustrative; no row-level data was exported. Proposed formats, keep/drop choices and calculations are planning recommendations.

## Table overview

| Table | One row represents | Workbook row count | Primary key | Parent tables |
|---|---|---:|---|---|
| Categories | one product category | 8 | CategoryID | None |
| Customers | one customer company | 93 | CustomerID | None |
| Employees | one employee | 9 | EmployeeID | employees |
| EmployeeTerritories | one employee–territory assignment | 49 | EmployeeID, TerritoryID | employees, territories |
| Order Details | one product line within an order | 2155 | OrderID, ProductID | orders, products |
| Orders | one customer order | 830 | OrderID | customers, employees, shippers |
| Products | one product | 77 | ProductID | categories, suppliers |
| Region | one sales region | 4 | RegionID | None |
| Shippers | one shipping company | 3 | ShipperID | None |
| Suppliers | one supplier company | 29 | SupplierID | None |
| Territories | one sales territory | 53 | TerritoryID | region |

The ratios are consistent with the expected grain: 2,155 order lines for 830 orders (about 2.6 lines per order), and 830 orders for 93 customers (about 8.9 orders per customer). EmployeeTerritories connects employees and territories; multiple assignments may exist for either. The workbook lists CustomerCustomerDemo and CustomerDemographics as empty; confirm both counts in MySQL before dropping them. They are excluded from this analysis plan. Views returned by the metadata query are also outside the lab scope.

## Column-by-column review

### Categories

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| CategoryID | Category identifier; e.g. numeric ID | Yes | No | Keep — CategoryID | int; Whole number; do not summarize | Distinct count of categories | Required relationship key. |
| CategoryName | Product category label; e.g. Beverages | No | No | Keep — Category | varchar; Text | Revenue by category | Useful for grouping or filtering. |
| Description | Long category description; free text | No | No | Drop | mediumtext; Not imported | None | Not needed for reporting at the intended granularity. |
| Picture | Category image; binary data | No | No | Drop | longblob; Not imported | None | Not needed for reporting at the intended granularity. |

### Customers

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| CustomerID | Customer identifier; e.g. customer code | Yes | No | Keep — CustomerID | varchar; Text; preserve leading zeros | Distinct customer count | Required relationship key. |
| CompanyName | Company name; business name | No | No | Keep — Customer Company | varchar; Text | Count by company | Useful for grouping or filtering. |
| ContactName | Contact person name; person name | No | No | Drop | varchar; Not imported | None | Exclude ancillary contact information; company is the analysis entity. |
| ContactTitle | Contact person job title; e.g. Sales Manager | No | No | Drop | varchar; Not imported | None | Exclude ancillary contact information; company is the analysis entity. |
| Address | Street address; street and number | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| City | City name; e.g. London | No | No | Keep — Customer City | varchar; Text | Revenue by city | Useful for grouping or filtering. Nullable in MySQL. |
| Region | State or region name; region code or name | No | No | Keep — Customer Region | varchar; Text | Revenue by region | Useful for grouping or filtering. Nullable in MySQL. |
| PostalCode | Postal or ZIP code; text code, may start with zero | No | No | Keep — Customer Postal Code | varchar; Text; preserve leading zeros | Revenue by postal code | Useful for grouping or filtering. Nullable in MySQL. |
| Country | Country name; e.g. UK | No | No | Keep — Customer Country | varchar; Text | Revenue by country | Useful for grouping or filtering. Nullable in MySQL. |
| Phone | Contact telephone number; phone string | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| Fax | Fax number; fax string | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |

### Employees

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| EmployeeID | Employee identifier; numeric ID | Yes | No | Keep — EmployeeID | int; Whole number; do not summarize | Distinct employee count | Required relationship key. Actual schema also has Salary, absent from course template; see review. |
| LastName | Employee surname; person name | No | No | Keep — Last Name | varchar; Text | Combine with First Name | Useful for grouping or filtering. |
| FirstName | Employee given name; person name | No | No | Keep — First Name | varchar; Text | Combine with Last Name | Useful for grouping or filtering. |
| Title | Employee job title; e.g. Sales Representative | No | No | Keep — Employee Title | varchar; Text | Employee count by title | Useful for grouping or filtering. Nullable in MySQL. |
| TitleOfCourtesy | Courtesy title; e.g. Ms. | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| BirthDate | Employee birth date; calendar date | No | No | Keep — Birth Date | datetime; Date (short date) | Age as of reporting date | Useful for grouping or filtering. Nullable in MySQL. |
| HireDate | Employee start date; calendar date | No | No | Keep — Hire Date | datetime; Date (short date) | Tenure as of reporting date | Useful for grouping or filtering. Nullable in MySQL. |
| Address | Street address; street and number | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| City | City name; e.g. London | No | No | Keep — Employee City | varchar; Text | Revenue by city | Useful for grouping or filtering. Nullable in MySQL. |
| Region | State or region name; region code or name | No | No | Keep — Employee Region | varchar; Text | Revenue by region | Useful for grouping or filtering. Nullable in MySQL. |
| PostalCode | Postal or ZIP code; text code, may start with zero | No | No | Keep — Employee Postal Code | varchar; Text; preserve leading zeros | Revenue by postal code | Useful for grouping or filtering. Nullable in MySQL. |
| Country | Country name; e.g. UK | No | No | Keep — Employee Country | varchar; Text | Revenue by country | Useful for grouping or filtering. Nullable in MySQL. |
| HomePhone | Employee home telephone; phone string | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| Extension | Telephone extension; extension code | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| Photo | Employee photograph; binary data | No | No | Drop | longblob; Not imported | None | Not needed for reporting at the intended granularity. |
| Notes | Long employee biography or notes; free text | No | No | Drop | mediumtext; Not imported | None | Not needed for reporting at the intended granularity. |
| ReportsTo | Manager employee identifier; employee ID or null | No | Yes | Keep — Manager EmployeeID | int; Whole number; do not summarize | Count direct reports | Self-reference to employees; use for hierarchy analysis if needed. References employees.EmployeeID. Nullable in MySQL. |
| PhotoPath | Path to employee photo; file path or URL | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |

**Schema difference:** The MySQL export also includes Employees.Salary (decimal, not a key, nullable: YES). It represents employee compensation. Exclude from this sales-focused model unless compensation analysis is explicitly required; if included, use currency with restricted access and calculate average salary only at employee grain. The instructor template has no Salary row.

### EmployeeTerritories

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| EmployeeID | Employee identifier; numeric ID | Yes | Yes | Keep — EmployeeID | int; Whole number; do not summarize | Distinct employee count | Required relationship key. References employees.EmployeeID. |
| TerritoryID | Territory identifier; text code | Yes | Yes | Keep — TerritoryID | varchar; Text; preserve leading zeros | Distinct territory count | Required relationship key. References territories.TerritoryID. |

### Order Details

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| OrderID | Order identifier; numeric ID | Yes | Yes | Keep — OrderID | int; Whole number; do not summarize | Distinct order count | Required relationship key. References orders.OrderID. |
| ProductID | Product identifier; numeric ID | Yes | Yes | Keep — ProductID | int; Whole number; do not summarize | Distinct product count | Required relationship key. References products.ProductID. |
| UnitPrice | Price per unit; monetary amount | No | No | Keep — Sale Unit Price | decimal; Currency, 2 decimals | Gross Sales = Unit Price × Quantity; net sales after discount | Do not sum unit prices; use quantity-weighted calculations where needed. |
| Quantity | Units ordered on an order line; whole number | No | No | Keep — Quantity | smallint; Whole number; thousands separator | Sum of quantity | Useful numeric input; choose aggregation at correct grain. |
| Discount | Order-line discount rate; fraction such as 0.10 | No | No | Keep — Discount Percent | decimal; Percentage, 1–2 decimals | Discount Amount = Unit Price × Quantity × Discount | Do not sum rates; verify fraction scale before formatting. |

### Orders

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| OrderID | Order identifier; numeric ID | Yes | No | Keep — OrderID | int; Whole number; do not summarize | Distinct order count | Required relationship key. |
| CustomerID | Customer identifier; e.g. customer code | No | Yes | Keep — CustomerID | varchar; Text; preserve leading zeros | Distinct customer count | Required relationship key. References customers.CustomerID. Nullable in MySQL. |
| EmployeeID | Employee identifier; numeric ID | No | Yes | Keep — EmployeeID | int; Whole number; do not summarize | Distinct employee count | Required relationship key. References employees.EmployeeID. Nullable in MySQL. |
| OrderDate | Date order was placed; calendar date | No | No | Keep — Order Date | datetime; Date (short date) | Orders by month | Useful for grouping or filtering. Nullable in MySQL. |
| RequiredDate | Requested delivery date; calendar date | No | No | Keep — Required Date | datetime; Date (short date) | Compare with Shipped Date | Useful for grouping or filtering. Nullable in MySQL. |
| ShippedDate | Date order shipped; calendar date or null | No | No | Keep — Shipped Date | datetime; Date (short date) | Days to ship; on-time shipping proxy | Null can indicate not yet shipped; do not replace with zero. |
| ShipVia | Shipping company identifier; shipper ID | No | Yes | Keep — ShipperID | int; Whole number; do not summarize | Orders by shipper | Required relationship key. References shippers.ShipperID. Nullable in MySQL. |
| Freight | Order shipping charge; monetary amount | No | No | Keep — Freight Amount | decimal; Currency, 2 decimals | Sum of freight at order grain | Aggregate once per order; avoid duplicate freight after joining order lines. Nullable in MySQL. |
| ShipName | Shipment recipient name; recipient or company | No | No | Keep — Ship Name | varchar; Text | Count orders by recipient | Keep recipient label for shipment reporting; may overlap customer company. Nullable in MySQL. |
| ShipAddress | Shipment street address; street and number | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| ShipCity | Destination city; city name | No | No | Keep — Ship City | varchar; Text | Orders by destination city | Useful for grouping or filtering. Nullable in MySQL. |
| ShipRegion | Destination state or region; region name | No | No | Keep — Ship Region | varchar; Text | Orders by destination region | Useful for grouping or filtering. Nullable in MySQL. |
| ShipPostalCode | Destination postal code; text postal code | No | No | Keep — Ship Postal Code | varchar; Text; preserve leading zeros | Orders by destination postal code | Useful for grouping or filtering. Nullable in MySQL. |
| ShipCountry | Destination country; country name | No | No | Keep — Ship Country | varchar; Text | Orders by destination country | Useful for grouping or filtering. Nullable in MySQL. |

### Products

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| ProductID | Product identifier; numeric ID | Yes | No | Keep — ProductID | int; Whole number; do not summarize | Distinct product count | Required relationship key. |
| ProductName | Product label; product name | No | No | Keep — Product | varchar; Text | Revenue by product | Useful for grouping or filtering. |
| SupplierID | Supplier identifier; numeric ID | No | Yes | Keep — SupplierID | int; Whole number; do not summarize | Distinct supplier count | Required relationship key. References suppliers.SupplierID. Nullable in MySQL. |
| CategoryID | Category identifier; e.g. numeric ID | No | Yes | Keep — CategoryID | int; Whole number; do not summarize | Distinct count of categories | Required relationship key. References categories.CategoryID. Nullable in MySQL. |
| QuantityPerUnit | Packaging description; e.g. 10 boxes | No | No | Keep — Quantity Per Unit | varchar; Text | Group products by packaging | Useful for grouping or filtering. Nullable in MySQL. |
| UnitPrice | Price per unit; monetary amount | No | No | Keep — Product Unit Price | decimal; Currency, 2 decimals | Average list price; stock value | Do not sum unit prices; use quantity-weighted calculations where needed. Nullable in MySQL. |
| UnitsInStock | Inventory units currently in stock; whole number | No | No | Keep — Units In Stock | smallint; Whole number; thousands separator | Sum stock; inventory value | Useful numeric input; choose aggregation at correct grain. Nullable in MySQL. |
| UnitsOnOrder | Inventory units already on order; whole number | No | No | Keep — Units On Order | smallint; Whole number; thousands separator | Sum units on order | Useful numeric input; choose aggregation at correct grain. Nullable in MySQL. |
| ReorderLevel | Product replenishment threshold; whole number | No | No | Keep — Reorder Level | smallint; Whole number; do not summarize | Count products below reorder level | Threshold per product; do not sum by default. Nullable in MySQL. |
| Discontinued | Product discontinued flag; 0 or 1 | No | No | Keep — Discontinued | tinyint; True/False (0/1) | Count discontinued products | Verify 0/1 values before converting to Boolean. |

### Region

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| RegionID | Sales region identifier; numeric ID | Yes | No | Keep — RegionID | int; Whole number; do not summarize | Distinct region count | Required relationship key. |
| RegionDescription | Sales region label; region name | No | No | Keep — Sales Region | varchar; Text | Count territories by region | Useful for grouping or filtering. |

### Shippers

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| ShipperID | Shipping company identifier; numeric ID | Yes | No | Keep — ShipperID | int; Whole number; do not summarize | Distinct shipper count | Required relationship key. |
| CompanyName | Company name; business name | No | No | Keep — Shipper Company | varchar; Text | Count by company | Useful for grouping or filtering. |
| Phone | Contact telephone number; phone string | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |

### Suppliers

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| SupplierID | Supplier identifier; numeric ID | Yes | No | Keep — SupplierID | int; Whole number; do not summarize | Distinct supplier count | Required relationship key. |
| CompanyName | Company name; business name | No | No | Keep — Supplier Company | varchar; Text | Count by company | Useful for grouping or filtering. |
| ContactName | Contact person name; person name | No | No | Drop | varchar; Not imported | None | Exclude ancillary contact information; company is the analysis entity. |
| ContactTitle | Contact person job title; e.g. Sales Manager | No | No | Drop | varchar; Not imported | None | Exclude ancillary contact information; company is the analysis entity. |
| Address | Street address; street and number | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| City | City name; e.g. London | No | No | Keep — Supplier City | varchar; Text | Revenue by city | Useful for grouping or filtering. Nullable in MySQL. |
| Region | State or region name; region code or name | No | No | Keep — Supplier Region | varchar; Text | Revenue by region | Useful for grouping or filtering. Nullable in MySQL. |
| PostalCode | Postal or ZIP code; text code, may start with zero | No | No | Keep — Supplier Postal Code | varchar; Text; preserve leading zeros | Revenue by postal code | Useful for grouping or filtering. Nullable in MySQL. |
| Country | Country name; e.g. UK | No | No | Keep — Supplier Country | varchar; Text | Revenue by country | Useful for grouping or filtering. Nullable in MySQL. |
| Phone | Contact telephone number; phone string | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| Fax | Fax number; fax string | No | No | Drop | varchar; Not imported | None | Not needed for reporting at the intended granularity. |
| HomePage | Supplier website or homepage; URL or free text | No | No | Drop | mediumtext; Not imported | None | Not needed for reporting at the intended granularity. |

### Territories

| Column | Meaning / example | PK | FK | Keep? / proposed name | MySQL type / proposed format | Possible calculation | Notes |
|---|---|---|---|---|---|---|---|
| TerritoryID | Territory identifier; text code | Yes | No | Keep — TerritoryID | varchar; Text; preserve leading zeros | Distinct territory count | Required relationship key. |
| TerritoryDescription | Sales territory label; territory name | No | No | Keep — Territory | varchar; Text | Employee count by territory | Useful for grouping or filtering. |
| RegionID | Sales region identifier; numeric ID | No | Yes | Keep — RegionID | int; Whole number; do not summarize | Distinct region count | Required relationship key. References region.RegionID. |

## Modeling considerations

Use Orders and Order Details at their own grain; avoid repeating order-level freight when summarizing detail rows. Join order lines to products and orders through their keys. Keep descriptive lookup fields for grouping and hide technical keys in report view when appropriate. Confirm discount scale and missing dates before calculations. EmployeeTerritories is a bridge and should be handled carefully to avoid counting the same sales multiple times.
