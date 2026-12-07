# Hotel Bookings – Exploratory Data Analysis (EDA)

## 1. Project Overview

This project focuses on analysing hotel booking data to understand booking patterns, customer behaviour, hotel performance, and data quality.

The objective is to explore the dataset, identify trends and unusual values, and generate meaningful business insights that can help support hotel management decisions.

## 2. Dataset Information

- **Dataset:** Hotel Bookings Dataset
- **Total Records:** 4,200 bookings
- **Total Columns:** 39
- **Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Google Colab

## 3. Data Cleaning and Quality Assessment

The dataset was inspected and analysed for missing values, duplicate records, invalid dates, and unusual financial values.

### Duplicate Records
- Total bookings: 4,200
- Unique booking IDs: 4,200
- Duplicate booking IDs: 0

### Missing Values

Missing values were identified in the following columns:

- Check-out date: 16
- Nightly rate: 50
- Discount percentage: 11
- Guest country: 147
- Agent ID: 1,101
- Corrected check-in date: 529
- Corrected booking-created date: 819
- Corrected check-out date: 669

Missing values were reviewed rather than automatically replaced.

### Date Quality Assessment

The date-cleaning process identified:

- Booking-created dates: 3,381 identified; 819 unresolved
- Check-in dates: 3,671 identified; 529 unresolved
- Check-out dates: 3,531 identified; 669 unresolved
- Invalid booking timelines: 0
- Invalid stay timelines: 0

Dates that could not be uniquely identified were left unresolved rather than guessed.

### Negative Financial Values

The analysis identified:

- Negative nightly rates: 25 records (0.60%)
- Negative booking revenue: 8 records (0.19%)

These values were retained for further investigation because their cause could not be confirmed.

## 4. Exploratory Data Analysis

### 4.1 Bookings by Booking Status

| Booking Status | Bookings |
|---|---:|
| Confirmed | 1,725 |
| Checked Out | 1,461 |
| Cancelled | 781 |
| No Show | 233 |

**Insight:** Confirmed bookings represent the largest category, accounting for approximately 41.07% of all bookings. Cancelled bookings account for approximately 18.60%.

### 4.2 Bookings by Booking Channel

The analysis compared bookings across corporate, online travel agency, walk-in, direct, travel agent, and unknown channels.

**Insight:** Corporate is the leading booking channel. Online travel agencies, walk-ins, and direct bookings also contribute substantially to total booking volume. Unknown booking channels represent a small share of the dataset.

### 4.3 Bookings by Hotel Type

| Hotel Type | Bookings |
|---|---:|
| Boutique Hotel | 1,061 |
| Airport Hotel | 1,059 |
| Resort Hotel | 1,048 |
| City Hotel | 1,032 |

**Insight:** Booking distribution is relatively balanced across all four hotel categories, with each contributing approximately 25% of total bookings.

### 4.4 Bookings by Room Type

| Room Type | Bookings |
|---|---:|
| Deluxe | 897 |
| Standard | 833 |
| Family | 832 |
| Executive | 805 |
| Suite | 800 |
| Unknown | 33 |

**Insight:** Deluxe rooms recorded the highest booking volume, with 897 bookings (21.36%). Standard and Family rooms showed almost identical demand, with 833 and 832 bookings respectively. Executive and Suite rooms also had comparable booking volumes. Only 33 bookings (0.79%) had an unknown room type.

The results indicate relatively balanced demand across the five identified room categories, with Deluxe rooms leading the group.

### 4.5 Revenue Analysis by Hotel Type and Currency

Revenue was analysed separately for INR, EUR, and USD to avoid combining different currencies.

**EUR Analysis**
- Boutique Hotels recorded the highest total revenue of approximately €15.95 million.
- Boutique Hotels also recorded the highest average revenue per booking of €159,509.46.
- City Hotels recorded the lowest average revenue per booking of €119,718.16.

**INR Analysis**
- Resort Hotels recorded the highest total revenue of approximately ₹121.59 million.
- Resort Hotels also had the highest average revenue per booking of ₹152,561.97.
- Airport Hotels recorded the lowest average revenue per booking of ₹112,778.45.

**USD Analysis**
- Boutique Hotels recorded the highest total revenue of approximately $27.98 million.
- Boutique Hotels also recorded the highest average revenue per booking of $165,549.56.
- Airport Hotels recorded the lowest average revenue per booking of $111,987.08.

**Key Insight:** Boutique Hotels performed strongly in EUR and USD, while Resort Hotels led in INR. Revenue performance varies across hotel types and currencies.

**Data Quality Note:** Negative booking revenue values were retained during analysis and should be investigated further. Recorded booking revenue should not automatically be interpreted as collected payment.

### 4.6 Booking Cancellation Analysis

The cancellation analysis examined overall booking cancellations and cancellation rates across different booking channels.

**Overall Cancellation Summary**

- Total bookings: 4,200
- Cancelled bookings: 781
- Overall cancellation rate: 18.60%

**Cancellation Rate by Booking Channel**

| Booking Channel | Total Bookings | Cancelled Bookings | Cancellation Rate |
|---|---:|---:|---:|
| Travel Agent | 762 | 161 | 21.13% |
| Walk-in | 849 | 157 | 18.49% |
| Corporate | 888 | 163 | 18.36% |
| Online Travel Agency | 850 | 155 | 18.24% |
| Direct | 826 | 141 | 17.07% |
| Unknown | 25 | 4 | 16.00% |

**Key Insights**

- Travel Agent bookings recorded the highest cancellation rate at 21.13%.
- Walk-in bookings had the second-highest cancellation rate at 18.49%.
- Direct bookings recorded the lowest cancellation rate among identified channels at 17.07%.
- Corporate bookings had the highest booking volume, with 888 bookings and 163 cancellations.
- The Unknown channel had a small sample size of 25 bookings, so its cancellation rate should be interpreted cautiously.

**Business Recommendation:** Hotel management could investigate the higher cancellation rate associated with Travel Agent bookings by reviewing booking policies, lead times, and cancellation patterns.

Further analysis is required to establish the reasons behind cancellations.

### 4.7 Cancellation Rate by Hotel Type

Cancellation rates were analysed across the four hotel categories to identify differences in booking cancellations.

| Hotel Type | Total Bookings | Cancelled Bookings | Cancellation Rate |
|---|---:|---:|---:|
| Airport Hotel | 1,059 | 203 | 19.17% |
| City Hotel | 1,032 | 195 | 18.90% |
| Boutique Hotel | 1,061 | 200 | 18.85% |
| Resort Hotel | 1,048 | 183 | 17.46% |

**Key Insights:**
- Airport Hotels recorded the highest cancellation rate at 19.17%.
- Resort Hotels recorded the lowest cancellation rate at 17.46%.
- City and Boutique Hotels showed similar cancellation patterns.
- The difference between the highest and lowest cancellation rates was 1.71 percentage points.

**Business Observation:** Cancellation rates are relatively consistent across hotel categories. Airport Hotels may warrant further investigation to understand the factors contributing to their slightly higher cancellation rate.

## 5. Key Findings

- The dataset contains 4,200 unique bookings.
- No duplicate booking IDs were identified.
- Confirmed bookings represent the largest booking-status category.
- Corporate bookings are the leading booking channel.
- Booking volume is evenly distributed across hotel types.
- A small percentage of records contain negative financial values.
- Some date values could not be uniquely identified and were retained as unresolved.
- The dataset contains INR, USD, and EUR currencies.

## 6. Conclusion

The exploratory data analysis provided an initial understanding of hotel booking patterns and data quality.

The findings highlight booking-status distribution, booking-channel performance, and demand across hotel categories. Data quality issues, including missing dates and negative financial values, were documented for further investigation.

The next stages of the project will focus on SQL-based analysis and developing an interactive Power BI dashboard to present hotel booking and revenue insights.

## 7. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub
