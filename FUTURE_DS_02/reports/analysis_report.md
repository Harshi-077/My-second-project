# Customer Retention & Churn Analysis
Future Interns • Task 02 | IBM Telco Customer Churn sample

## Executive summary
A subscription customer snapshot with 7,043 unique customers. The analysis retains all customers, resolves eleven blank TotalCharges entries for zero-tenure customers with an explicit zero-accrual assumption, and adds ChurnFlag and TenureBand.

| KPI | Value |
|---|---:|
| Customers | 7,043 |
| Churned | 1,869 |
| Retained | 5,174 |
| Churned share | 26.54% |
| Retained share | 73.46% |
| Mean observed tenure | 32.37 months |
| Mean monthly charge | $64.76 |
| Monthly charges of churned customers | $139,130.85 |

## Contract cohort analysis
| Segment | Customers | Churned | Churn share |
|---|---:|---:|---:|
| Month-to-month | 3,875 | 1,655 | 42.71% |
| One year | 1,473 | 166 | 11.27% |
| Two year | 1,695 | 48 | 2.83% |

## Tenure band analysis
| Segment | Customers | Churned | Churn share |
|---|---:|---:|---:|
| 0–6 | 1,481 | 784 | 52.94% |
| 7–12 | 705 | 253 | 35.89% |
| 13–24 | 1,024 | 294 | 28.71% |
| 25–48 | 1,594 | 325 | 20.39% |
| 49–72 | 2,239 | 213 | 9.51% |

## Key findings and retention actions
1. Overall churned share is 26.54% (1,869 of 7,043 customers). Month-to-month customers have 42.71% churn (1,655/3,875), versus 2.83% on two-year contracts. Offer optional longer-term plans and test retention outcomes.
2. Customers with 0–6 months observed tenure have 52.94% churn (784/1,481). Churned customers average 17.98 months versus 37.57 for retained customers. Improve onboarding and conduct early service check-ins.
3. Fiber-optic customers show 41.89% churn; DSL customers show 18.96%. Investigate service experience and price-plan fit. Compare support within comparable services before selecting an intervention.
4. Among internet-service customers, those without technical support have 41.64% churn versus 15.17% with support. Test easy-access support and security onboarding. These are associations and not proof that support prevents churn.
5. Electronic-check users show 45.29% churn; automatic credit-card users show 15.24%. Investigate payment friction and offer opt-in billing alternatives.
6. Churned customers have monthly charges totaling $139,130.85. This is the sum of recorded monthly charges for customers who churned, not verified monthly recurring revenue lost. Track actual churn dates, billing and reason codes to estimate lost recurring revenue.

## Proposed evaluation plan
| Action | Measurement |
|---|---|
| New customer onboarding and check-ins | 30/90-day churn and support resolution |
| Optional longer-term offers | Incremental retention and discount cost against control |
| Internet support improvements | Complaint resolution, churn by service type |
| Payment changes | Payment failures and voluntary churn by method |

## Visual evidence
![Status](../images/01_customer_status.png)
![Contract and tenure cohorts](../images/02_contract_tenure.png)
![Associated service and billing features](../images/03_retention_drivers.png)
![Lifetime and charges](../images/04_lifetime_patterns.png)

## Limitations
The dataset is a fictional telecom sample and cross-sectional; segment shares are not period-based churn rates. Cohorts are based on contract and tenure rather than actual signup dates. Active customers' final lifetime is unobserved, and charges are not profit. There is no recorded reason for churn, so associations are not causal. Collect dated subscriptions, account events and reason codes; evaluate interventions experimentally.

Source: https://github.com/IBM-Labs/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv
