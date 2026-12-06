# 📊 Week 3: Portfolio Quality, Risk Triage & Continuous Improvement (Power BI)

**Program:** Job Ready Data Analyst Bootcamp — Brave Analytics (Week 3: Introduction to Power BI Module)  
**Tools & Techniques:** Microsoft Power BI Desktop, DAX Measures, Executive Dashboard Design, Root-Cause & Risk Analysis  
**Dataset:** Enterprise Project Management Portfolio (`4,000` Active Projects across 6 Domains: R&D, Construction, IT, Marketing, Manufacturing, Healthcare)  
**Deliverables Included:** Interactive Power BI File (`.pbix`), Executive Dashboard Export (`.pdf`), Full Dashboard Preview (`.png`)

---

## 👋 About This Project (My Journey, Learnings & Realizations)

As an engineering professional transitioning into Data Analytics, building this **Week 3 Power BI dashboard** was a major turning point in how I think about business intelligence.

The business brief placed us in the role of analysts reporting to the **Director for Quality & Continuous Improvement**, who needed a single executive view to answer three operational questions:
1. **How is our team of Project Managers performing?**
2. **Which projects are currently at risk—and where should Quality Assurance (QA) intervene first?**
3. **What operational factors actually drive projects to finish on time and on budget?**

### 💡 Key Learnings & Realizations From Building This Dashboard
* **Designing for Decisions, Not Decoration:** Early on, I realized that cramming every column from a 4,000-row dataset onto a page creates noise. Grouping the canvas into **three clear operational zones**—matching the Director's three exact questions—turned raw project records into a logical diagnostic story.
* **Isolating Confounding Variables (Complexity vs. Capability):** Coming from 18 years in engineering projects, my first question when seeing higher risk rates among Junior PMs was: *"Are Junior PMs failing because they're assigned harder projects, or because of governance gaps?"* Adding **Average Project Complexity (`6.1–6.2` across all four PM tiers)** to the scorecard proved that project difficulty was identical—confirming that **certification, workflow standardization, and change control discipline** were the true drivers of success.
* **Connecting Data to Actionable QA Triage:** A high-level risk percentage (`19% Critical Risk`) tells leadership *that* a problem exists, but adding a dynamic **Priority 1 Watchlist** sorted by budget exposure tells QA auditors *which exact project (`PROJ_1116` — `$3.42M` Construction)* to audit on Monday morning.

### Interactive Dashboard Preview
<img width="1396" height="791" alt="Portfolio_Quality_Dashboard_Preview" src="https://github.com/user-attachments/assets/75fa20f0-92c7-4f35-bef0-9d65081d46c1" />


---

## 📈 1. Executive Portfolio Baseline (`4,000` Active Projects)

| Portfolio KPI | Current Metric | Project Count / Scope | Operational Takeaway |
| :--- | :---: | :---: | :--- |
| **Total Portfolio Scope** | **4,000** | Active Projects | Full cross-departmental delivery portfolio |
| **On-Budget Rate** | **59%** | `2,359` Projects (`Utilization Rate ≤ 1.00`) | **41%** of active projects are currently trending over budget |
| **On-Schedule Rate** | **60%** | `2,415` Projects (`Schedule Pressure = 0`) | **40%** of active projects face schedule slippage |
| **Critical Risk (Priority 1)** | **19%** | `762` Projects (**`$1.01B` Budget Exposure**) | Immediate QA intervention required to prevent major overruns |
| **High Risk (Priority 2)** | **26%** | `1,036` Projects | Secondary watch tier vulnerable to scope creep |

---

## 🔍 2. Three-Zone Diagnostic Findings

### Zone 1: Project Manager Performance & Capability
* **4x Reduction in Critical Risk:** **Certified PMs** hold Critical risk down to **6%** (`52%` Low risk), whereas **Junior PMs** experience a **25%** Critical risk rate (`29%` of their total managed budget in Critical risk).
* **Equal Complexity Proves Governance Drives Results:** Across all four experience tiers (`Certified`, `Senior`, `Mid-level`, `Junior`), **Average Complexity sits at `6.1–6.2`**, while Junior PMs manage **twice the project volume** of Certified PMs (`848` vs. `424` projects)—highlighting a clear mentorship and workload-balancing opportunity.

| PM Experience Tier | Total Projects | Avg Complexity | Critical Risk Budget ($M) | Total Budget ($M) | Critical Budget % |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Certified PM** | 424 | 6.2 | $37M | $470M | **8%** |
| **Senior PM** | 1,388 | 6.2 | $339M | $1,573M | **22%** |
| **Mid-level PM** | 1,340 | 6.2 | $349M | $1,554M | **22%** |
| **Junior PM** | 848 | 6.1 | $286M | $975M | **29%** |

### Zone 2: Prioritization of Projects At-Risk (`$1.01B` Exposure)
* **Top At-Risk Domains by Budget:** Critical risk exposure is heavily concentrated in **R&D (`$366M` across 211 projects)**, **Construction (`$281M` across 153 projects)**, and **IT (`$235M` across 238 projects)**—accounting for **87.3% (`$882M`)** of all Critical risk dollars.
* **Requirement Volatility Spikes Risk:** Projects with **Volatile** requirements hit **26%** Critical risk, nearly double the **14%** Critical risk rate of projects with **Stable** scope.
* **Priority 1 Watchlist (Top Immediate QA Targets):** Surfaced the highest-budget Critical projects in active Execution/Monitoring—led by **`PROJ_1116` (`$3.42M` Construction, Execution phase, Junior PM)** and four additional multi-million-dollar Construction projects (`$2.93M–$3.23M`).

### Zone 3: Continuous Improvement Drivers (What Prevents Failure)
* **Organizational Process Maturity (`43%` -> `6%` Critical Risk):** Moving from **Ad-hoc** workflows (`43%` Critical risk, `4%` Low risk) to **Optimizing** workflows (`6%` Critical risk, `40%` Low risk) cuts Critical risk by more than **7x**.
* **Change Control Maturity (`35%` -> `5%` Critical Risk):** Enforcing **Advanced** change control reduces Critical risk to **5%** (`41%` Low risk), compared to **35%** Critical risk where no formal change control exists.

---

## 🎯 3. Recommended 30-Day Action Plan for Leadership

1. **Immediate QA Intervention on Priority 1 Watchlist:** Deploy senior QA auditors this week to the top six Watchlist projects—starting with **`PROJ_1116` (`$3.42M`)** and the active Construction projects in Execution—to stabilize scope and lock down change requests.
2. **PM Governance Guardrails:** Establish a stage-gate policy requiring a **Certified PM sponsor/reviewer** on any project exceeding **`$1M`** led by a Junior PM, while rebalancing Junior PM project counts.
3. **Mandate Change Control & Workflow Standardization:** Eliminate *Ad-hoc* workflows and *Zero-change-control* setups across **R&D, Construction, and IT**—the exact levers proven in the data to cut Critical risk from `35–43%` down to `5–6%`.

---

## 🛠️ Dashboard Features & Technical Implementation
* **Interactive Slicers:** Dynamic cross-filtering by `Project_Type`, `Project Phase`, `Risk Level`, and `Org_Process_Maturity` so department heads can isolate bottlenecks live during monthly quality reviews.
* **Color-Coded Risk Storytelling:** Consistent 4-tier semantic palette (`Green = Low`, `Blue = Medium`, `Amber = High`, `Red = Critical`) paired with action-oriented chart subtitles that state the takeaway upfront.
