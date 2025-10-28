# Phase 1 Detailed Scope: QuickBooks Financial Analysis Excellence

**Duration:** 3 weeks (extended from 2 weeks to ensure quality)
**Primary Goal:** Answer the 5 priority financial questions with excellent insight quality
**Success Metric:** User rates analysis quality 4+ out of 5

---

## Priority Use Cases (What We're Building For)

### 1. Overhead Analysis
**User Question:** "What is my overhead by company, by division (where applicable)?"

**Requirements:**
- Calculate total overhead for each company (Roof Squad, Work Ninjas)
- Break down by division (if divisions exist in company structure)
- Identify biggest overhead contributors (top 5-10 expense categories)
- Show historical trends (6-12 months)
- Period-over-period comparison (MoM, YoY)

**Sample Output:**
```
OVERHEAD ANALYSIS - October 2024

ROOF SQUAD:
Total Overhead: $125,000
By Division:
  - Residential: $75,000 (60%)
  - Commercial: $50,000 (40%)

Top Contributors:
  1. Salaries & Wages: $45,000 (36%)
  2. Rent & Utilities: $18,000 (14%)
  3. Insurance: $15,000 (12%)
  4. Marketing: $12,000 (10%)
  5. Professional Services: $10,000 (8%)

Trend (Last 6 Months):
  - May: $110K, Jun: $115K, Jul: $118K, Aug: $120K, Sep: $122K, Oct: $125K
  - Increasing 2.5% per month on average
  - Primary driver: Salaries (added 2 FTEs in July)

WORK NINJAS:
Total Overhead: $95,000
[Similar breakdown]

COMPARISON:
Roof Squad overhead: 18% higher than Work Ninjas
Key difference: Work Ninjas has lower rent costs (shared office space)
```

**Analytics Needed:**
- Descriptive statistics (totals, percentages)
- Trend analysis (growth rates, moving averages)
- Ranking (top contributors)
- Variance analysis (period-over-period)

---

### 2. Gross Margin Analysis
**User Question:** "What's my gross margin? How is it trending?"

**Requirements:**
- Calculate current gross margin % for each company
- Show historical trend (monthly for past 12 months)
- Compare to target/benchmark (retrieve from Memory MCP)
- Variance analysis vs prior period
- Identify drivers of margin changes

**Sample Output:**
```
GROSS MARGIN ANALYSIS - Q3 2024

ROOF SQUAD:
Current Gross Margin: 37.2%
  - Revenue: $850,000
  - COGS: $534,000
  - Gross Profit: $316,000

vs Target (35%): +2.2 points FAVORABLE
vs Q2 2024 (38.1%): -0.9 points UNFAVORABLE

Trend (Last 12 Months):
Jan: 36%, Feb: 36.5%, Mar: 37%, Apr: 37.5%, May: 38%, Jun: 38.1%
Jul: 37.8%, Aug: 37.5%, Sep: 37.2%

Interpretation:
- Margin peaked in June (38.1%), now declining
- Still above target, but trending downward
- Recommend: Investigate COGS increases in Q3

COGS Breakdown:
  - Materials: $320,000 (60% of COGS) - UP 8% vs Q2
  - Labor: $214,000 (40% of COGS) - UP 3% vs Q2
  - Driver: Material costs increasing faster than revenue

WORK NINJAS:
Current Gross Margin: 41.5%
[Similar analysis]

COMPARISON:
Work Ninjas has 4.3 points higher margin
Key difference: Better vendor pricing on materials
```

**Analytics Needed:**
- Margin calculation
- Time series trend analysis
- Variance decomposition (what drove the change?)
- Component breakdown (materials vs labor)

---

### 3. Top Movers Analysis
**User Question:** "What are my top movers by account, division, and customer?"

**Requirements:**
- Identify accounts (GL codes) with biggest $ changes
- Identify divisions with biggest $ changes
- Identify customers with biggest $ changes
- Show both absolute change and % change
- Rank top 10 movers (both increases and decreases)

**Sample Output:**
```
TOP MOVERS - September vs August 2024

ROOF SQUAD - BY ACCOUNT:
Top Increases:
  1. Revenue: +$45,000 (+12%) - Commercial contracts ramping up
  2. Materials Expense: +$18,000 (+15%) - Price increases from suppliers
  3. Sales & Marketing: +$8,000 (+40%) - Digital ad campaign launched

Top Decreases:
  1. Labor Costs: -$5,000 (-3%) - One installer on leave
  2. Office Supplies: -$2,000 (-25%) - Bulk purchase in August
  3. Travel & Entertainment: -$1,500 (-30%) - Fewer site visits

ROOF SQUAD - BY DIVISION:
  - Residential: +$15,000 (+8%)
  - Commercial: +$30,000 (+25%) ← Biggest mover

ROOF SQUAD - BY CUSTOMER:
Top Revenue Increases:
  1. ABC Property Management: +$22,000 (new contract)
  2. XYZ Builders: +$12,000 (project expansion)
  3. 123 HOA: +$8,000 (seasonal work)

[Similar for Work Ninjas]
```

**Analytics Needed:**
- Variance calculation (absolute and %)
- Ranking and sorting
- Outlier detection (unusually large movements)
- Distribution analysis (quartiles)

---

### 4. Unit Economics
**User Question:** "What are my unit economics?"

**Requirements:**
- Define "unit" appropriately (per job, per customer, per square foot, etc.)
- Calculate revenue per unit
- Calculate cost per unit (COGS and overhead)
- Calculate profit/margin per unit
- Trend analysis of unit economics over time

**Sample Output:**
```
UNIT ECONOMICS - Q3 2024
(Unit = Completed Job)

ROOF SQUAD:
Average Revenue per Job: $4,250
Average COGS per Job: $2,670
  - Materials: $1,600
  - Labor: $1,070
Average Gross Profit per Job: $1,580 (37.2% margin)

Overhead Allocation per Job: $625
  (Total overhead $125K / 200 jobs in quarter)

Net Profit per Job: $955 (22.5% net margin)

Trend (Quarterly):
Q1 2024: Revenue/job=$4,100, Margin=38%, Net profit/job=$980
Q2 2024: Revenue/job=$4,200, Margin=38.1%, Net profit/job=$1,010
Q3 2024: Revenue/job=$4,250, Margin=37.2%, Net profit/job=$955

Interpretation:
- Revenue per job growing (+3.7% vs Q1)
- But profitability declining (-2.6% vs Q2)
- Margin compression due to material cost increases
- Overhead per job relatively stable

WORK NINJAS:
Average Revenue per Job: $3,800
Average Net Profit per Job: $1,140 (30% net margin)
← Better profitability per job despite lower revenue

INSIGHT:
Work Ninjas has superior unit economics despite lower price point
Key factor: Lower overhead allocation per job (higher volume)
```

**Analytics Needed:**
- Average calculations (mean, median)
- Profit/margin calculations
- Time series analysis
- Comparative analysis (company-to-company)

---

### 5. Basic KPIs Dashboard
**User Question:** "Show me my basic KPIs: YTD, YoY growth, sales, net income, gross margin, COGS, working capital"

**Requirements:**
- Current period values
- YTD (year-to-date) values
- YoY (year-over-year) growth %
- Working capital components (current assets, current liabilities, ratio)
- Comparison to targets (from Memory MCP)

**Sample Output:**
```
KPI DASHBOARD - October 2024 YTD

ROOF SQUAD:

Sales:
  - October: $280,000
  - YTD (Jan-Oct): $2,550,000
  - YoY Growth: +15.2% (vs $2,212K in prior year)
  - Target: $3M annual → On track (85% of target with 2 months remaining)

Net Income:
  - October: $52,000
  - YTD: $465,000
  - YoY Growth: +12.8%
  - Net Margin: 18.2% (vs 18.7% prior year)

Gross Margin:
  - October: 37.2%
  - YTD Average: 37.5%
  - YoY Change: -0.6 points (prior year: 38.1%)
  - Target: 35% → Exceeding by 2.5 points

COGS:
  - October: $176,000
  - YTD: $1,594,000
  - YoY Growth: +16.8% (growing faster than revenue - concern)

Working Capital:
  - Current Assets: $450,000
  - Current Liabilities: $180,000
  - Current Ratio: 2.5 (healthy, above 2.0 threshold)
  - Change vs Prior Quarter: +$35K in assets, +$15K in liabilities

Key Insights:
✅ Revenue on track for annual target
⚠️  COGS growing faster than revenue (margin compression)
✅ Working capital position strong and improving
✅ Net margin healthy, slightly below prior year

WORK NINJAS:
[Similar dashboard]

CONSOLIDATED:
Combined Revenue YTD: $4.8M
Combined Net Income YTD: $850K
```

**Analytics Needed:**
- Basic calculations (totals, averages, percentages)
- Growth rate calculations (YoY, MoM)
- Ratio calculations (working capital, margins)
- Comparative analysis (vs targets, vs prior periods)

---

## Technical Implementation Plan

### Week 1: Foundation

#### Day 1-2: Business Analytics Skill
**Tasks:**
- Implement Business Analytics Skill v1.0 prompt
- Focus on capabilities needed for 5 use cases:
  - Descriptive statistics (mean, median, totals, %)
  - Variance analysis (absolute, %, ranking)
  - Trend analysis (growth rates, moving averages)
  - Comparative analysis (company-to-company, period-to-period)
- Test skill in isolation with sample data

**Deliverable:** Working Business Analytics Skill that can be invoked with formatted data

---

#### Day 3: Memory MCP Setup
**Tasks:**
- Design entity structure for business context
- Seed initial entities:
  - Companies: "Roof Squad", "Work Ninjas"
  - Metrics: "Gross Margin", "Overhead", "Working Capital", etc.
  - Benchmarks: Target gross margin, target ratios
- Create initial relations:
  - "COGS" → inversely_affects → "Gross Margin"
  - "Overhead" → reduces → "Net Profit"
- Add initial observations:
  - ON "Gross Margin": "Target: 35% for both companies"
  - ON "Working Capital": "Minimum current ratio: 2.0"

**Deliverable:** Seeded Knowledge Graph with ~20 entities, 10 relations

---

#### Day 4-5: QuickBooks Skill Enhancement
**Tasks:**
- Review existing QuickBooks skill
- Add capabilities:
  - Multi-company awareness (Roof Squad vs Work Ninjas)
  - Division-level queries (if division data exists in schema)
  - Overhead calculation logic
  - Unit economics framework
  - Top movers query patterns
- Add Business Analytics Skill invocation logic:
  - When to invoke (statistical analysis needed)
  - How to format data for Analytics skill
  - How to integrate results back into financial context

**Deliverable:** Enhanced QuickBooks skill with new capabilities

---

### Week 2: Integration & Testing

#### Day 1-2: Use Case 1 & 2 Implementation
**Focus:** Overhead Analysis + Gross Margin Analysis

**Tasks:**
- Build end-to-end flow for Overhead question
  - QuickBooks retrieves overhead data
  - Business Analytics calculates trends, identifies top contributors
  - QuickBooks adds financial context and interpretation
  - Store learnings in Memory MCP
- Build end-to-end flow for Gross Margin question
  - Similar pattern

**Deliverable:** Can answer "What's my overhead?" and "What's my gross margin?" with high quality

---

#### Day 3: Use Case 3 Implementation
**Focus:** Top Movers Analysis

**Tasks:**
- Build variance analysis workflow
- Implement ranking/sorting logic
- Create breakdown views (by account, division, customer)
- Test with real data from both companies

**Deliverable:** Can answer "What are my top movers?"

---

#### Day 4: Use Case 4 & 5 Implementation
**Focus:** Unit Economics + KPI Dashboard

**Tasks:**
- Define unit calculation logic (confirm with stakeholder: job? customer? SF?)
- Build unit economics calculation workflow
- Build KPI dashboard query
- Test comprehensive YTD/YoY calculations

**Deliverable:** Can answer "What are my unit economics?" and "Show me my KPIs"

---

#### Day 5: Integration Testing
**Tasks:**
- Test all 5 use cases end-to-end with real QuickBooks data
- Validate accuracy of calculations
- Ensure Business Analytics skill is invoked appropriately
- Check that Memory MCP context is retrieved and used
- Gather initial quality feedback

**Deliverable:** All 5 use cases working, initial quality assessment

---

### Week 3: Refinement & Perfection

#### Day 1-2: Quality Improvements
**Based on Week 2 testing:**
- Refine narratives and synthesis
- Improve interpretation of statistical results
- Enhance context usage from Memory MCP
- Fix any calculation errors or edge cases

---

#### Day 3: Cross-Company Comparisons
**Tasks:**
- Build comparison logic (Roof Squad vs Work Ninjas)
- Identify patterns: "Why does Work Ninjas have better margins?"
- Add comparative insights to all 5 use cases
- Test comparison narratives

**Example enhancement:**
```
GROSS MARGIN ANALYSIS:
Roof Squad: 37.2%
Work Ninjas: 41.5%

Difference: 4.3 points
Driver: Work Ninjas has 8% lower material costs (better vendor pricing)
Opportunity: If Roof Squad matched Work Ninjas' material costs, margin would be 39.8%
```

---

#### Day 4: Feedback Loops & Learning
**Tasks:**
- Implement post-analysis feedback prompts
- Build learning capture workflow:
  - "What did we discover in this analysis?"
  - Store new entities/relations/observations in Memory MCP
- Test learning accumulation over multiple analyses
- Verify that subsequent analyses use prior learnings

---

#### Day 5: Documentation & Handoff
**Tasks:**
- Document all new capabilities
- Create user guide for asking questions
- Prepare demo of all 5 use cases
- Get stakeholder approval for Phase 1 completion

**Deliverable:** Phase 1 complete, stakeholder demo successful

---

## Data Requirements

### From QuickBooks Databases

**Roof Squad Database:**
- General Ledger transactions (all accounts)
- P&L statement data (revenue, COGS, expenses)
- Balance Sheet data (assets, liabilities)
- Customer transaction data
- Division/department data (if exists)
- Date range: Minimum 12 months historical

**Work Ninjas Database:**
- Same as above

**Schema Needed:**
- Account hierarchy (GL accounts, categories, overhead vs COGS classification)
- Company/division structure
- Customer master data
- Transaction-level detail with dates

### From Stakeholder (Before Week 1)

**Benchmarks & Targets:**
- Target gross margin % (if not 35% for both)
- Target overhead $ or % of revenue
- Minimum working capital thresholds
- Any other KPI targets

**Business Rules:**
- Definition of "overhead" (which accounts?)
- Definition of "unit" for unit economics (job? customer? project? square foot?)
- Division structure (if not in database)
- Any seasonal patterns to be aware of

**Historical Context:**
- Known events that affected performance (e.g., "Added 2 FTEs in July")
- Vendor changes, pricing changes
- Strategic initiatives in flight

---

## Success Criteria (Phase 1 Exit)

### Functional Requirements ✅
- [ ] Can answer all 5 priority questions accurately
- [ ] QuickBooks skill integrates seamlessly with Business Analytics skill
- [ ] Memory MCP stores and retrieves business context
- [ ] Cross-company comparisons work (Roof Squad vs Work Ninjas)
- [ ] Feedback loops capture learnings after each analysis

### Quality Requirements ✅
- [ ] User rates insight quality 4+ out of 5 for all 5 use cases
- [ ] Calculations are accurate (validated against manual analysis)
- [ ] Narratives are clear, actionable, and business-grounded
- [ ] Context from Memory MCP enhances interpretation
- [ ] Analyses answer "so what?" and "what do I do about it?"

### Technical Requirements ✅
- [ ] Business Analytics Skill implemented and tested
- [ ] Memory MCP Knowledge Graph seeded with >20 entities
- [ ] QuickBooks skill enhanced with new capabilities
- [ ] All 5 use cases have end-to-end workflows
- [ ] Error handling for missing data, edge cases

### Documentation ✅
- [ ] User guide for asking financial questions
- [ ] Capability inventory (what questions can be answered)
- [ ] Known limitations documented
- [ ] Phase 2 scope ready to go

---

## Risk Mitigation

### Risk: Data Schema Complexity
**If division data doesn't exist in database:**
- Fallback: Company-level analysis only
- Manual mapping: Ask user to provide division breakdown
- Future enhancement: Add division tagging to transactions

### Risk: Unit Definition Ambiguity
**If "unit" is unclear (job vs customer vs SF):**
- Week 1 Day 1: Confirm with stakeholder
- Build flexible: Support multiple unit definitions
- Document assumption clearly in outputs

### Risk: Calculation Accuracy Issues
**If financial calculations don't match manual analysis:**
- Week 2 Day 5: Validate against known-good reports
- Get stakeholder to spot-check critical numbers
- Fix immediately before proceeding to Week 3

### Risk: Insight Quality Below Expectations
**If user rates quality <4:**
- Week 3 Days 1-2: Focus on narrative improvement
- Get specific feedback: What's missing? What's confusing?
- Iterate until quality threshold met
- Don't proceed to Phase 2 until this is resolved

---

## Phase 1 Deliverables Checklist

- [ ] Business Analytics Skill v1.0 (implemented and tested)
- [ ] Memory MCP Knowledge Graph (seeded with business context)
- [ ] QuickBooks Skill enhancements (multi-company, overhead, unit economics, top movers, KPIs)
- [ ] 5 working use cases with quality outputs
- [ ] User guide / documentation
- [ ] Phase 1 demo to stakeholder
- [ ] Stakeholder approval to proceed to Phase 2
- [ ] Quality rating: 4+ / 5 on all use cases

---

## Next Phase Preview

**Phase 2 will add:**
- Strategic Analyst Agent (orchestrator for complex multi-step questions)
- Enhanced cross-company comparative analysis
- Salesforce integration (if sales questions emerge)
- More sophisticated synthesis and recommendations

**But only after Phase 1 is excellent.**

---

## Questions for Stakeholder (Before Week 1 Kickoff)

1. **Unit Definition:** For unit economics, what is the appropriate "unit"?
   - Per completed job/project?
   - Per customer?
   - Per square foot serviced?
   - Other?

2. **Division Structure:** Do Roof Squad and Work Ninjas have divisions in the QuickBooks data?
   - If yes, what are they?
   - If no, should we add manual division mapping?

3. **Overhead Definition:** Which GL accounts should be classified as "overhead"?
   - All operating expenses except COGS?
   - Specific list?

4. **Benchmarks:** What are your target/acceptable ranges for:
   - Gross margin %?
   - Overhead as % of revenue?
   - Working capital current ratio?
   - Net margin %?

5. **Historical Context:** Any major events in the past 12 months I should know about?
   - Vendor changes?
   - Staff changes?
   - Strategic initiatives?
   - Pricing changes?

**Please provide answers before Week 1 implementation begins.**

---

**Phase 1 Status:** Ready to Begin
**Next Step:** Gather stakeholder answers to questions above, then start Week 1 implementation
