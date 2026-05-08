**1.  About the Project**

This is an Insurance Claim Performance Dashboard built using Power BI Desktop
The dashboard analyzes car insurance claims data to understand where, why, and by whom the most claims are being filed
It is a single-page, fully interactive report that connects customer demographics, vehicle details, education, family situation, and geography — all in one screen
Built for insurance analysts, risk managers, and underwriting teams who need to identify high-risk segments and take corrective action
Data is loaded from 2 tables — insurance_data_car and Table1
The central concern driving this entire dashboard is a claim frequency of 0.51 — meaning roughly 1 out of every 2 policyholders is filing a claim, which is dangerously high for any insurance business


**2. Key Insights**

 Top-Level KPIs:

Total Policies — 37,542
Total Claim Amount Paid Out — $187.8M
Claim Frequency — 0.51  (this is the core problem — industry healthy range is around 0.2–0.3)
Average Claim Amount — $5.0K per claim
Male Policyholders — 18.7K | Female — 18.8K (nearly equal split)

By Car Use:

Private vehicles — $150.4M in claims (80% of all claims)
Commercial vehicles — $37.41M
Private car owners are filing the vast majority of claims

By Car Make:

Ford — $16.6M (highest)
Chevrolet — $14.8M
Dodge, Toyota, GMC — $8M–$9M range
Volkswagen, Mercedes-Benz — lowest at ~$6M

By Coverage Zone:

All zones are nearly equal — Urban ($38.23M), Highly Urban ($37.47M), Suburban ($37.42M), Rural ($37.44M), Highly Rural ($37.26M)
No single zone dominates — claim frequency is a company-wide issue, not zone-specific

By Car Year Trend:

Claims were minimal before year 2000
Sharp spike between 2000–2015
Slight dip post-2015 but still very high
Newer cars = more expensive repairs = higher claim amounts

By Customer Age:

Age 36–45 — highest claims (~$36M)
Age 46–55 — close second (~$35M–$36M)
Age 15–25 — lowest (~$18M)
Middle-aged customers are the most frequent and costly claimers

By Kids Driving:

0 kids driving — $131M in claims (by far the highest)
1 kid driving — $33M
2 kids driving — $10M
Households with no kids driving file 4x more claims than those with kids driving

By Education & Marital Status (Matrix Table):

Married Bachelors — $31.1M (single largest segment)
Single Bachelors — $38.7M
Married overall — $50.6M (highest across all marital statuses)
PhD holders — lowest claim amounts across all categories
Bachelors degree holders dominate claim payouts at 50.06% of total


**3.  Business Problem**

The company has 37,542 policies but a claim frequency of 0.51 — this means 1 in every 2 customers is filing a claim
In a healthy insurance business, claim frequency should ideally be around 0.2 to 0.3 — 0.51 is nearly double the safe threshold
The company is paying out $187.8M in claims — that is a massive liability
The core business question is — "Why are so many policyholders filing claims, and which specific customer profiles, vehicle types, and situations are causing this unusually high frequency?"
Without identifying the root cause, the company will keep underpricing premiums for risky customers and overpaying claims — leading to long-term financial losses
The dashboard was built specifically to pinpoint the high-frequency claim segments so the business can act on them


**4.  Reason (Why Claim Frequency Is So High)**

a) Private Car Owners Are the Biggest Risk:

Private vehicles account for $150.4M — 80% of total claims
Private car owners drive more casually, inconsistently, and in varied conditions compared to commercial vehicle drivers
They also tend to file claims for smaller incidents that commercial drivers would absorb

b) Middle-Aged Customers (36–55) Drive the Most Claims:

This group is responsible for the highest claim amounts (~$35M–$36M each)
They drive the most — daily work commutes, school runs, weekend trips — giving them maximum exposure to accidents

c) Solo Drivers With No Kids Cause 70% of Claims:

Customers with 0 kids driving file $131M out of $187.8M total — that is 70% of all claims
These are likely single adults or older couples who are the only driver in the household
No shared driving responsibility = one person absorbing all road risk

d) Ford and Chevrolet Owners Claim More Frequently:

These two brands alone account for $31.4M
These are among the most commonly owned cars — more vehicles on road = higher exposure
Repair costs for these brands may also be higher, inflating claim amounts

e) Bachelors Degree Holders Are Highest Risk Education Group:

This group represents 50.06% of total claims
Likely reflects a demographic that is in their peak earning and driving years — more vehicles, more driving, more claims

f) Married Customers Claim More Than Others:

Married policyholders contribute $50.6M in claims — the highest of all marital status groups
Possibly because married households have more vehicles, more drivers, and more daily driving needs

**5. Solution (What the Business Should Do)**

a) Immediately Re-price Premiums for High-Risk Profiles:

Customers who are — Private car owners, Age 36–55, Married, Bachelors degree, 0 kids driving — should be placed in a higher premium bracket
Current pricing is clearly not reflecting the actual risk these customers carry

b) Introduce Usage-Based Insurance (UBI):

Since solo drivers (0 kids driving) cause 70% of claims, introduce telematics or usage-based pricing
Customers who drive less or more safely get lower premiums — this directly reduces unnecessary claim filing

c) Reward Low-Risk Customers With Discounts:

Families with kids driving, PhD holders, rural customers, Volkswagen/Mercedes owners — all show lower claims
Offer them loyalty discounts or no-claim bonuses to retain this low-risk base

d) Apply Higher Deductibles for Ford and Chevrolet:

These brands show consistently high claim amounts
Introduce brand-specific deductibles — the customer pays a higher portion of repair cost before insurance kicks in
This discourages filing small or unnecessary claims

e) Enforce Stricter Underwriting for Middle-Aged Solo Drivers:

Age 36–55 with no kids driving is the highest-risk combination visible in this dashboard
Require these customers to undergo risk assessment or provide driving history before issuing full coverage

f) Cap Claims on Post-2000 Vehicles Without Comprehensive Inspection:

Newer cars inflate claim amounts due to expensive repairs
Make vehicle inspection mandatory before issuing policies for post-2005 cars
This reduces fraudulent or inflated repair claims

g) Introduce No-Claim Bonus (NCB) Program:

Reward policyholders who do not file a claim for 1 or more years with a premium discount
This motivates customers to avoid filing small claims and absorb minor costs themselves
Directly reduces claim frequency over time

h) Focus Marketing on Low-Risk Segments:

Actively acquire more commercial vehicle, rural zone, and multi-driver household customers
These segments show significantly lower claim frequency — growing this base balances the overall risk


**6.  Concepts Used**

a) Data Modeling:

Two tables — insurance_data_car and Table1 — connected in Power BI
Data cleaned and structured through Power Query before loading into the model
Relationships established between tables for accurate cross-filtering

b) DAX Measures:

Total Policies — COUNT of all policy records
Total Claim Amount — SUM of all claim values
Claim Frequency — Claims Filed ÷ Total Policies (the most critical measure)
Average Claim Amount — AVERAGE of individual claim values
All measures update dynamically based on any slicer or filter applied on the page

c) KPI Cards:

4 main KPI cards — Total Policies, Total Claim Amount, Claim Frequency, Avg Claim Amount
Placed top-left for immediate executive-level visibility
Any filter applied on the page instantly updates all 4 cards

d) Gender Icons (Custom Visual):

Male and Female icons displayed with their respective policyholder counts
A visually clean and intuitive way to show gender split without using a chart

e) Visuals Used:

Donut Chart — Car Use breakdown (Private vs Commercial) and Coverage Zone breakdown — shows proportional distribution at a glance
Horizontal Bar Chart — Car Make comparison — easy to rank brands from highest to lowest claim amount
Area Chart — Claim amount trend by Car Year (1990–2020) — shows how claims grew over time with newer vehicles
Clustered Bar Chart — Claims by Customer Age group and by Kids Driving count — highlights which age and family segments are riskiest
Pie Chart — Education level distribution — shows Bachelors dominating at 50%
Matrix Table — Education × Marital Status cross-tab — the most detailed visual, showing exact claim amounts per customer profile combination

f) Matrix Table (Cross-Tab Analysis):

Rows — Education levels (Bachelors, High School, Masters, PhD)
Columns — Marital Status (Divorced, Married, Separated, Single)
Each cell shows the exact claim amount for that combination
Total row and column allow quick comparison across all segments
Helps underwriting teams target the exact customer profile that needs repricing

g) Cross-Filtering and Interactivity:

All visuals on the page are cross-filtered — clicking any segment on any chart updates every other visual automatically
For example — clicking "Ford" on the bar chart will update the donut, area chart, matrix, and all KPI cards to show Ford-only data
Drill-through is enabled for deeper month or segment level analysis
This makes the dashboard a live investigation tool, not just a static report

h) Dashboard Design:

Dark charcoal grey background with bright green accent highlights on key numbers and chart bars
High contrast design ensures numbers stand out clearly
Consistent color coding across all visuals for easy reading
Clean, minimal layout — no unnecessary decorations or clutter
Professional look suitable for boardroom presentations

<img width="1316" height="729" alt="insurance" src="https://github.com/user-attachments/assets/09197908-69c9-4f8f-8545-c62348a0e303" />
