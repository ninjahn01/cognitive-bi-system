# START HERE - Project Summary

**Project:** Cognitive Business Intelligence System
**Date Created:** 2025-10-28
**Status:** ✅ Planning Complete, Ready for Implementation
**Owner:** Alejandro Calderon

---

## What We're Building (In Plain English)

A system that lets you ask complex financial questions in natural language and get insights that rival what a senior data analyst would provide.

**Instead of:**
- Manually pulling QuickBooks reports
- Calculating variances in Excel
- Trying to remember historical patterns
- Spending hours on analysis

**You'll be able to ask:**
- "What's my overhead by company and division?"
- "Why did gross margin compress last quarter?"
- "What are my top movers by account and customer?"
- "How do my unit economics compare between Roof Squad and Work Ninjas?"

And get back comprehensive analysis with context, trends, and recommendations.

---

## Your Questions Answered

### Re: Memory MCP and RAG

**Q:** "Is MCP memory effectively RAG?"

**A:** Yes! Memory MCP is a **knowledge graph-based RAG system**, but better for your use case:

**Traditional RAG:**
- Stores text chunks as vector embeddings
- Finds similar content via semantic search
- Mostly read-only

**Memory MCP (What You Have):**
- **Knowledge Graph:** Entities (metrics, vendors, customers) + Relations (causal links) + Observations (learnings)
- **Dynamic:** Continuously learns from each analysis
- **Queryable:** "Show me everything about Gross Margin" or "What affects Cash Flow?"
- **Relational:** Captures that "Vendor X increases prices in Q4" → connected to COGS entity

**Example:**
```
Entity: "Gross Margin"
Observations:
  - "Target: 35% for both companies"
  - "Q3 2024: 37.6% Roof Squad - trending down"

Relations:
  - "COGS" --inversely_affects--> "Gross Margin"
  - "Vendor X pricing" --impacts--> "COGS"
  - "Gross Margin" --affects--> "Net Income"
```

This is **perfect** for business intelligence because it:
- ✅ Captures WHY things happen (causal relationships)
- ✅ Learns over time (each analysis adds knowledge)
- ✅ Supports "what-if" reasoning
- ✅ Provides context automatically

---

## Project Documents (Where Everything Is)

### **Start With These:**

1. **[README.md](README.md)** ← High-level overview, architecture summary
2. **[DECISIONS.md](DECISIONS.md)** ← All your approved decisions in one place
3. **[PHASE1_SCOPE.md](PHASE1_SCOPE.md)** ← Detailed plan for next 3 weeks

### **Reference When Needed:**

4. **[architecture/01-current-state.md](architecture/01-current-state.md)** ← What we have today
5. **[architecture/02-target-state.md](architecture/02-target-state.md)** ← Where we're going (detailed)
6. **[architecture/03-implementation-roadmap.md](architecture/03-implementation-roadmap.md)** ← Full 4-phase plan
7. **[prompts/business-analytics-skill-v1.md](prompts/business-analytics-skill-v1.md)** ← Ready to implement
8. **[prompts/strategic-analyst-agent-v1.md](prompts/strategic-analyst-agent-v1.md)** ← For Phase 2

---

## Quick Reference: Your Decisions

✅ **Context Storage:** Memory MCP (knowledge graph)
✅ **Approach:** QuickBooks-first, perfect each phase
✅ **Priority:** Reactive (answer questions) before proactive (automated alerts)
✅ **Statistics:** Start basic, add sophistication progressively
✅ **Success Metric:** Quality of insights (your satisfaction rating 4+/5)
✅ **Data Sources:** Roof Squad and Work Ninjas QuickBooks databases
✅ **No Aloha:** All references removed

---

## The 5 Priority Questions (Phase 1 Focus)

These are what we're building Phase 1 to answer excellently:

### 1. Overhead Analysis
**"What is my overhead by company, by division?"**
- Total overhead for Roof Squad and Work Ninjas
- Division-level breakdown
- Top contributors (biggest expense categories)
- Historical trends (6-12 months)
- Period-over-period changes

### 2. Gross Margin Analysis
**"What's my gross margin? How is it trending?"**
- Current gross margin % for each company
- Trend over past 12 months
- Variance vs targets
- Drivers of margin changes (COGS breakdown)

### 3. Top Movers Analysis
**"What are my top movers by account, division, customer?"**
- Biggest $ changes (accounts, divisions, customers)
- Both absolute and % change
- Top 10 increases and decreases
- Context for why changes occurred

### 4. Unit Economics
**"What are my unit economics?"**
- Revenue per unit (we'll define "unit" together)
- Cost per unit (COGS + overhead allocation)
- Profit/margin per unit
- Trend analysis over time
- Roof Squad vs Work Ninjas comparison

### 5. Basic KPI Dashboard
**"Show me my KPIs"**
- YTD (year-to-date) performance
- YoY (year-over-year) growth rates
- Sales, Net Income, Gross Margin, COGS
- Working Capital (current assets, liabilities, ratio)
- Comparison to targets

---

## Timeline

**Phase 0 (Now):** ✅ Planning complete
**Phase 1 (Weeks 1-3):** QuickBooks financial analysis excellence
**Phase 2 (Weeks 4-5):** Multi-company comparisons, Strategic Analyst
**Phase 3 (Weeks 6-7):** Learning loops, advanced analytics
**Phase 4 (Week 8+):** Proactive features (only if Phase 1-3 are excellent)

**Total: 7-8 weeks to full capability**

---

## Before We Start Phase 1 (Need From You)

See full list in [PHASE1_SCOPE.md](PHASE1_SCOPE.md), but key questions:

1. **Unit Definition:** For unit economics, what's the "unit"?
   - Per completed job/project?
   - Per customer?
   - Per square foot?
   - Other?

2. **Division Structure:** Do Roof Squad and Work Ninjas have divisions in QuickBooks?
   - If yes, what are they?
   - If no, should we add manual mapping?

3. **Overhead Classification:** Which GL accounts are "overhead"?
   - All operating expenses except COGS?
   - Specific list?

4. **Benchmarks:** Target/acceptable ranges for:
   - Gross margin %?
   - Overhead as % of revenue?
   - Working capital current ratio?
   - Net margin %?

5. **Historical Context:** Major events in past 12 months?
   - Vendor/pricing changes?
   - Staff changes?
   - Strategic initiatives?

**Please provide answers before we begin Week 1 implementation.**

---

## How This Works (The Architecture)

### Three-Layer Design:

**Layer 3: Strategic Analyst Agent** (Phase 2+)
- Orchestrator for complex questions
- Decomposes questions into sub-analyses
- Routes to appropriate data sources
- Synthesizes findings into executive summaries

**Layer 2: Methods & Context**
- **Business Analytics Skill:** Statistical methods (correlations, trends, variance analysis)
- **Memory MCP Knowledge Graph:** Your business context (benchmarks, causal relationships, learnings)

**Layer 1: Domain Expertise**
- **QuickBooks Financial Skill:** Roof Squad & Work Ninjas data access
- Future: Salesforce (if needed)

**Data Sources:**
- MSSQL MCP → QuickBooks databases
- Memory MCP → Business intelligence
- Excel/Power BI (supporting tools)

---

## What Makes This Special

### 1. Separation of Concerns
- **Domain knowledge** (QuickBooks) separate from **analytical methods** (statistics)
- **Business context** (your company) separate from **technical implementation**
- Clean, modular, maintainable

### 2. Learning System
- Every analysis generates learnings
- Stored in Memory MCP Knowledge Graph
- Future analyses leverage past discoveries
- **Gets smarter with use**

### 3. Compositional Intelligence
- Skills combine like LEGO blocks
- New capabilities add cleanly
- Can expand to new data sources (Salesforce, etc.) without breaking existing functionality

### 4. Progressive Enhancement
- Start simple (Phase 1: basic stats)
- Add sophistication based on actual needs (Phase 3: forecasting if you want it)
- Don't over-engineer upfront

---

## Success Looks Like...

**Phase 1 Success:**
- You can ask all 5 priority questions
- Get comprehensive, accurate answers
- Analysis quality you'd rate 4+ out of 5
- Context and recommendations are actionable

**Phase 2 Success:**
- Can ask complex multi-company questions
- "Why does Work Ninjas have better margins than Roof Squad?"
- Get synthesized insights with recommendations

**Phase 3 Success:**
- System "remembers" past analyses
- Provides context automatically
- Insights get better over time

**Overall Success:**
- You trust the analysis enough to make business decisions based on it
- Saves you hours of manual work
- Discovers insights you wouldn't have found manually
- Feels like having a senior analyst on staff 24/7

---

## What Happens Next

1. **You provide answers** to the 5 pre-implementation questions above
2. **Week 1 begins:** We implement Business Analytics Skill + seed Memory MCP
3. **Week 2:** We build the 5 use cases end-to-end
4. **Week 3:** We refine until quality is 4+/5 on all questions
5. **Demo & approval:** You sign off on Phase 1
6. **Phase 2 begins:** We add Strategic Analyst for complex questions

---

## Questions or Concerns?

Review the detailed docs, especially:
- **[DECISIONS.md](DECISIONS.md)** - Make sure you agree with all decisions
- **[PHASE1_SCOPE.md](PHASE1_SCOPE.md)** - Detailed plan for next 3 weeks

If anything is unclear, confusing, or you want to change direction, now is the time to say so!

---

## Ready to Proceed?

Once you provide answers to the 5 pre-implementation questions, we'll kick off Week 1.

**Your next action:** Review [PHASE1_SCOPE.md](PHASE1_SCOPE.md) and provide answers to the questions at the end.

---

**Status:** ✅ Planning Complete
**Next Milestone:** Phase 1 Week 1 Kickoff
**Blocked On:** Pre-implementation questions (need your input)

---

**Let's build something excellent! 🚀**
