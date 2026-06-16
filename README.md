# QuickBite Delivery Co. — End-to-End SQL & Power BI Solution
### Enterprise Relational Database Design ➔ SQL Scripting ➔ Data-Driven Storytelling

---

## 🏢 Company Profile & Operational Challenge

**QuickBite Delivery Co.** is a food delivery startup operating across three primary regional hubs in Pakistan: **Karachi, Lahore, and Islamabad**. After experiencing a highly successful launch phase across the first ten months of operation, the corporate leadership noticed severe macro performance declines:
* **Revenue Decline:** Monthly revenue yields have taken continuous downward hits (specifically with November metrics tracking behind October performance).
* **Customer Retention Attrition:** Negative public review trends are spiking across social channels.
* **Operational Blind Spots:** Core performance indicators were previously compiled manually across separate flat spreadsheets, leaving management completely blind to systemic distribution and restaurant bottlenecks.

### Your Analytical Mandate:
1. **Relational Database Engineering:** Translate chaotic multi-source tabular worksheets into a structured, highly optimized third-normal form (3NF) SQL database schema.
2. **Data Seed Execution:** Ingest and populate relational rows to simulate real-world e-commerce transactional flows.
3. **Advanced SQL Diagnostic Audits:** Build and run logical validation scripts to expose exactly what operational faults are dropping profit margins.
4. **Interactive BI Visual Storytelling:** Construct an enterprise-level Power BI dashboard mapping clear answers directly to executive questions.

---

## 🚨 Diagnostic Auditing: Operational Bottlenecks Uncovered

Before connecting data to visual displays, deep database queries isolate several key vulnerabilities draining business health:

| System Anomaly Identified | Target Metric Exposed | Root Business Impact |
| :--- | :--- | :--- |
| **High Order Cancellation Rate** | **~33.0%** of total orders end in cancellation. | Extreme profit drain; standard operational baseline models dictate a safe threshold **under 8%**. |
| **Partner Failure: FastBurger** | **70.0%** cancellation rate over historical records. | Primarily driven by recurring "Restaurant not ready" flags. |
| **Partner Failure: Spice Garden** | **50.0%** cancellation rate over historical records. | Continuous customer drop-offs caused by unexpected delays. |
| **Distribution Bottleneck: Ahmed Khan** | Average delivery duration tracks at **60 mins**. | Doubles initial promised consumer time expectations of **30 mins**. |
| **Geographic Risk Focus** | **Karachi** regional division | Acts as the main hub generating cancellation logs. |

---

## 📁 Repository Schema Layout

The repository files are organized sequentially to establish a reproducible analytical sandbox:

```text
quickbite_project/
│
├── QuickBite_Delivery.sql # Consolidated master schema files
├── QuickBite Delivery project.pbix  # Part 4: Dynamic dashboard semantic layer and visuals
├── quickbite_sql_powerbi_project.md #contains all information in detailed about the project.
└── README.md                 # System orientation document# QuickBite-Delivery-Co.-SQL-Power-BI-Project
