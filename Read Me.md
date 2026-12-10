###### **Task 1 – Clean Transaction Records**



1\. Project Overview

The objective of this project is to clean retail transaction records and validate the data quality using Microsoft Excel.



2\. Input Files

* retail-sales-raw.csv
* data-dictionary.xlsx
* validation-template.csv



3\. Tools Used

* Microsoft Excel



4\. Data Cleaning Steps

* Removed 25 exact duplicate records.
* Quarantined 10 records with invalid dates.
* Quarantined 7 records with missing unit prices.
* Standardized category names and removed extra spaces.
* Calculated revenue as Quantity × Unit Price for non-returned transactions.



5\. Final Output

* clean-transaction-records.csv
* Quality Log
* validation-results.csv



Final cleaned dataset contains 483 records.



6\. Validation

Three validation cases were documented:

* Normal input
* Missing or empty input
* Constraint violation



7\. Evidence

* Screenshots of cleaned data, quality log, validation results, and quarantined records are stored in the 04\_Evidence folder.



8\. Limitations

* This project uses synthetic practice transaction data. Invalid-date and missing-price records were kept separately for review.

