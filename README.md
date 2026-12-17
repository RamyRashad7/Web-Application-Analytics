# Web Application Analytics Dashboard

An interactive Power BI project built to explore web application usage, user engagement, acquisition channels, subscriptions, revenue, product feature usage, and customer support.

## Project Overview

This project analyzes a cleaned web application dataset and presents the findings through a three-page Power BI report. It is designed to help explore how users access and engage with the application, which channels bring users to the platform, how subscription plans and revenue are distributed, and what product or support issues appear in the data.

## Dashboard Pages

The Power BI report contains three pages:

1. **Overview** – A high-level view of the application data and key performance indicators.
2. **Acquisition & Engagement** – Exploration of acquisition sources and user engagement, including sessions and pages viewed.
3. **Product & Support** – Analysis of feature usage, issue types, and support-related information.

## Dataset

The cleaned Excel dataset is included in the `Dataset/` folder.

| Dataset detail | Value |
|---|---:|
| Records | 15,000 |
| Columns | 26 |
| Unique users | 4,414 |
| Countries represented | 10 |
| Date range | January 1, 2024 – November 28, 2026 |

The dataset includes fields related to:

- User and date information
- Country and region
- Acquisition source and device
- Subscription plan and account status
- Revenue and plan price
- Sessions, pages viewed, and feature usage
- Issue type and support channel
- Browser and application version

## Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualization
- **Microsoft Excel** – Dataset storage and preparation

## Repository Structure

```text
Web-Application-Analytics/
│
├── Dataset/
│   └── cleaned_dataset.xlsx
│
├── PowerBI/
│   └── WebApp_Analytics.pbix
│
├── Screenshots/
│   └── (Dashboard screenshots will be added here)
│
├── README.md
└── .gitignore
```

## How to View the Dashboard

1. Download `PowerBI/WebApp_Analytics.pbix` from this repository.
2. Open the file using Microsoft Power BI Desktop.
3. Use the report pages and available filters to explore the data.

## How to Use the Dataset

The cleaned dataset is available at `Dataset/cleaned_dataset.xlsx`. You can open it with Microsoft Excel or connect to it from Power BI for further exploration.

## Notes

- The repository contains the cleaned dataset used for the report.
- The `.pbix` file is the interactive Power BI report.
- Please make sure the dataset does not contain private, confidential, or personally identifiable information before sharing this repository publicly.

## Author

**Ramy Rashad**

