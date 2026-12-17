# Assignment 2 — Blinkit CRM: Two Business Problems Analysed with MongoDB

**Student:** Utkarsh Umesh Ghodge (075050)  
**Programme:** PGDM BDA — Section K, FORE School of Management  
**Course:** Big Data Management and Analytics (BDMA) | Individual Assignment 2  
**Tools:** MongoDB Atlas, MongoDB Compass, mongosh

## Executive summary

Using a synthetic Blinkit CRM dataset, this report evaluates customer satisfaction and customer value/engagement. The analysis covers 2,500 customer documents and 5,000 feedback documents. Product Quality has the highest negative review rate (34.56%); New customers have the highest estimated historical spend (₹76.79 lakh); Regular customers have the highest feedback participation (89.83%). Premium customers have the highest negative feedback share (34.23%). The findings support testing packaging improvements and targeted retention campaigns, rather than inferring that any observed pattern causes churn.

## 1. Dataset source, scope and preparation

- **Source:** [Kaggle — Blinkit Sales Dataset (akxiit)](https://www.kaggle.com/datasets/akxiit/blinkit-sales-dataset). This is simulated educational data, not actual company records. The dataset's original license was not independently confirmed; this repository does not redistribute its source CSVs. Check the source's usage terms before downloading or redistributing it.
- **Period:** Registration and feedback dates cover 16 March 2023–4 November 2024. The time period underlying customer-level cumulative order statistics is not separately specified.
- **Database:** `blinkit_crm`. Two collections, `customers` (2,500 documents, one per customer) and `customer_feedback` (5,000 documents, one per feedback entry).
- **Preparation:** The existing workflow imported `blinkit_customers.csv` and `blinkit_customer_feedback.csv` into the respective collections using Compass. Customer name, email, phone and address were excluded on import. Numeric identifiers, ratings, order counts, INR amounts and dates are documented below. Raw row counts and a separate before/after transformation log are not retained, so no claim of zero removals or corrections is made.
- **Privacy:** Only synthetic identifiers are used for analysis. A sample customer document supports the masking evidence; the all-document masking count has not been recorded separately.

### 1.1 Relationship model

```text
customers.customer_id (int32; intended unique business key)
        1
        |
        | 0..N feedback documents via customer_id
        |
customer_feedback.customer_id (int32; reference)
customer_feedback.feedback_id (int32; intended unique business key)
```

Separate collections avoid repeating customer details and allow a customer to have zero or many feedback records. The feedback analysis groups review documents directly; the value analysis uses `$lookup` from customers so customers with no feedback are retained. The validation query tests for at least one matching customer, not the uniqueness of the matched key. No order ledger is included, so `order_id` cannot be checked for referential integrity against an orders collection.

### 1.2 Data dictionary

| Collection | Field | BSON type | Meaning, domain and unit |
|---|---|---|---|
| customers | _id | ObjectId | MongoDB document identifier |
| customers | customer_id | Int32 | Customer business identifier; must not be missing |
| customers | area | String | Locality/city; geography only |
| customers | pincode | Int32 | Postal identifier, not a quantity |
| customers | registration_date | Date | Registration date; observed 2023-03-16 to 2024-11-04 |
| customers | customer_segment | String | New, Regular, Premium, Inactive |
| customers | total_orders | Int32 | Cumulative order count; observed 1–20 |
| customers | avg_order_value | Double | Mean spend per order in INR; observed ₹200.43–₹1,999.83 |
| customer_feedback | _id | ObjectId | MongoDB document identifier |
| customer_feedback | feedback_id | Int32 | Feedback business identifier; must not be missing |
| customer_feedback | order_id | Int64 | Associated order identifier; no order collection provided |
| customer_feedback | customer_id | Int32 | Customer reference; must not be missing |
| customer_feedback | rating | Int32 | Star rating, 1–5 |
| customer_feedback | feedback_text | String | Review comment; templated in this synthetic dataset |
| customer_feedback | feedback_category | String | Delivery, Customer Service, Product Quality, App Experience |
| customer_feedback | sentiment | String | Negative, Neutral, Positive |
| customer_feedback | feedback_date | Date | Submission date; observed 2023-03-16 to 2024-11-04 |

Required analytical fields should be complete and conform to the stated types. Missing or null values represent unknown/not recorded, not zero or a separate sentiment class. Full missing-value and type audits were not retained. Fields not used in the analysis, such as postal codes, require separate plausibility checks before geographical conclusions.

## 2. Quality and validation trail

| Check | Recorded outcome / action | Evidence |
|---|---|---|
| Source and scope | Synthetic Kaggle data; two collections; no official Blinkit claims | Dataset source above |
| Record counts | 2,500 customer documents, 5,000 feedback documents after import. Raw counts not retained. | 02–04 |
| Privacy | PII columns omitted on import; masked sample customer inspected. | 03 |
| Relationships | 5,000 feedback records returned a matching customer; 0 orphans. | 05 |
| Categories and sentiment | Four categories total 5,000; three sentiments total 5,000; four segments total 2,500. | 06, 07 |
| Numeric/date plausibility | Reported rating range 1–5; orders 1–20; AOV ₹200.43–₹1,999.83; date period above. | README/dictionary |
| Duplicate, null, type and range audit | Comprehensive checks not established by the retained validation script. No invented zero-issue result. | Additional checks below |
| Fitness for analysis | Required fields available for feedback and historical spend comparisons; actual churn cannot be measured. | 06–07d |

The [existing validation script](queries/01_validation_and_indexes.js) counts both collections, displays a masked sample and uses `$lookup → $project → $group` to test for orphan feedback. Source files should be downloaded from Kaggle according to its licence rather than circulated in the repository.

### 2.1 Additional read-only verification queries

These checks are supplied to complete reproducibility; the values they return have not been independently rerun for this report.

```javascript
db = db.getSiblingDB("blinkit_crm");
db.customers.aggregate([
  {$group:{_id:"$customer_id", n:{$sum:1}}},
  {$match:{n:{$gt:1}}}
]).toArray();
db.customer_feedback.aggregate([
  {$group:{_id:"$feedback_id", n:{$sum:1}}},
  {$match:{n:{$gt:1}}}
]).toArray();
for (const f of ["customer_id","customer_segment","total_orders","avg_order_value","registration_date"])
  print(f, db.customers.countDocuments({[f]:null}));
for (const f of ["feedback_id","customer_id","rating","sentiment","feedback_category","feedback_date","feedback_text"])
  print(f, db.customer_feedback.countDocuments({[f]:null}));
print("Invalid ratings", db.customer_feedback.countDocuments({
  $or:[{rating:{$not:{$type:"int"}}},{rating:{$lt:1}},{rating:{$gt:5}}]
}));
print("Invalid feedback date type", db.customer_feedback.countDocuments({
  feedback_date:{$not:{$type:"date"}}
}));
print("Invalid registration date type", db.customers.countDocuments({
  registration_date:{$not:{$type:"date"}}
}));
print("Invalid order counts / AOV", db.customers.countDocuments({
  $or:[{total_orders:{$not:{$type:"int"}}},{total_orders:{$lte:0}},
       {avg_order_value:{$not:{$type:"number"}}},{avg_order_value:{$lte:0}}]
}));
print("Unmasked PII fields", db.customers.countDocuments({
  $or:[{customer_name:{$exists:true}},{email:{$exists:true}},
       {phone:{$exists:true}},{address:{$exists:true}}]
}));
```

## 3. Business problem 1 — Customer satisfaction and negative feedback

**Stakeholder:** CRM/service operations manager.  
**Decision:** Identify the category to investigate first and the issues to prioritise.  
**Population and period:** All 5,000 feedback documents, 16 March 2023–4 November 2024.  
**Metrics:** Negative review rate = Negative sentiment records ÷ all reviews in each category × 100; severe rating rate = 1- or 2-star reviews ÷ all reviews in category × 100; average star rating. Relevant fields: `feedback_category`, `sentiment`, `rating`, `feedback_text`, `feedback_date`.

### 3.1 Queries and stage logic

The four runnable queries are in [02_business_problem_1_satisfaction.js](queries/02_business_problem_1_satisfaction.js).

| Query | Stage order and purpose | Screenshot |
|---|---|---|
| BP1-Q1 | `$group` category and conditional sentiment counts, `$project` percentages and average rating, `$sort` by negative rate. | [06](screenshots/06_bp1_feedback_category_analysis.png) |
| BP1-Q2 | `$match` negative sentiment first, `$group` category and complaint phrase, `$project`, `$sort` by frequency, `$limit` eight. | [06b](screenshots/06b_bp1_q2_top_complaints.png) |
| BP1-Q3 | `$group` category and star counts, `$project` severe rating rate, `$sort` descending. | [06c](screenshots/06c_bp1_q3_star_distribution.png) |
| BP1-Q4 | `$group` by year/month using `$dateToString`, count negative and total, `$project` rate, `$sort`, `$limit` six. | [06d](screenshots/06d_bp1_q4_monthly_trend.png) |

### 3.2 Results and reconciliation

| Category | Reviews | Negative | Negative rate | Severe 1–2 star rate | Average rating |
|---|---:|---:|---:|---:|---:|
| Product Quality | 1,250 | 432 | 34.56% | 21.52% | 3.32 |
| Customer Service | 1,266 | 417 | 32.94% | 21.09% | 3.37 |
| App Experience | 1,213 | 388 | 31.99% | 21.76% | 3.36 |
| Delivery | 1,271 | 405 | 31.86% | 21.87% | 3.33 |
| **Overall** | **5,000** | **1,642** | **32.84%** | — | **3.34** |

The four category counts sum to 5,000, and negative counts sum to 1,642. The sentiment totals (1,642 negative + 1,738 neutral + 1,620 positive) equal 5,000. Overall rate uses the pooled denominator (1,642 ÷ 5,000), not the unweighted average of category percentages. All four categories have over 1,200 reviews, so none is a small-count rate.

The two highest recorded Product Quality complaint phrases concern transit damage (55) and late delivery (53). Delivery has the highest severe rating rate, so review severity separately from the negative sentiment label.

The historical monthly query ranks November 2024 highest (14 negative of 30 reviews, 46.67%), but its coverage ends on November 4. Among complete months shown in the output, September 2023 had 97/262 negative (37.02%), May 2023 had 101/277 (36.46%), and September 2024 had 90/247 (36.44%). For operational prioritisation, use complete calendar months with at least 100 reviews, an exploratory minimum to reduce small-denominator noise; this floor is a recommendation and is not applied in the original pipeline.

### 3.3 Inference and recommendation

Product Quality's rate is 1.72 percentage points above the overall rate. The rates are close, so investigate the category and complaint-label consistency before a broad rollout. Pilot improved packaging and damage-report resolution, and track Product Quality negative share, severe Delivery ratings and refund resolution time against comparison stores. The synthetic comments and labels do not establish the causes of dissatisfaction or whether a proposed improvement will work.

## 4. Business problem 2 — Customer value, engagement and retention

**Stakeholder:** CRM/retention manager.  
**Decision:** Determine which customer segments to prioritise in a loyalty or win-back pilot.  
**Population and period:** All 2,500 customer profiles and feedback linked to them, feedback from 16 March 2023–4 November 2024. The period represented by cumulative customer orders is unspecified.  
**Metric definitions:** Estimated historical spend = total_orders × avg_order_value (INR), summed within the segment; average spend = segment spend ÷ number of customers; average AOV = unweighted mean of customer AOV values; participation = customers with at least one linked review ÷ all segment customers; negative feedback rate = negative reviews ÷ all segment reviews. The script's `avg_clv_est` is a descriptive spend proxy, not predicted lifetime value or profit.

### 4.1 Queries and stage logic

Four runnable queries are in [03_business_problem_2_retention.js](queries/03_business_problem_2_retention.js).

| Query | Stage order and purpose | Screenshot |
|---|---|---|
| BP2-Q1 | `$lookup` reviews, `$project` per-customer spend and review counts using `$size/$filter`, `$group` segment, `$project` rates, `$sort` by spend. | [07](screenshots/07_bp2_customer_segment_analysis.png) |
| BP2-Q2 | `$group` customers without join, `$project` averages and totals, `$sort`; independent revenue proxy check. | [07b](screenshots/07b_bp2_q2_segment_revenue.png) |
| BP2-Q3 | `$lookup` reviews, `$match` zero-review customers, `$group` segment, `$project`, `$sort` historical spend. | [07c](screenshots/07c_bp2_q3_silent_customers.png) |
| BP2-Q4 | `$match` Inactive, ≥15 orders and ≥₹1,500 AOV, `$project` historical spend, `$sort`, `$limit` eight. | [07d](screenshots/07d_bp2_q4_high_value_inactive.png) |

### 4.2 Results and reconciliation

| Segment | Customers | Total orders | Avg orders | Avg AOV (₹) | Est. spend (₹) | Avg spend (₹) | Participation | Negative rate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| New | 628 | 6,829 | 10.87 | 1,116.64 | 76,79,432.62 | 12,228.40 | 84.39% | 32.49% |
| Regular | 639 | 6,598 | 10.33 | 1,089.47 | 71,58,658.67 | 11,202.91 | 89.83% | 31.44% |
| Inactive | 600 | 6,350 | 10.58 | 1,102.15 | 71,07,041.74 | 11,845.07 | 86.33% | 33.28% |
| Premium | 633 | 6,452 | 10.19 | 1,101.47 | 70,81,961.18 | 11,187.93 | 86.89% | 34.23% |
| **Total** | **2,500** | **26,229** | **10.49** | — | **2,90,27,094.21** | — | **86.88%** | **32.84%** |

Customer counts reconcile to 2,500; segment order totals reconcile to 26,229 and segment estimated spend to ₹2,90,27,094.21 (approximately ₹2.90 crore). BP2-Q2 calculates spend directly from the customer collection rather than relying on the join. Using segment sizes and rounded participation rates gives 530 New, 574 Regular, 518 Inactive and 550 Premium customers with feedback, summing to 2,172. Therefore 2,500 − 2,172 = 328 silent customers (13.12%). The README reports ₹40.52 lakh in combined historical spend for this group, not a forecast of losses.

BP2-Q4 targets Inactive customers who have at least 15 orders and average order value of at least ₹1,500: both above the dataset averages (10.49 orders and ₹1,102.38 AOV). Thus the minimum historical spend for an eligible profile is ₹22,500. The saved screenshot shows the top eight, with the highest historical spend ₹39,389. The README reports 58 eligible profiles and ₹18.34 lakh combined spend; the original pipeline's limit cannot establish the full cohort total. Verify it using:

```javascript
db.customers.aggregate([
  {$match:{customer_segment:"Inactive", total_orders:{$gte:15},
           avg_order_value:{$gte:1500}}},
  {$group:{_id:null, count:{$sum:1},
           historical_spend:{$sum:{$multiply:["$total_orders","$avg_order_value"]}}}}
]).toArray();
```

### 4.3 Inference and recommendation

New customers lead estimated spend and average order count. Regular customers have highest participation and lowest negative review share. Premium customers have a higher negative review share, which suggests reviewing service issues but does not demonstrate churn. Inactive customers account for ₹71.07 lakh historical spend.

Test win-back vouchers for qualifying Inactive profiles, priority service resolution for Premium complaints, and milestone loyalty nudges for New customers. Measure incremental repeat purchases and revenue net of offers using an order ledger and a holdout group. Use the untruncated high-value cohort query before fixing a campaign budget. Silence and prior spending do not prove that a customer is inactive, at risk or recoverable.

## 5. Conclusion and limitations

Product Quality is a candidate for targeted service investigation; retention outreach should be tested in selected customer groups rather than implemented solely from simulated findings. The dataset lacks order timestamps, verified customer lifecycle rules, purchase recency, margins, actual refund/operational metrics, and campaign outcomes. The balanced synthetic distributions and templated feedback may not resemble a real quick-commerce business. Feedback is self-selected; sentiment and ratings are not causal measures. The data licence and full raw-to-clean validation trail remain unconfirmed.

## 6. Reproduction

1. Obtain the two CSV files from the Kaggle source subject to its license. Import into an empty MongoDB database `blinkit_crm` through Compass using the field types in section 1; omit the four PII columns. Do not publish connection strings or credentials.
2. Connect to Atlas in Compass or mongosh and select `blinkit_crm`. Execute [01_validation_and_indexes.js](queries/01_validation_and_indexes.js), then [02_business_problem_1_satisfaction.js](queries/02_business_problem_1_satisfaction.js), then [03_business_problem_2_retention.js](queries/03_business_problem_2_retention.js). In Compass use the aggregation pipeline arrays in the Aggregations tab. If running as a shell file, select the database using `db = db.getSiblingDB("blinkit_crm")` and display each aggregation with `printjson(cursor.toArray())` as needed.
3. Compare counts and output metrics with sections 2–4. Run the supplemental checks and confirm the quantities flagged as not independently verified.
4. Refer to the original analysis screenshots below for evidence.

## 7. Original evidence appendix

The original Atlas and Compass screenshots are retained in the repository; no new execution is represented here.

### Evidence 1 — atlas cluster setup

![01_atlas_cluster_setup](screenshots/01_atlas_cluster_setup.png)

### Evidence 2 — compass database collections

![02_compass_database_collections](screenshots/02_compass_database_collections.png)

### Evidence 3 — customers imported masked

![03_customers_imported_masked](screenshots/03_customers_imported_masked.png)

### Evidence 4 — feedback imported

![04_feedback_imported](screenshots/04_feedback_imported.png)

### Evidence 5 — validation aggregation

![05_validation_aggregation](screenshots/05_validation_aggregation.png)

### Evidence 6 — bp1 feedback category analysis

![06_bp1_feedback_category_analysis](screenshots/06_bp1_feedback_category_analysis.png)

### Evidence 7 — bp1 q2 top complaints

![06b_bp1_q2_top_complaints](screenshots/06b_bp1_q2_top_complaints.png)

### Evidence 8 — bp1 q3 star distribution

![06c_bp1_q3_star_distribution](screenshots/06c_bp1_q3_star_distribution.png)

### Evidence 9 — bp1 q4 monthly trend

![06d_bp1_q4_monthly_trend](screenshots/06d_bp1_q4_monthly_trend.png)

### Evidence 10 — bp2 customer segment analysis

![07_bp2_customer_segment_analysis](screenshots/07_bp2_customer_segment_analysis.png)

### Evidence 11 — bp2 q2 segment revenue

![07b_bp2_q2_segment_revenue](screenshots/07b_bp2_q2_segment_revenue.png)

### Evidence 12 — bp2 q3 silent customers

![07c_bp2_q3_silent_customers](screenshots/07c_bp2_q3_silent_customers.png)

### Evidence 13 — bp2 q4 high value inactive

![07d_bp2_q4_high_value_inactive](screenshots/07d_bp2_q4_high_value_inactive.png)


## References

- [Professor's BDMA assignment guidance — Assignment 2](https://adityadua.com/BDMA/assignments.html#assignment2)
- [Kaggle dataset](https://www.kaggle.com/datasets/akxiit/blinkit-sales-dataset)
- [Assignment 2 repository README](README.md)
- [Runnable scripts](queries/)

**AI disclosure:** AI assistance was used for aggregation structure, calculation checks and preparation of technical documentation. Existing evidence is distinguished from supplemental checks not rerun for this report.
