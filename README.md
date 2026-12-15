<h1> 📊E-Commerce Funnel Analysis | September – November 2026 </h1>

**Tools: MySQL | Power BI**



---
## **Project Overview**

This project focuses on analyzing the e-commerce conversion funnel to better understand user behavior and identify where potential customers drop off during their shopping journey.
Using a synthetic e-commerce dataset, I analyzed user activity across different funnel stages, from the initial homepage visit to the final purchase. The goal was not only to identify where the biggest drop-offs occur but also to uncover patterns in user behavior and provide actionable, data-driven recommendations to improve conversion performance.



---
## **Business Questions**

The analysis aimed to answer five key business questions:
1.	**Where does the biggest drop-off occur?** Identify the funnel stage with the highest number of users leaving the conversion journey.
2.	**How does funnel performance vary by device?** Compare drop-off rates across different devices to identify potential differences in user experience.
3.	**How much time do users spend at each stage?** Understand how long users take to move through the different stages of the funnel.
4.	**Which acquisition channels generate the most users?** Identify the channels driving the highest volume of traffic.
5.	**What is the ratio of new versus returning users?** Understand the balance between acquiring new customers and retaining existing ones.



---
## **The Business Problem**
The business needed a clearer understanding of how users move through its e-commerce funnel and where potential customers are being lost.
A high volume of website traffic does not necessarily translate into sales. By examining user activity at each stage of the funnel, this analysis aims to identify conversion bottlenecks, highlight areas for improvement, and provide recommendations that could help reduce drop-offs and improve the overall customer journey.



---
## **About the Dataset**
This project uses a synthetic dataset called [ecommerce_funnel_dataset](ecommerce_funnel_dataset.csv), which captures user interactions throughout the e-commerce journey, starting from the homepage visit through to the final purchase.
The dataset covers the period from September 2026 to November 2026 and includes information about user sessions, funnel activities, devices, acquisition channels, and user types.
Before conducting the analysis, the raw dataset was imported into MySQL for data cleaning, standardization, and preparation.



---
## **Skills Demonstrated**
**1. SQL & Data Preparation (MySQL)**
- Cleaned and standardized raw, inconsistent data.
- Prepared the dataset for analysis by handling data quality issues.
- Used SQL queries and aggregations to extract relevant insights.
- Created analysis-ready tables to answer the business questions.
Rather than importing the entire raw dataset directly into Power BI, I used MySQL to handle the data preparation and analysis first. This helped keep the reporting process more structured and efficient.

<details>
  <summary>Click to view the SQL queries</summary>

- [Data Cleaning](sql_query/sql_query_data_cleaning)
- [General Funnel Analysis](sql_query/sql_query_funnel_analysis)
- [Funnel Analysis by Device](sql_query/sql_query_funnel_analysis_by_device)
- [Acquisition Channel Analysis](sql_query/sql_query_acquisition_channel)
- [Average Time on Page](sql_query/sql_query_avg_time)
- [No. of Session Analysis](sql_query/sql_query_no_session)

</details>


**2. Data Visualization (Power BI)**

- Developed an interactive dashboard to present the funnel analysis.
- Used charts and visualizations to highlight conversion rates and drop-off patterns.
- Compared funnel performance across devices and acquisition channels.
- Presented key findings in a clear and easy-to-understand format.

<details>
  <summary>Click to view the PowerBI Dashboard</summary>
  
- [PowerBI Dashboard](PowerBI/FUNNEL_ANALYSIS_DASHBOARD.png)

</details>
  
**3. Business Acumen & Analytical Thinking**
  
Beyond identifying trends and reporting numbers, I focused on understanding what the findings could mean for the business.
The analysis connects data insights to practical recommendations, helping identify opportunities to improve the user experience, reduce friction in the conversion process, and ultimately increase conversions.



---
## **Project Goal**
The ultimate goal of this project is to demonstrate how SQL and Power BI can be used together to transform raw data into meaningful business insights.
It is not just about understanding what happened in the conversion funnel, but also **why it matters and what the business can do about it.**

 
---
## **Question 1: Where Does the Biggest Drop-Off Occur?**
<img width="2086" height="860" alt="FUNNEL_ANALYSIS" src="https://github.com/user-attachments/assets/22b26d9e-b551-4f1c-8ffc-5056af69e871" />


**Key Findings**

The two biggest drop-off points from September to November 2026 were:

**Homepage to Product Page:** 67.82%

**Product Page to Add to Cart:** 28.48%

The highest drop-off occurs before users even reach the product listings. Meanwhile, many users who browse products still do not proceed to add them to their cart.
This suggests potential issues with product discovery, product presentation, and the overall shopping experience.

**Recommendations**

1.	**Improve Product Recommendations** – Use browsing history and search behavior to suggest relevant products based on users' interests.
2.	**Personalize Promotions** – Display non-intrusive promotional pop-ups featuring discounted products that match each user's preferences.
3.	**Standardize Product Listings** – Use high-quality images, consistent backgrounds, clear product titles, concise descriptions, and an easy-to-navigate review section.
4.	**Improve Add to Cart Accessibility** – Introduce a sticky Add to Cart button that remains visible while users browse the product page.


 
---
## **Question 2: How Does Funnel Performance Vary by Device?**
<img width="1661" height="1132" alt="FUNNEL_ANALYSIS_BY_DEVICE" src="https://github.com/user-attachments/assets/85a6a7c0-c1c6-46bb-8f6d-1114e1726eee" />

**Key Findings**

The Mobile App and Desktop Web have relatively similar funnel performance, with an average conversion rate of around **11%**. However, Mobile Web has a significantly lower conversion rate of only **5%**.
This suggests that Mobile Web users may be experiencing difficulties that affect their shopping experience and prevent them from completing their purchases.

**Recommendations**
1.	**Improve the Mobile Web Experience** – Make the interface more user-friendly and consistent with the Mobile App. Ensure that pages are fully optimized, responsive, and load quickly across different devices.
2.	**Encourage App Downloads** – Introduce a non-intrusive banner or pop-up inviting Mobile Web users to download the app for a potentially smoother shopping experience.


 
---
## **Question 3: How Much Time Do Users Spend at Each Stage?**
<img width="2080" height="497" alt="AVG_TIME_SPENT" src="https://github.com/user-attachments/assets/a102d573-bce2-4eb1-80be-3480d14117cf" />

**Key Findings**

On average, users spend **17 minutes and 57 seconds** completing a purchase.
The two stages where users spend the most time are:

**Product Page:** 5 minutes and 9 seconds

**Add to Cart:** 7 minutes and 38 seconds

The time spent on these stages may indicate that users are taking longer to evaluate products and review their cart before proceeding to checkout. This could also contribute to drop-offs along the funnel.

**Recommendations**

1.	**Simplify Product Listings** – Keep product titles and descriptions clear and concise. Make sure the Add to Cart button is always visible and accessible to reduce unnecessary browsing time.
2.	**Introduce Product Recommendations** – Display relevant product suggestions on the product page or after users add an item to their cart.
3.	**Implement Cross-Selling** – Recommend complementary products based on items already in the cart. For example, when a customer adds a keyboard, suggest a compatible mouse that they might also be interested in purchasing.



---
## **Question 4: Which Acquisition Channels Generate the Most Users?**
<img width="2016" height="681" alt="NO_OF_SESSIONS_BY_ACQUISITION" src="https://github.com/user-attachments/assets/625bab1f-7de5-4beb-8d54-2a1843d0d883" />

**Key Findings**

The top two acquisition channels are **Paid Social (Instagram/TikTok) and Google Search (CPC).**

•	**Paid Social**: Generated 29.51% of total sessions and a 25.09% conversion rate.

•	**Google Search (CPC)**: Generated 25.83% of total sessions and a 27.05% conversion rate.

Meanwhile, the two lowest-contributing channels are:

•	**Influencer Affiliate**: 6.81% of total sessions and an 8.72% conversion rate.

•	**Email/Push Notifications**: 7.73% of total sessions and an 8.19% conversion rate.

These findings show that Paid Social and Google Search are the strongest traffic contributors, while the other channels have room for improvement.

**Recommendations**

1.	**Prioritize Top-Performing Channels** – Allocate a larger portion of the marketing budget to Paid Social and Google Search, as they generate the highest share of sessions and contribute significantly to conversions.
2.	**Maintain Lower-Contributing Channels** – Continue investing in Influencer Affiliates and Email/Push Notifications with controlled budgets. Explore ways to improve their performance before considering additional spending.
3.	**Strengthen Brand Awareness and Direct Traffic** – Invest in brand awareness campaigns to increase brand recognition and encourage more users to visit the website directly without relying on paid advertisements.


 
---
## **Question 5: What Is the Ratio of New Versus Returning Users?**
<img width="1942" height="770" alt="NO_OF_SESSIONS" src="https://github.com/user-attachments/assets/92f4e95e-7549-43aa-b347-d23e86138725" />

**Key Findings**

The distribution between new and returning users is relatively balanced:

•	**New Users**: 53.92% of total sessions.

•	**Returning Users**: 46.08% of total sessions.

There is no significant gap between the two groups, and their conversion rates are also relatively similar.
This is a positive sign for the business, as it indicates that the platform is attracting new users while maintaining engagement with existing ones.

**Recommendations**

1.	**Offer First-Purchase Promotions** – Introduce exclusive discounts or vouchers for first-time customers to encourage new users to complete their initial purchase.
2.	**Launch a Referral Program** – Encourage existing customers to refer friends and family in exchange for reward points that can be redeemed on future purchases.



---
## **Overall Conclusion & Recommendations**

**Conclusion**

The e-commerce funnel analysis from September to November 2026 revealed several opportunities to improve the platform's conversion performance.
The biggest challenge is the high drop-off between the Homepage and Product Page (67.82%), followed by the Product Page to Add to Cart (28.48%). Mobile Web also recorded the lowest conversion rate at just 5%. Additionally, users spend an average of 17 minutes and 57 seconds completing a purchase, highlighting opportunities to simplify the shopping experience.
On the marketing side, Paid Social and Google Search generate the most sessions, while the ratio of new and returning users remains relatively balanced.

**Overall Recommendations**

1.	**Improve Product Discovery** – Enhance personalized recommendations, product listings, and promotional offers to encourage users to explore products.
2.	**Optimize the Shopping Experience** – Improve Mobile Web performance, simplify product pages, and make the Add to Cart button easily accessible.
3.	**Maximize Marketing Performance** – Prioritize high-performing acquisition channels while continuing to build brand awareness and direct traffic.
4.	**Strengthen Customer Loyalty** – Introduce first-purchase promotions and referral programs to attract new customers and reward existing ones.
5.	**Ensure Platform Quality and Reliability** – Establish a dedicated QA (Quality Assurance) team to regularly test and monitor the platform across all devices. This helps identify bugs, prevent technical issues, and ensure a smooth and consistent shopping experience for users.

The business should focus not only on attracting website visitors but also on converting them into paying customers. By improving the shopping experience, maintaining platform quality, optimizing marketing efforts, and strengthening customer retention, the platform can potentially reduce drop-offs, increase conversions, and achieve sustainable growth.

