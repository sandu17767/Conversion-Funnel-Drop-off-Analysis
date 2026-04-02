# 🛒 Conversion Funnel & Drop-off Analysis
### E-Commerce Analytics Portfolio · Project 5 of 5

> **Business Question:** *"Where are we losing customers in the buying journey — and what should we fix first to increase revenue without spending more on acquisition?"*

---

## 📋 Project Overview

| | |
|---|---|
| **Dataset** | GA4 Obfuscated Sample E-Commerce (Google BigQuery Public Data) |
| **Table** | `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*` |
| **Period** | 1 November 2020 – 31 January 2021 (3 months) |
| **Tools** | BigQuery (Standard SQL) · GA4 Event Model · HTML/CSS Dashboard |
| **Analyst** | Sanduni |

Funnel analysis is the most action-oriented form of e-commerce analytics. Where cohort analysis tells you *who* returned, and RFM tells you *how valuable* customers are, funnel analysis tells you *where in the journey* you are losing people — and critically, what it is costing you in revenue terms. Every product team, marketing team, and growth team uses it to decide where to invest engineering and design resources first.

---

## 📊 Headline Results

| Metric | This Dataset | Industry Benchmark | Status |
|---|---|---|---|
| Overall Conversion Rate | 1.7% | 2–4% | 🔴 Below benchmark |
| Cart Abandonment Rate | 76.8% | 70–75% | 🟡 Slightly above |
| Checkout Abandonment Rate | 54.5% | 20–30% | 🔴 Nearly 2× ceiling |
| Average Order Value | $69.14 | £50–80 | 🟢 Healthy |
| New User Conversion | 1.38% | 2–4% | 🔴 Below benchmark |
| Returning User Conversion | 9.40% | 2–4% | 🟢 Above benchmark |
| New vs Returning Multiplier | 6.8× | 2–3× | 🔴 Gap too wide |
| Total Revenue (3 months) | $360,837 | — | — |

---

## 🗂️ Data Model — Understanding GA4's Event-Based Schema

Before building the funnel, it was essential to understand the GA4 data model. Unlike Universal Analytics (where each row = one session), **GA4's BigQuery export has one row per event**. This means funnels must be constructed manually by counting distinct users who fired each event in sequence.

**Key implications for analysis:**
- Funnel metrics use `COUNT(DISTINCT user_pseudo_id)` — never raw event counts, which double-count the same user browsing multiple products
- `event_params` is a nested REPEATED field that requires `UNNEST` to extract values
- Timestamps are stored in **microseconds** (`TIMESTAMP_MICROS(event_timestamp)`)
- Session number is extracted from `event_params` where `ep.key = 'ga_session_number'`
- A `session_number` of 1 = new user; greater than 1 = returning user

**Data audit findings (Query 1):**

| Event | Total Fires | Unique Users | % of All Events |
|---|---|---|---|
| page_view | 1,350,428 | 269,792 | 31.4% |
| user_engagement | 1,058,721 | 213,004 | 24.7% |
| scroll | 493,072 | 138,098 | 11.5% |
| view_item | 386,068 | 61,252 | 9.0% |
| session_start | 354,970 | 267,116 | 8.3% |
| first_visit | 257,462 | 257,314 | 6.0% |
| add_to_cart | 58,543 | 12,545 | 1.4% |
| begin_checkout | 38,757 | 9,715 | 0.9% |
| add_payment_info | 13,899 | 5,751 | 0.3% |
| **purchase** | **5,692** | **4,419** | **0.1%** |

**Audit conclusion:** All five funnel events are present and firing correctly. The dataset is trustworthy. One pre-analysis observation stood out immediately: `first_visit` shows 257,314 unique users against a total of 270,154 — meaning approximately **95% of all users are new visitors**. This would prove to be one of the most important structural findings of the entire project.

---

## 🧹 Data Cleaning & Quality Decisions

Before any funnel figures were calculated, six deliberate data quality decisions were made. These are not post-hoc — they were each made before running the core queries, because a funnel built on unverified data produces confident-looking numbers that are wrong.

**1. Date scoping via `_TABLE_SUFFIX`**

GA4 exports one table per day. Querying `events_*` without a filter scans every day in the dataset, including partial months and edge-period noise. All queries use:
```sql
WHERE _TABLE_SUFFIX BETWEEN '20201101' AND '20210131'
```

This pins the analysis to a clean 3-month window (November 2020 – January 2021) and ensures BigQuery only scans the relevant partitions, reducing query cost and preventing data from outside the period contaminating the funnel.

**2. Deduplication: `COUNT(DISTINCT user_pseudo_id)` throughout**

GA4 fires events for every interaction. A single user browsing 8 product pages generates 8 `view_item` events. Using `COUNT(event_name)` would make the funnel appear dramatically larger than the actual user pool and produce artificially high stage-to-stage conversion rates. Every funnel query counts distinct users, not raw event fires.

**3. Divide-by-zero protection with `NULLIF`**

All conversion rate calculations use:
```sql
ROUND(next_stage / NULLIF(current_stage, 0) * 100, 1)
```

Without `NULLIF`, any funnel step with zero users causes the query to fail with a division-by-zero error. This is a standard defensive pattern for any ratio calculation in SQL and was applied to all 7 queries.

**4. Revenue integrity: `transaction_id IS NOT NULL` filter**

GA4 fires a `purchase` event when a user completes checkout, but the associated `ecommerce.transaction_id` can be NULL if the tag fires without a successful transaction being recorded — for example, due to a page refresh, a duplicate tag fire, or a network error. All revenue queries filter:
```sql
WHERE ecommerce.transaction_id IS NOT NULL
```

This ensures only verified, complete transactions are included in revenue totals and AOV calculations. Removing this filter inflates transaction count and suppresses AOV.

**5. Event inventory audit before funnel construction (Query 1)**

Before writing a single funnel query, Query 1 was run to confirm all five required events — `session_start`, `view_item`, `add_to_cart`, `begin_checkout`, `purchase` — were present and firing at realistic volumes. This is a mandatory quality gate. Building a funnel on top of events that are missing, misfiring, or double-tagged produces results that look credible but are structurally invalid.

The audit also confirmed the `first_visit` cross-check: 257,314 `first_visit` unique users against 270,154 total users = **95.2% new user rate**. This was treated as a pre-analysis finding, not a post-analysis observation.

**6. The 114.5% anomaly — documented, not filtered**

In the new vs returning analysis (Query 7), returning users showed a stage 3→4 rate of 114.5% — more users reaching `begin_checkout` than `add_to_cart`. This appears to be a data error. It is not.

GA4 persists cart state across sessions. A returning user who added items to their cart in a previous session and returns directly to checkout fires `begin_checkout` without firing `add_to_cart` again in the new session. The event count for the new session is technically correct. This is an expected GA4 data model behaviour and was documented in the analysis rather than filtered out, because filtering it would misrepresent how the funnel actually works.

---

## 🔍 Full Purchase Funnel

The core funnel was built by counting distinct users who fired each of the five key events during the analysis window.

| Stage | Users | Drop-off from Previous | Cumulative Conversion |
|---|---|---|---|
| Session Start | 267,116 | — | 100.0% |
| View Item | 61,252 | 🔴 77.1% | 22.9% |
| Add to Cart | 12,545 | 🔴 79.5% | 4.7% |
| Begin Checkout | 9,715 | 🟢 22.6% | 3.6% |
| Purchase | 4,419 | 🔴 54.5% | **1.7%** |

**Business interpretation:** The 1.7% overall conversion rate sits below the 2–4% industry benchmark, but the breakdown tells a more nuanced story than a single headline number:

- The **session → view_item** drop (77.1%) is large in absolute terms, but some of this is expected behaviour — users visiting account pages, navigation browsing, and non-product content will not fire `view_item`. This requires investigation before declaring it a crisis.
- The **view_item → add_to_cart** drop (79.5%) is more concerning — these users found a specific product and still walked away. This points to product page weaknesses: pricing concerns, missing reviews, poor imagery, or lack of urgency signals.
- The **checkout abandonment** (54.5%) is the highest-priority finding. Users who began checkout had already made a purchase decision. Losing more than half of them to friction is a fixable, quantifiable revenue leak.

**Revenue opportunity from fixing checkout to benchmark:**
Recovering checkout abandonment from 54.5% to the industry benchmark of 25% would deliver approximately **2,867 additional purchases × $69.14 AOV = ~$198,000 in incremental revenue** from the same traffic, with no additional acquisition spend.

---

## 📱 Funnel by Device

| Device | Sessions | S1→S2 | S2→S3 | S3→S4 | S4→S5 | Overall Conv. | AOV | Rev Share |
|---|---|---|---|---|---|---|---|---|
| Desktop | 157,079 | 23.1% | 20.3% | 76.7% | 44.9% | 1.62% | $69.68 | 57.6% |
| Mobile | 107,981 | 23.0% | 20.7% | 77.2% | **46.6%** | **1.71%** | $68.46 | 40.5% |
| Tablet | 6,175 | 23.4% | 19.1% | 79.3% | 44.3% | 1.57% | $67.28 | 1.8% |

**Business interpretation:** Two findings stand out.

First, conversion rates at every early funnel stage are virtually identical across all three devices — within 1–2 percentage points. This rules out a device-specific UX problem. The site experience is consistent. If there were a broken mobile navigation or a desktop-only feature, we would see divergence at stage 1 or 2. We do not.

Second, **mobile outconverts desktop at 1.71% vs 1.62%** — the opposite of the industry norm, where mobile typically converts 50–70% lower than desktop. This suggests mobile users in this dataset are arriving with higher purchase intent, likely from direct, brand-aware, or returning-user sources. Combined with an AOV of $68.46 (essentially identical to desktop's $69.68), a converted mobile customer is worth exactly as much as a desktop customer. This is a strong signal to scale mobile acquisition rather than deprioritise it.

---

## 📣 Funnel by Acquisition Channel

| Channel | Sessions | S1→S2 | S2→S3 | S3→S4 | S4→S5 | Overall Conv. | AOV | Revenue |
|---|---|---|---|---|---|---|---|---|
| (data deleted) | 17,210 | 29.0% | 27.4% | 83.4% | 60.3% | **4.00%** | $65.63 | $50,271 |
| referral | 54,380 | 23.4% | 21.2% | 77.6% | 48.9% | 1.89% | $72.21 | $83,045 |
| (none) / direct | 75,025 | 22.0% | 20.2% | 72.8% | 43.4% | 1.40% | $70.07 | $79,318 |
| organic | 111,346 | 21.6% | 18.7% | 73.2% | 40.1% | 1.19% | $71.67 | $103,846 |
| \<Other\> | 50,777 | 20.6% | 18.8% | 69.7% | 36.5% | 0.98% | $62.29 | $35,380 |
| cpc | 15,450 | 20.4% | 17.8% | 69.5% | 39.0% | 0.98% | $58.29 | $8,977 |

**Business interpretation:** Three findings shaped the channel recommendations.

**`(data deleted)` at 4.0% conversion** is the only channel hitting the industry benchmark, and it outperforms across every single funnel stage — not just at one step. This is a structurally different, high-intent audience. In GA4's BigQuery export, `(data deleted)` represents traffic where Google has redacted the source for privacy reasons. Identifying and scaling this channel is a priority.

**Referral wins on both quality dimensions.** At 1.89% conversion and $72.21 AOV, referral delivers the best combination of purchase intent and basket size of any identifiable channel. Referral traffic — whether from affiliates, review sites, or content partnerships — arrives pre-qualified. Investment in referral programme development has a clear data-backed case.

**CPC has a compound problem.** Paid search converts at 0.98% (below the free organic channel at 1.19%) with the lowest AOV in the dataset at $58.29. The S2→S3 drop for CPC (17.8%) is the worst of any channel — users are landing on product pages but not adding to cart. This indicates an ad-to-landing-page expectation mismatch: the ads are promising something the product page doesn't deliver. The business is paying for its least valuable audience.

---

## 🛍️ Cart & Checkout Abandonment

| Metric | Value | Industry Benchmark | Gap |
|---|---|---|---|
| Users who added to cart | 12,545 | — | — |
| Cart abandonment rate | 76.8% | 70–75% | +1.8pp above ceiling |
| Users who began checkout | 9,715 | — | — |
| Checkout abandonment rate | **54.5%** | 20–30% | **+24.5pp above ceiling** |

**Business interpretation:** Cart abandonment (76.8%) is slightly above benchmark but within a manageable range — some cart abandonment is normal browsing behaviour and is addressed through remarketing sequences.

Checkout abandonment (54.5%) is the critical finding. It sits nearly double the industry benchmark ceiling of 30%. These are users who clicked "checkout" — they had made a purchase decision. Losing more than half of them to process friction is a fundamentally different problem from cart abandonment, and it requires a different solution.

**Cart abandonment** = consideration problem → fix with remarketing, save-for-later features, email sequences, and urgency triggers.

**Checkout abandonment** = friction problem → fix with guest checkout, fewer form fields, earlier visibility of delivery costs, additional payment methods, and mobile payment UX improvements.

---

## 💰 Revenue Profile

**Headline metrics (3-month period):**

| Metric | Value |
|---|---|
| Total Revenue | $360,837 |
| Total Transactions | 4,452 |
| Unique Buyers | 4,400 |
| Average Order Value | $69.14 |
| Revenue per Buyer | $82.01 |

**Revenue by device:**

| Device | Transactions | Revenue | AOV | Rev Share |
|---|---|---|---|---|
| Desktop | 2,560 | $208,002 | $69.68 | 57.6% |
| Mobile | 1,818 | $146,309 | $68.46 | 40.5% |
| Tablet | 84 | $6,526 | $67.28 | 1.8% |

**Revenue by channel:**

| Channel | Transactions | Revenue | AOV | Rev Share |
|---|---|---|---|---|
| organic | 1,246 | $103,846 | $71.67 | 28.8% |
| referral | 992 | $83,045 | $72.21 | 23.0% |
| (none) | 970 | $79,318 | $70.07 | 22.0% |
| (data deleted) | 654 | $50,271 | $65.63 | 13.9% |
| \<Other\> | 472 | $35,380 | $62.29 | 9.8% |
| cpc | 133 | $8,977 | $58.29 | 2.5% |

**Revenue by country (top 7):**

| Country | Transactions | Revenue | AOV | Rev Share |
|---|---|---|---|---|
| United States | 1,940 | $159,830 | $70.60 | 44.3% |
| India | 406 | $34,864 | $72.78 | 9.7% |
| Canada | 363 | $32,774 | **$76.40** | 9.1% |
| United Kingdom | 137 | $11,395 | $69.06 | 3.2% |
| Spain | 107 | $7,649 | $62.19 | 2.1% |
| Japan | 70 | $5,752 | $73.74 | 1.6% |
| Germany | 72 | $5,288 | $65.28 | 1.5% |

**Business interpretation:** AOV is strikingly consistent across all devices ($67–70), which confirms that device type is not a driver of basket size — customers spend the same regardless of how they arrive.

Canada stands out with the highest AOV in the top 10 at $76.40 — 10% above the overall average — suggesting above-average willingness to pay. The question for the business is whether Canadian acquisition is being actively invested in, or whether this volume is arriving organically.

CPC's $58.29 AOV is 16% below the site average. Combined with a 0.98% conversion rate, this means paid search delivers both fewer buyers and lower-value buyers than every other channel. The investment case for auditing or pausing CPC is strong on both dimensions.

---

## 👤 New vs Returning User Analysis

| User Type | Sessions | Overall Conversion | S1→S2 | S2→S3 | S4→S5 | Purchases |
|---|---|---|---|---|---|---|
| New Users | 257,956 | 1.38% | 22.1% | 20.1% | 42.1% | 3,558 |
| Returning Users | 9,160 | **9.40%** | 47.6% | 25.3% | 68.1% | 861 |

**Conversion multiplier: 6.8× · Industry benchmark: 2–3×**

**Business interpretation:** This is the most strategically important finding in the entire project.

Returning users convert at 9.40% — which is **above** the 2–4% industry benchmark. The site, the checkout process, and the product work well for users who have a prior relationship with the brand. The problem is not product quality. The problem is that **95% of all traffic is new users who convert at 1.38%**, and there is almost no retention infrastructure to bring them back.

The 6.8× multiplier is far above the 2–3× industry benchmark. A gap this large indicates that new users are not being effectively nurtured into becoming returning users — they arrive, experience the site once, and leave without being captured into any retention loop.

**Note on the 114.5% anomaly:** Returning users showed a stage 3→4 rate exceeding 100% (more users reached begin_checkout than add_to_cart). This is a GA4 data model artefact — returning users with items persisted from a previous session's cart bypass the `add_to_cart` event in the new session and proceed directly to checkout. This is expected and correct behaviour, not a data error. Understanding why rates can exceed 100% in a funnel is an important analytical skill.

**Retention opportunity model:**

| Scenario | New Users Returned | Additional Purchases | Incremental Revenue |
|---|---|---|---|
| 1% of new users return | 2,580 | +242 | +$16,700 |
| 3% of new users return | 7,739 | +727 | +$50,300 |
| 5% of new users return | 12,898 | +1,212 | +$83,800 |

All figures per 3-month period, at 9.4% returning conversion rate and $69.14 AOV. No additional acquisition spend.

---

## ✅ Prioritised Recommendations

### 🔴 Priority 1 — Fix Checkout Abandonment (Immediate)

**Finding:** 54.5% checkout abandonment — 24 percentage points above the industry benchmark ceiling of 30%. Users who decided to buy are abandoning during the payment process.

**Root cause signals:** The drop is consistent across all devices, ruling out a platform-specific UX bug. The likely causes are: mandatory account creation, unexpected delivery cost appearing late in the flow, limited payment options, or a lengthy multi-step form.

**Recommended actions:**
- Introduce or surface guest checkout prominently
- Show total order cost (including delivery) before checkout begins
- Reduce form fields to the minimum required
- Add additional payment methods (PayPal, Apple Pay, Buy Now Pay Later)
- Implement progress indicators to reduce drop-off anxiety

**Revenue impact:** Recovering to the 25% benchmark = ~2,867 additional purchases = **~$198,000 incremental revenue per 3-month period.** No acquisition cost.

---

### 🟡 Priority 2 — Build a First-Party Retention Programme (Short Term)

**Finding:** Returning users convert at 9.4%, new users at 1.38%. With 95% new user traffic and no evidence of an email/loyalty programme, the business is acquiring customers once and losing them permanently.

**Root cause:** The CAC to LTV ratio is at risk. Every new customer that does not return represents acquisition spend with no second-period return. At 95% new user composition, the compounding cost is significant.

**Recommended actions:**
- Capture email at checkout with an opt-in incentive (10% off second order)
- Build a 3-email post-purchase sequence (delivery confirmation → product usage → return incentive at day 14)
- Test a loyalty point mechanic for repeat purchases
- A/B test account creation prompts after first purchase

**Revenue impact:** Moving 1% of new users into the returning pool = **~$16,700 per period** at current returning user rates. Scaling to 5% = ~$83,800. Compounding over 4 periods = **~$335,000 annually** from a programme that costs a fraction of that to build.

---

### 🟡 Priority 3 — Audit CPC and Investigate (data deleted) Channel (Short Term)

**Finding (CPC):** Paid search converts at 0.98% with a $58.29 AOV — the worst performance on both metrics of any measurable channel. The S2→S3 drop (17.8%) is the lowest of all channels, meaning users land on product pages but fail to add to cart — classic ad-to-landing-page mismatch.

**Finding ((data deleted)):** This unidentified channel converts at 4.0% across every funnel stage. It is the only channel hitting the industry benchmark and likely represents a high-intent, lower-volume source such as email, loyalty, or a specific partner.

**Recommended actions:**
- Audit active CPC campaigns: pause ad groups where cost-per-acquisition exceeds AOV
- Review ad copy for price and product promise accuracy vs landing page
- Work with the analytics team to identify and tag the `(data deleted)` source
- Once identified, build a scaling strategy for the highest-performing channel

**Revenue impact:** CPC matching organic conversion (1.19%) = 32 additional purchases = ~$2,200 per period. Identifying and scaling `(data deleted)` has an uncapped upside given its 4.0% conversion rate.

---

## 📈 Dashboard

An interactive HTML dashboard was built without external dependencies, covering four views:

- **Overview** — Full colour-coded purchase funnel, abandonment rate progress bars, user mix, and all three executive recommendations with financial impact
- **Channels** — Horizontal bar charts for conversion rate and AOV by channel, full data table with benchmark flags
- **Devices** — Device scorecards and stage-by-stage comparison across desktop, mobile, and tablet
- **New vs Returning** — Conversion comparison, funnel stage breakdown, and the retention opportunity model

> Open `funnel-dashboard.html` in any browser — no installation or internet connection required.

---

## 🧠 Key Analytical Skills Demonstrated

| Skill | Application |
|---|---|
| GA4 event-based schema | Constructing funnels from nested event data using UNNEST and COUNT DISTINCT |
| Funnel analysis | 5-stage purchase funnel with drop-off rates and cumulative conversion |
| Segmentation | Funnel broken by device, acquisition channel, and user type |
| Cohort identification | New vs returning user classification via `ga_session_number` event param |
| Data quality & cleaning | NULLIF protection, transaction_id filtering, date scoping, event audit gate |
| Anomaly interpretation | Explained >100% funnel rate as expected cross-session cart persistence |
| Revenue modelling | Quantified opportunity from checkout fix (~$198K) and retention programme (~$83K/period) |
| Benchmark application | Every metric compared to published e-commerce industry standards |
| Business communication | Findings framed as decisions, not descriptions — with quantified financial impact |

---

## 🗃️ Repository Structure
```
project-5-funnel-analysis/
│
├── README.md                  ← This file
├── funnel-dashboard.html      ← Interactive dashboard (open in browser)
│
└── sql/
    ├── 01_data_audit.sql
    ├── 02_full_funnel.sql
    ├── 03_funnel_by_device.sql
    ├── 04_funnel_by_channel.sql
    ├── 05_cart_abandonment.sql
    ├── 06_revenue_analysis.sql
    └── 07_new_vs_returning.sql
```

---

## 🔗 Full Portfolio

| # | Project | Dataset | Focus |
|---|---|---|---|
| 1 | Customer Retention & Cohort Analysis | UCI Online Retail (UK) | Monthly cohort retention, M1–M12 curves |
| 2 | RFM Segmentation & CLV | UCI Online Retail (UK) | RFM scoring, customer tier segmentation |
| 3 | Revenue & Product Performance | Olist Brazilian E-Commerce | 3-year revenue trends, seller and product analysis |
| 4 | Marketing Channel Performance & ROI | GA4 Merchandise Store (BigQuery) | Channel attribution, ROAS, session quality |
| **5** | **Conversion Funnel & Drop-off Analysis** | **GA4 Obfuscated Sample (BigQuery)** | **End-to-end funnel, abandonment, device and channel segmentation** |

---

*Analyst: Sanduni · Tools: BigQuery (Standard SQL) · GA4 · HTML/CSS · 2026*
