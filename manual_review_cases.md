# Manual Review Cases — Ambiguous Retention Decisions

These 10 customers represent genuinely difficult cases where the standard segment label alone is insufficient to determine the right action. Each analysis is backed by their dataset profile.

---

## Case 1 — CUST00409 | Segment: High-Value but Unhappy

| Feature | Value |
|---|---|
| Recency | 58 days |
| Frequency | 7 orders |
| Monetary | ₹4,946 |
| Ticket Count | 3 |
| Avg Sentiment | -0.71 |
| Return Rate | 43% |
| Sessions (30d) | 11 |
| Campaign Clicks | 1 |
| Churn Label | Churned (next 60d) |

**Why it's non-obvious:** CUST00409 is still very active (11 sessions, bought 58 days ago) and spends a lot, yet has a deeply negative sentiment score and 43% return rate. They are engaging but clearly frustrated. A standard win-back offer would be wrong (they haven't left yet). A generic loyalty reward would ignore their complaints.

**Decision:** Proactive service recovery — assign to a customer success agent, investigate their 3 tickets (identify if it's product quality, delivery, or sizing), send a personalised resolution with a targeted store credit of ₹500. Do not send a discount coupon — address the root complaint first.

---

## Case 2 — CUST00904 | Segment: High-Value but Unhappy

| Feature | Value |
|---|---|
| Recency | -35 days (future-dated — very recent) |
| Frequency | 9 orders |
| Monetary | ₹6,238 |
| Ticket Count | 4 |
| Avg Sentiment | -0.78 |
| Return Rate | 44% |
| Sessions (30d) | 7 |
| Campaign Clicks | 2 |
| Churn Label | Not churned |

**Why it's non-obvious:** This is one of the highest-spending customers (₹6,238) who is currently NOT predicted to churn yet, but has the worst sentiment score of any frequent buyer. They are still purchasing despite being deeply unhappy — a fragile loyalty that can break suddenly. Standard models might label them "safe."

**Decision:** Do not wait for churn signal. Initiate a VIP service review immediately. Schedule a proactive callback or priority chat. Offer a satisfaction guarantee on their next order. The cost of losing a ₹6,238 customer is far higher than a ₹1,000 service-recovery gesture now.

---

## Case 3 — CUST00018 | Segment: At-Risk

| Feature | Value |
|---|---|
| Recency | 111 days |
| Frequency | 1 order |
| Monetary | ₹329 |
| Ticket Count | 0 |
| Return Rate | 0% |
| Sessions (30d) | 3 |
| Campaign Clicks | 2 |
| Churn Label | Churned |

**Why it's non-obvious:** At-Risk implies a previously engaged buyer going silent, but CUST00018 only ordered once. They have no complaints, no returns, and are actively clicking campaigns and browsing (3 sessions, 2 clicks in the last 30 days). The churn label says "churned" but their digital behaviour says "considering a return."

**Decision:** Do NOT treat as classic at-risk. Send a "discover more" campaign showcasing their preferred category with a first-repurchase 10% incentive. Their engagement signals make them a good candidate for second-purchase conversion, not a win-back campaign.

---

## Case 4 — CUST00045 | Segment: At-Risk

| Feature | Value |
|---|---|
| Recency | 96 days |
| Frequency | 1 order |
| Monetary | ₹414 |
| Ticket Count | 0 |
| Return Rate | 0% |
| Sessions (30d) | 6 |
| Campaign Clicks | 1 |
| Churn Label | Churned |

**Why it's non-obvious:** Similar to CUST00018 — single order, no issues, but 6 sessions and active. The 96-day gap is concerning, but the ongoing engagement is encouraging. Classified as "At-Risk" mechanically, but behaviour says "window shopping."

**Decision:** A/B test this customer against a control. Variant A: personalised restock nudge ("products similar to your last order"). Variant B: abandoned cart recovery flow. Do not lead with a discount — test whether content alone can convert.

---

## Case 5 — CUST00020 | Segment: Dormant

| Feature | Value |
|---|---|
| Recency | 368 days |
| Frequency | 3 orders |
| Monetary | ₹4,488 |
| Ticket Count | 1 |
| Avg Sentiment | -0.95 |
| Return Rate | 0% |
| Sessions (30d) | 0 |
| Churn Label | Churned |

**Why it's non-obvious:** Dormant with high historical spend (₹4,488) and no returns, but the one support ticket has an extremely negative sentiment (-0.95). The customer likely left due to a bad service experience, not product dissatisfaction. Standard dormant treatment (win-back discount) misses the real reason.

**Decision:** Look up the ticket details. If the issue was delivery or customer service, a personalised apology email from the brand + a meaningful gesture (₹750 store credit, free priority shipping) is warranted before any promotional offer. If no response within 30 days, sunset. Do not invest beyond one high-quality attempt.

---

## Case 6 — CUST00159 | Segment: Dormant

| Feature | Value |
|---|---|
| Recency | 474 days |
| Frequency | 2 orders |
| Monetary | ₹3,714 |
| Ticket Count | 0 |
| Avg Sentiment | 0.0 |
| Return Rate | 0% |
| Sessions (30d) | 0 |
| Loyalty Tier | Silver |
| Churn Label | Churned |

**Why it's non-obvious:** 474 days dormant — almost completely lapsed. However, ₹3,714 across only 2 orders = ₹1,857 average order value, no complaints, Silver loyalty tier. This was a high-value, problem-free customer who simply stopped. Unknown reason for lapse.

**Decision:** A single well-crafted "We haven't seen you in a while" email with a compelling reason to return (new product line in their preferred category + 15% welcome-back). Worth one attempt given historical AOV. If no response in 45 days, mark as sunset and remove from active campaigns.

---

## Case 7 — CUST00019 | Segment: New Customers

| Feature | Value |
|---|---|
| Recency | -26 days (very recent) |
| Frequency | 3 orders |
| Monetary | ₹2,719 |
| Ticket Count | 0 |
| Return Rate | 0% |
| Avg Discount | 13% |
| Sessions (30d) | 5 |
| Campaign Clicks | 1 |
| Loyalty Tier | Gold |
| Churn Label | Not churned |

**Why it's non-obvious:** Labelled "New Customer" due to low frequency score, but this customer has already bought 3 times, spent ₹2,719, has Gold tier status, and is not churning. They look more like an emerging loyal customer than a new one.

**Decision:** Move this customer to the Loyal Customer treatment track immediately. Enrol them in the loyalty points boost programme. Assign personalised category recommendations based on their 3-order history. Do not send a "first-purchase" onboarding email — it would feel tone-deaf for a Gold member with 3 orders.

---

## Case 8 — CUST00027 | Segment: New Customers

| Feature | Value |
|---|---|
| Recency | -46 days |
| Frequency | 2 orders |
| Monetary | ₹2,666 |
| Ticket Count | 1 |
| Avg Sentiment | -0.13 |
| Return Rate | 50% |
| Avg Discount | 29% |
| Sessions (30d) | 11 |
| Campaign Clicks | 2 |
| Churn Label | Not churned |

**Why it's non-obvious:** Very high potential (₹2,666 in just 2 orders, 11 sessions, active clicker) but 50% return rate on only 2 orders. One return out of two orders suggests a product fit issue, not a habitual returner. The slight negative sentiment confirms mild dissatisfaction.

**Decision:** Trigger a post-return survey immediately. Identify what went wrong (sizing, product quality, colour mismatch). Use their response to personalise the next recommendation. Offer a "we'll get it right" 10% next order + free returns on their third order. Don't treat as churn risk yet — they're still highly engaged.

---

## Case 9 — CUST00139 | Segment: Loyal Customers

| Feature | Value |
|---|---|
| Recency | -47 days |
| Frequency | 4 orders |
| Monetary | ₹3,009 |
| Ticket Count | 2 |
| Avg Sentiment | -0.71 |
| Return Rate | 0% |
| Sessions (30d) | 5 |
| Campaign Clicks | 0 |
| Churn Label | Not churned |

**Why it's non-obvious:** Loyal Customer metrics (4 orders, ₹3,009, no returns, purchased recently) but sentiment of -0.71 across 2 tickets is deeply negative. Yet they are predicted NOT to churn. This suggests a customer who complains but keeps buying — perhaps due to lack of alternatives or habit.

**Decision:** Do not assume loyalty is safe. The negative sentiment is a leading indicator that churn risk is building. Initiate a service check-in (not a promotional email). Escalate their open/past tickets if unresolved. Offer a loyalty tier review to acknowledge their continued commitment despite issues.

---

## Case 10 — CUST00278 | Segment: Loyal Customers

| Feature | Value |
|---|---|
| Recency | 69 days |
| Frequency | 4 orders |
| Monetary | ₹2,768 |
| Ticket Count | 2 |
| Avg Sentiment | -0.23 |
| Return Rate | 0% |
| Sessions (30d) | 7 |
| Campaign Clicks | 0 |
| Churn Label | Churned (next 60d) |

**Why it's non-obvious:** This customer is labelled Loyal (4 orders, ₹2,768, 7 recent sessions, 69 days recency) but the churn model says they will churn in 60 days. The 69-day gap is meaningful — they haven't bought in over 2 months despite browsing. Two tickets with negative sentiment are the warning signs.

**Decision:** This customer needs treatment from the At-Risk playbook despite the Loyal segment label. Send a personalised re-engagement offer (not a generic newsletter) within 14 days. Reference their purchase history specifically. Offer priority support on their next order. The churn signal overrides the segment classification here — act on the predictive label.

---

*Note: All decisions above prioritise service recovery before discounts, and respect the customer's current engagement signals rather than applying a one-size-fits-all retention template.*
