# Indian Digital Scam Intelligence Dashboard

## Project Overview

This project analyzes digital transaction data related to online scam and fraud activity in India. The objective was to identify fraud patterns, measure financial impact, understand customer risk segments, and provide actionable recommendations for fraud prevention.

An interactive Power BI dashboard was developed to help stakeholders monitor scam trends, detect high-risk fraud categories, and evaluate regional and customer-level risk factors.

---

## Business Objectives

The project focused on answering the following business questions:

- What types of online scams occur most frequently?
- Which fraud categories cause the highest average financial loss?
- Which cities report the highest transaction fraud activity?
- Which customer age groups are most affected?
- How have fraud incidents changed over time?
- What preventive actions can reduce financial risk?

---

## Dataset

**Source:** Inclusive Indian Online Scam Dataset

The dataset contains simulated digital transaction records representing scam and fraud scenarios across India.

### Dataset Fields

- Transaction ID
- Customer ID
- Merchant ID
- Transaction Amount
- Transaction Time
- Fraud Flag
- Card Type
- Location
- Purchase Category
- Customer Age
- Fraud Type

The dataset contains approximately 7,900+ transaction records.

---

## Tools Used

- Python
- Pandas
- NumPy
- Power BI

---

## Data Preparation

The raw dataset was cleaned and transformed in Python before being used in Power BI.

### Key Preparation Steps

- Converted transaction timestamps into datetime format
- Standardized text categories and labels
- Handled missing values in amount, age, and categorical columns
- Created fraud flag logic using fraud type mapping
- Generated month field for trend analysis
- Created customer age groups for segmentation
- Removed inconsistent and duplicate records where necessary

---

## Dashboard Features

### KPI Cards

- Total Transactions
- Fraud Cases
- Fraud Rate %
- Average Transaction Amount

### Visualizations

- Fraud Cases by Type
- Average Amount by Fraud Type
- Top 10 Cities by Transactions
- Fraud by Age Group
- Monthly Fraud Trend

### Filters

- Fraud Type
- Location
- Card Type

---

## Key Insights

### Fraud Distribution

- Phishing was the most frequent fraud category.
- Identity Theft, Scam, Malware, and Payment Card Fraud also showed significant occurrence.

### Financial Severity

- Identity Theft recorded the highest average transaction amount.
- Certain fraud types were lower in frequency but higher in severity.

### Regional Trends

- Hyderabad, Pune, and Surat reported the highest transaction volumes in the dataset.

### Customer Segments

- Age groups 36–45 and 55+ showed higher fraud exposure compared to younger segments.

### Time Trends

- Fraud activity varied across months, indicating periods of elevated scam activity.

---

## Business Recommendations

### Fraud Prevention

- Strengthen verification controls for high-value fraud categories such as Identity Theft.
- Implement transaction alerts for suspicious patterns.

### Customer Awareness

- Run phishing and scam awareness campaigns for vulnerable age groups.
- Educate users on safe digital payment practices.

### Regional Monitoring

- Increase fraud monitoring in high-volume cities.
- Deploy city-specific fraud response strategies.

### Payment Security

- Improve card transaction authentication and anomaly detection systems.

---

## Dashboard Preview

![Dashboard Preview](dashboard.png)
