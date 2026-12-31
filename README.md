Cafe Sales Data Cleaning Using Microsoft Excel

📌 Project Overview

This project focuses on cleaning and preparing a Cafe Sales dataset using Microsoft Excel. The objective was to handle missing values, address formula errors, and improve data consistency and readability.

🛠️ Tools Used

- Microsoft Excel
- CSV Files

📂 Dataset Information

The dataset contains 10,000 transaction records and 8 columns:

- Transaction ID
- Item
- Quantity
- Price Per Unit
- Total Spent
- Payment Method
- Location
- Transaction Date

🧹 Data Cleaning Process

The following operations were performed:

1. Missing Values: Replaced blank categorical values with "UNKNOWN" and missing numerical values in Quantity, Price Per Unit, and Total Spent with "NULL".
2. Error Handling: Used "IFERROR()" to handle formula errors.
3. Conditional Logic: Used "IF()" to handle values based on specified conditions.
4. Find & Replace: Replaced selected blank or unwanted values.
5. Formatting: Used AutoFit Column Width and removed unnecessary cell formatting to improve readability.

📊 Excel Functions and Features

Function / Feature| Purpose
IF()| Conditional logic
IFERROR()| Error handling
Find & Replace| Value replacement
AutoFit Column Width| Adjust column widths
Clear Formats| Remove unnecessary formatting

📁 Repository Structure

Cafe-Sales-Data-Cleaning/
│
├── Dataset/
│   ├── Uncleaned_Cafe_Sales.csv
│   └── Cleaned_Cafe_Sales.csv
│
├── Screenshots/
│
└── README.md

⚠️ Note

"UNKNOWN" represents unavailable categorical information, while "NULL" represents missing numerical information. The word "NULL" was entered as text and should be handled appropriately before numerical analysis.

🎓 Key Learnings

- Practical data cleaning using Excel.
- Handling missing values and formula errors.
- Using Excel functions and built-in features.
- Preparing datasets for further analysis.

🚀 Outcome

Prepared a cleaned Cafe Sales dataset using Microsoft Excel, improving its consistency and readability for future data analysis.


Project: Cafe Sales Data Cleaning
Tool: Microsoft Excel
Category: Data Cleaning
