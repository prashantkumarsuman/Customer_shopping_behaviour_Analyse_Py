🛍️ Customer Shopping Behavior Analysis:-

A data analytics mini project that takes a raw, messy customer transaction dataset and turns it into clear business insights and recommendations using Python, Pandas and NumPy.

📌 Project Summary:-
I analysed 15 customer transactions (January to May 2026) from three cities: Delhi, Mumbai and Pune. The raw data contained missing values and a duplicate record, so I cleaned it first, then segmented customers, studied purchasing patterns, measured category, city and monthly performance, and finished with recommendations written for a management audience.

The business questions I answered:
- What is happening in the business?
- Why does it matter?
- What should the business do next?

📊 Key Metrics :-
🏷️ Metric	                     💰 Value
💵 Total revenue	              ₹55,450
🛒 Average purchase	            ₹3,696.67
🧾 Clean transactions	          15
🏆 Highest single purchase	    ₹8,000 (Neha, Electronics)
💻 Top category	Electronics     (52.75% of revenue)
📍 Top city                    	Delhi (₹21,250)
📅 Best month	                  April (₹13,000)

🔍 Top 3 Findings & Recommendations
🥇 1. Electronics is the biggest revenue driver 💻
🗂️ Category        	💰 Revenue	          📊 Share	       🛒 Avg purchase
💻 Electronics	     ₹29,250	              52.75%	             ₹5,850
👗 Clothing	         ₹17,500	              31.56%	              ₹3,500
💄 Beauty	           ₹8,700	                15.69%	              ₹1,740

💡 Recommendation: keep high-demand electronics well stocked, promote best-sellers, and add accessory cross-sell offers to raise average order value.

🥈 2. Delhi earns the most from the fewest transactions 🏙️
📍 City        💰 Revenue	           🧾 Transactions	        🛒 Avg purchase
🥇 Delhi	        ₹21,250                  	4	                    ₹5,312.50
🥈 Mumbai	        ₹17,500                 	5	                    ₹3,500
🥉 Pune	          ₹8,700                  	5	                     ₹1,740
❓ Unknown	      ₹8,000	                  1	                     ₹8,000

💡 Recommendation: find out what Delhi customers buy and why they spend more per order, then test similar promotions in Mumbai and Pune.

🥉 3. Monthly revenue is volatile and dipped in May 📉
📅 Month	      💰 Revenue	   📈 Change vs previous month
January	          ₹9,000	               n/a
February         	₹12,200	           🟢 +35.6%
March           	₹9,050	           🔴 −25.8%
April           	₹13,000	           🟢 +43.6%
May	              ₹12,200	           🔴 −6.2%

💡 Recommendation: investigate stock, promotions and demand behind the March and May dips, and replicate what worked in April.

✨ Additional insights
💳 Payments: UPI (5) and Card (5) are equally popular, followed by Cash (4).
🚻 Gender: average spend is nearly identical (Male ₹3,712.50 vs Female ₹3,678.57), so marketing should not rely on gender alone.
💎 Segments: 3 high-value customers (purchases above ₹5,000) generate ₹21,000, about 38% of revenue.
🎂 Age groups: 3 Young (25 or below), 7 Adult (26 to 35), 5 Senior (above 35).

🧭 Analysis Workflow
🪜 Stage	✅ What I did
1️⃣ Dataset understanding	🔎 Inspected shape, data types, missing values and duplicates
2️⃣ Data cleaning	🧹 Removed 1 duplicate; filled missing City with "Unknown", Purchase_Amount with the median (₹3,250) and Payment_Mode with "Not Available"; converted dates to datetime
3️⃣ Customer segmentation	👥 Created Age_Group, Customer_Type (High/Low value) and Spending_Category using pd.cut() and np.where()
4️⃣ Purchasing patterns	🛍️ City counts, payment modes, gender-wise spend, category revenue, monthly purchases
5️⃣ Performance analysis	📈 Revenue, transaction count and average spend by city, category and month using groupby().agg()
6️⃣ Business insights	🎯 


💻 Sample Code
python
# 🏙️ City performance
city_report = df.groupby("City").agg(
    Revenue=("Purchase_Amount", "sum"),
    Transactions=("Customer_ID", "count"),
    Average_Spending=("Purchase_Amount", "mean")
).sort_values(by="Revenue", ascending=False)

# 💻 Category revenue share (%)
category_revenue = df.groupby("Category")["Purchase_Amount"].sum()
category_share = (category_revenue / category_revenue.sum() * 100).round(2)

# 📅 Month-over-month revenue growth (%)
df["Month"] = df["Purchase_Date"].dt.to_period("M")
monthly_growth = df.groupby("Month")["Purchase_Amount"].sum().pct_change() * 100

