# Target State Architecture: Cognitive Business Intelligence System

**Date:** 2025-10-28
**Vision:** Function as a senior data analyst capable of answering complex, multi-domain business questions with statistical rigor and business context.

## Design Philosophy

### Three-Layer Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INTERFACE LAYER                      │
│              "Why did profit margin compress?"               │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                  LAYER 3: ORCHESTRATION                      │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │       Strategic Analyst Agent                       │    │
│  │  • Question decomposition                          │    │
│  │  • Multi-source orchestration                      │    │
│  │  • Synthesis & narrative generation                │    │
│  │  • Executive summary creation                      │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
└──────────────────┬──────────────────┬──────────────────────┘
                   │                  │
        ┌──────────▼────────┐  ┌─────▼──────────┐
        │                   │  │                 │
┌───────▼──────────────┐    │  │  ┌──────────────▼──────────┐
│  LAYER 2: METHODS    │    │  │  │  BUSINESS CONTEXT       │
│                      │    │  │  │                         │
│  Business Analytics  │    │  │  │  Memory MCP             │
│  Skill               │    │  │  │  Knowledge Graph        │
│  • Statistical       │◄───┼──┼──┤  • Strategic priorities │
│  • Time series       │    │  │  │  • Benchmarks           │
│  • Segmentation      │    │  │  │  • Causal relationships │
│  • Forecasting       │    │  │  │  • Historical learnings │
│  • Variance analysis │    │  │  │  • Decision frameworks  │
└──────────────────────┘    │  │  └─────────────────────────┘
                            │  │
┌───────────────────────────▼──▼──────────────────────────────┐
│              LAYER 1: DOMAIN EXPERTISE                       │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐       │
│  │ QuickBooks  │  │ Salesforce  │  │   Aloha      │       │
│  │   Skill     │  │    Skill    │  │   Skill      │       │
│  │             │  │             │  │              │       │
│  │ • Schemas   │  │ • Schemas   │  │ • Schemas    │       │
│  │ • Rules     │  │ • Rules     │  │ • Rules      │       │
│  │ • KPIs      │  │ • KPIs      │  │ • KPIs       │       │
│  └──────┬──────┘  └──────┬──────┘  └──────┬───────┘       │
│         │                │                │               │
└─────────┼────────────────┼────────────────┼───────────────┘
          │                │                │
┌─────────▼────────────────▼────────────────▼───────────────┐
│                  DATA SOURCE LAYER                         │
│                                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │  MSSQL   │  │ Power BI │  │  Excel   │  │  Other   │ │
│  │   MCP    │  │   MCP    │  │   MCP    │  │   MCPs   │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
└────────────────────────────────────────────────────────────┘
```

## Component Details

### Layer 3: Strategic Analyst Agent (NEW)

**Purpose:** Top-level orchestrator that decomposes complex questions and synthesizes insights.

**Capabilities:**
1. **Question Decomposition**
   - Parse natural language business questions
   - Identify required data sources
   - Determine analytical methods needed
   - Map to appropriate domain skills

2. **Multi-Source Orchestration**
   - Route sub-queries to domain skills
   - Coordinate data retrieval across systems
   - Manage dependencies between analyses
   - Handle failures and data quality issues

3. **Analytical Synthesis**
   - Apply statistical methods from Layer 2
   - Combine results from multiple domains
   - Identify correlations and patterns
   - Generate insights from raw data

4. **Business Contextualization**
   - Retrieve relevant context from Memory MCP
   - Apply industry benchmarks
   - Reference strategic priorities
   - Incorporate historical learnings

5. **Narrative Generation**
   - Create executive summaries
   - Structure findings logically
   - Highlight key insights
   - Provide actionable recommendations

**Invocation:** `/analyze [complex question]` or automatically for multi-domain queries

**Example Flow:**
```
User: "Why did profit margin compress last quarter despite revenue growth?"

Strategic Analyst Agent:
1. Decompose:
   - Revenue trend → QuickBooks Skill
   - Cost structure → QuickBooks Skill
   - Margin calculation → Business Analytics Skill
   - Variance analysis → Business Analytics Skill

2. Retrieve Context:
   - Memory MCP: Check for known seasonality
   - Memory MCP: Historical margin benchmarks
   - Memory MCP: Strategic initiatives in flight

3. Execute:
   - QuickBooks: Fetch P&L data
   - Analytics: Calculate period-over-period changes
   - Analytics: Decompose margin variance (price vs volume vs mix)

4. Synthesize:
   - COGS increased 15% vs revenue +10%
   - Vendor price increases in specific categories
   - Within strategic plan tolerance

5. Recommend:
   - Monitor supplier contracts
   - Consider alternative vendors
   - Track specific cost categories closely
```

---

### Layer 2: Business Analytics Skill (NEW)

**Purpose:** Database-agnostic analytical methods library referenced by all domain skills.

**Capabilities:**

#### 1. Statistical Analysis
- **Correlation Analysis:** Pearson, Spearman, identify relationships
- **Regression:** Linear, multiple, predict outcomes
- **Hypothesis Testing:** t-tests, ANOVA, validate assumptions
- **Distribution Analysis:** Mean, median, std dev, percentiles

#### 2. Time Series Analysis
- **Trend Analysis:** Moving averages, exponential smoothing
- **Seasonality Detection:** Identify recurring patterns
- **Forecasting:** Linear projection, ARIMA basics
- **Change Point Detection:** Identify significant shifts

#### 3. Cohort & Segmentation
- **Cohort Analysis:** Track groups over time
- **RFM Segmentation:** Recency, Frequency, Monetary
- **Clustering:** Group similar entities
- **Comparative Analysis:** Benchmark across segments

#### 4. Variance Analysis
- **Budget vs Actual:** Identify deviations
- **Waterfall Analysis:** Decompose changes
- **Mix/Rate/Volume:** Break down revenue/cost changes
- **Bridge Analysis:** Explain period-over-period changes

#### 5. Performance Metrics
- **Growth Rates:** CAGR, MoM, YoY calculations
- **Efficiency Ratios:** Productivity, utilization
- **Index Calculations:** Baseline comparison
- **Benchmarking:** Industry standard comparison

#### 6. Data Quality & Validation
- **Outlier Detection:** Identify anomalies
- **Completeness Checks:** Missing data analysis
- **Consistency Validation:** Cross-reference checks
- **Reasonableness Tests:** Sanity checks

**Storage:** `~/.claude/skills/business-analytics.md`

**Invocation:** Referenced automatically by other skills/agents, not directly called

---

### Layer 2: Business Context Knowledge Base (NEW)

**Purpose:** Centralized repository for YOUR company's institutional knowledge.

**Stored in Memory MCP as Knowledge Graph:**

#### Entities:
- **Metrics:** "Cash Conversion Cycle", "Customer Acquisition Cost"
- **Data Sources:** "QuickBooks", "Salesforce", "Aloha POS"
- **Business Processes:** "Month-end close", "Sales pipeline review"
- **Vendors/Partners:** "Vendor X", "Client Y"
- **Products/Services:** "Product A", "Service B"
- **Teams/People:** "Sales Team", "Finance Department"

#### Relations:
- "AR Days" → `affects` → "Cash Conversion Cycle"
- "Vendor X" → `increases_prices_in` → "Q4"
- "Product A" → `sold_by` → "Sales Team East"
- "Sales Team East" → `has_higher` → "Close Rate"

#### Observations:
- On "Vendor X": "Q4 2024 - Always increases prices 10-15% in Q4"
- On "Cash Conversion Cycle": "Target: <45 days, Alert: >60 days"
- On "Sales Team East": "Specializes in Product A, 25% higher close rate"
- On "Month-end close": "Takes 5 days, bottleneck is AP reconciliation"

#### Decision Frameworks:
- "If AR Days > 45, investigate top 10 customers immediately"
- "If inventory turnover < 8, review slow-moving SKUs"
- "If gross margin < 30%, escalate to CFO"

**Management:**
- Automatically populated via feedback loops
- Manually curated for strategic priorities
- Version controlled via exports
- Auditable history

---

### Layer 1: Domain Skills (Enhanced)

#### QuickBooks Financial Analysis Skill (Enhanced)
**Current:** Already excellent
**Enhancements:**
- References Business Analytics skill for statistical methods
- Contributes financial context to Business Context KB
- Coordinates with other domain skills via Strategic Analyst

#### Salesforce Sales Analysis Skill (NEW)
**Purpose:** Sales performance, pipeline, customer analytics

**Knowledge:**
- Salesforce schema (Accounts, Opportunities, Contacts, etc.)
- Sales KPIs (Close rate, pipeline velocity, CAC, LTV)
- Sales business rules (opportunity stages, qualification criteria)
- Common sales queries (pipeline by stage, win/loss analysis)

**Capabilities:**
- Sales performance analysis
- Pipeline health metrics
- Customer segmentation
- Win/loss pattern identification

**Storage:** `~/.claude/skills/salesforce-sales.md`

#### Aloha Operations Analysis Skill (NEW)
**Purpose:** Operational metrics, efficiency, execution analytics

**Knowledge:**
- Aloha schema (Orders, Items, Employees, Locations)
- Operations KPIs (order volume, avg ticket, labor efficiency)
- Operational business rules (shift schedules, location hierarchies)
- Common operations queries (sales by location, employee performance)

**Capabilities:**
- Operational efficiency analysis
- Location performance comparison
- Labor productivity metrics
- Product mix analysis

**Storage:** `~/.claude/skills/aloha-operations.md`

---

## Information Flow

### Example: Complex Multi-Domain Question

**User Question:** "Are our high-performing sales reps correlated with specific product categories, and how does that impact our cash conversion cycle?"

**Flow:**

```
1. Strategic Analyst Agent receives question
   ├─ Identifies domains: Sales + Finance + Operations
   ├─ Identifies methods: Correlation, Segmentation, Financial metrics
   └─ Checks Business Context KB for related learnings

2. Data Retrieval Phase
   ├─ Salesforce Skill → Get rep performance data
   │   └─ SQL Query Builder → Construct query
   │       └─ Execute via MSSQL MCP
   │
   ├─ Aloha Skill → Get product category sales
   │   └─ SQL Query Builder → Construct query
   │       └─ Execute via MSSQL MCP
   │
   └─ QuickBooks Skill → Get AR/AP data for CCC calculation
       └─ SQL Query Builder → Construct query
           └─ Execute via MSSQL MCP

3. Analytical Phase
   ├─ Business Analytics Skill: Correlation analysis
   │   └─ "Rep performance vs Product category" → r=0.72 (strong)
   │
   ├─ Business Analytics Skill: Segmentation
   │   └─ Segment reps by product specialization
   │
   └─ QuickBooks Skill: Calculate CCC by customer segment
       └─ Business Analytics Skill: Compare across segments

4. Contextualization Phase
   └─ Memory MCP retrieval:
       ├─ "Product A typically has 30-day payment terms"
       ├─ "Product B customers pay faster (avg 18 days)"
       └─ "Sales Team East specializes in Product A"

5. Synthesis Phase
   Strategic Analyst generates:

   FINDINGS:
   • Strong correlation (r=0.72) between reps selling Product B and performance
   • Product B specialists have 22% higher close rates
   • Product B customers pay 40% faster (18 vs 30 days)
   • This reduces CCC from 48 to 31 days for these customers

   INSIGHT:
   • Product mix directly impacts cash flow via payment behavior
   • Rep specialization creates dual benefit: higher sales + faster cash

   RECOMMENDATION:
   • Train more reps on Product B
   • Incentivize Product B sales in compensation plan
   • Target customers similar to existing Product B buyers
   • Expected impact: 15-20% CCC improvement if Product B grows to 40% of mix

6. Feedback Loop
   ├─ User confirms findings
   ├─ Strategic Analyst stores in Memory MCP:
   │   ├─ Entity: "Product B" → Observation: "Customers pay 40% faster"
   │   ├─ Relation: "Product B" → "improves" → "Cash Conversion Cycle"
   │   └─ Relation: "Sales Team East" → "specializes_in" → "Product B"
   └─ Learning persists for future analyses
```

---

## Key Principles

### 1. Separation of Concerns
- **Domain Skills** = "What data exists and what it means in that domain"
- **Analytics Skill** = "How to analyze data regardless of domain"
- **Business Context** = "What matters to OUR business specifically"
- **Strategic Analyst** = "How to combine everything to answer complex questions"

### 2. Composability
- Each component is independent
- Clear interfaces between layers
- Skills/agents reference each other via defined protocols
- New domains add as new skills without changing analytics

### 3. Learning System
- Every analysis generates learnings
- Learnings stored in structured format (Knowledge Graph)
- Future analyses leverage accumulated knowledge
- System gets smarter over time

### 4. Progressive Enhancement
- Start simple, add sophistication incrementally
- Architecture supports evolution
- New analytical methods slot into existing framework
- Business context accumulates naturally

---

## Advanced Capabilities (Future)

### Proactive Intelligence
- **Anomaly Detection:** Auto-alert on unusual patterns
- **Predictive Alerts:** "AR Days trending toward threshold"
- **Automated Insights:** Daily/weekly executive briefs
- **Smart Notifications:** Context-aware alerts

### Conversational Analytics
- **Follow-up Questions:** "Dig deeper into that finding"
- **What-if Scenarios:** "What if we grew Product B by 20%?"
- **Comparative Queries:** "How does this compare to last year?"
- **Drill-down Navigation:** Natural conversation through data

### Advanced Forecasting
- **Multi-variate Models:** Combine multiple factors
- **Machine Learning Integration:** Pattern recognition
- **Scenario Planning:** Model different futures
- **Sensitivity Analysis:** Understand key drivers

### Automated Reporting
- **Scheduled Reports:** Regular executive summaries
- **Dynamic Dashboards:** Real-time metric tracking
- **Natural Language Reports:** Written analysis, not just numbers
- **Customizable Views:** Role-based perspectives

---

## Success Metrics

### System Performance
- **Response Quality:** % of questions answered completely
- **Response Time:** Avg time to answer complex questions
- **Data Coverage:** % of available data sources integrated
- **Learning Rate:** # of new insights stored per week

### User Value
- **Question Complexity:** Trend toward more sophisticated questions
- **User Confidence:** Self-reported trust in analysis
- **Decision Impact:** Analyses that influenced business decisions
- **Time Savings:** vs manual analysis

### Technical Health
- **Uptime:** Data source availability
- **Accuracy:** Validation against manual analysis
- **Context Depth:** # of entities/relations in Knowledge Graph
- **Skill Utilization:** Which skills/agents used most

---

## Next Steps

See `03-implementation-roadmap.md` for phased delivery plan.
