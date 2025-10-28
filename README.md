# Project Mapping: Cognitive Business Intelligence System

**Created:** 2025-10-28
**Status:** Planning & Design Phase
**Owner:** Alejandro Calderon

---

## Vision Statement

Build a **Cognitive Business Intelligence System** that functions as a senior data analyst, capable of answering complex, multi-domain business questions with statistical rigor, business context, and actionable recommendations.

**Goal:** Enable questions like:
- "Why did our profit margin compress despite revenue growth?"
- "Are high-performing sales reps correlated with specific product categories, and how does that impact cash conversion cycle?"
- "Which operational inefficiencies most impact our profitability?"

And receive insightful, contextualized answers automatically.

---

## Project Structure

```
project-mapping/
├── README.md (this file)
├── architecture/
│   ├── 01-current-state.md        # Current system analysis
│   ├── 02-target-state.md         # Future architecture design
│   └── 03-implementation-roadmap.md # Phased delivery plan
├── prompts/
│   ├── business-analytics-skill-v1.md     # Statistical methods skill
│   └── strategic-analyst-agent-v1.md      # Orchestration agent
└── documentation/
    └── (future: learnings, decisions, retrospectives)
```

---

## Key Documents

### Architecture Documentation

1. **[Current State Architecture](architecture/01-current-state.md)**
   - Inventory of existing skills, agents, and data sources
   - Current capabilities and limitations
   - Gap analysis
   - What works today vs. what doesn't

2. **[Target State Architecture](architecture/02-target-state.md)**
   - Three-layer architecture design
   - Component details and responsibilities
   - Information flow examples
   - Success metrics

3. **[Implementation Roadmap](architecture/03-implementation-roadmap.md)**
   - 4-phase delivery plan (6-8 weeks total)
   - Tasks, timelines, success criteria
   - Risk management
   - Resource requirements

### Implementation Prompts

4. **[Business Analytics Skill v1.0](prompts/business-analytics-skill-v1.md)**
   - Statistical analysis capabilities
   - Time series and trend analysis
   - Variance and budget comparisons
   - Database-agnostic analytical methods
   - **Status:** Draft, ready for Phase 1 implementation

5. **[Strategic Analyst Agent v1.0](prompts/strategic-analyst-agent-v1.md)**
   - Question decomposition logic
   - Multi-source orchestration
   - Synthesis and narrative generation
   - Executive summary creation
   - **Status:** Draft, ready for Phase 2 implementation

---

## Architecture Overview

### Three-Layer Design

**Layer 3: Orchestration**
- Strategic Analyst Agent
- Decomposes complex questions
- Routes to appropriate skills
- Synthesizes cross-domain insights

**Layer 2: Methods & Context**
- Business Analytics Skill (statistical methods)
- Business Context Knowledge Base (Memory MCP)
- Analytical techniques applicable across domains

**Layer 1: Domain Expertise**
- QuickBooks Financial Analysis Skill (PRIMARY FOCUS)
  - Roof Squad database
  - Work Ninjas database
- Salesforce Sales Analysis Skill (Phase 2, if needed)

**Data Layer:**
- MSSQL MCP (Roof Squad & Work Ninjas QuickBooks databases)
- Memory MCP (Knowledge Graph for business context)
- Power BI MCP, Excel MCP (supporting tools)

---

## Implementation Phases

### Phase 0: Foundation (Week 0) - **CURRENT**
- ✅ Architecture design
- ✅ Prompt drafting
- ⏳ Stakeholder alignment
- ⏳ Clarification questions answered

### Phase 1: QuickBooks Financial Excellence (Weeks 1-3) - EXTENDED
**Focus:** Roof Squad & Work Ninjas financial analysis
- Build Business Analytics Skill v1.0
- Enhance Memory MCP for context storage
- Enhance QuickBooks skill for priority use cases:
  - Overhead analysis (by company, division)
  - Gross margin analysis and trends
  - Top movers (accounts, divisions, customers)
  - Unit economics
  - Basic KPI dashboard (YTD, YoY, sales, margin, working capital)
- **Success:** Answer all 5 priority questions with quality rating 4+/5

### Phase 2: Multi-Company & Strategic Analysis (Weeks 4-5)
- Build Strategic Analyst Agent v1.0
- Enable Roof Squad vs Work Ninjas comparative analysis
- Advanced synthesis and narrative generation
- Salesforce integration (only if sales questions emerge)

### Phase 3: Learning & Intelligence (Weeks 5-6)
- Implement comprehensive feedback loops
- Build Knowledge Graph in Memory MCP
- Add advanced analytical methods
- Create executive summary generation

### Phase 4: Advanced Capabilities (Weeks 7-8+)
- Anomaly detection and alerting
- Automated insight generation
- Predictive analytics
- Proactive reporting

---

## Critical Decisions ✅ APPROVED

All decisions finalized on 2025-10-28. See [DECISIONS.md](DECISIONS.md) for complete details.

### 1. Business Context Storage ✅
**Decision:** Memory MCP (Knowledge Graph)
- Dynamic, queryable, learns over time
- Captures causal relationships
- Better than traditional RAG for business intelligence

### 2. Domain Priority ✅
**Decision:** QuickBooks-First (Perfect Each Phase)
- Focus on Roof Squad and Work Ninjas databases
- Ensure excellent financial analysis before expanding
- Quality over speed

### 3. Proactive vs Reactive ✅
**Decision:** Reactive Priority
- Perfect question-answering first
- Defer automated insights to Phase 4

### 4. Statistical Sophistication ✅
**Decision:** Progressive (Basic → Intermediate → Advanced)
- Phase 1: Descriptive stats, correlations, trends, variance analysis
- Phase 3: Regression, forecasting (if needed)
- Future: ML/predictive (only if clear business need)

### 5. Success Metrics ✅
**Primary:** Quality of Insights (user satisfaction rating 4+/5)
**Secondary:** Knowledge Graph growth, question complexity trend

---

## Key Design Principles

### 1. Separation of Concerns
- **Domain Skills** = Data and domain-specific knowledge
- **Business Analytics** = Analytical methods (database-agnostic)
- **Business Context** = Company-specific intelligence
- **Strategic Analyst** = Orchestration and synthesis

### 2. Compositional Intelligence
- Skills combine like building blocks
- Each component is independent
- Clear interfaces between layers
- Easy to add new capabilities

### 3. Learning System
- Every analysis generates learnings
- Knowledge Graph accumulates over time
- System gets smarter with use
- Feedback loops are built-in

### 4. Progressive Enhancement
- Start simple, add sophistication incrementally
- Architecture supports evolution
- New analytical methods slot into existing framework
- Business context accumulates naturally

---

## Success Criteria

### Phase 1 Success
✅ Can answer statistical questions within QuickBooks domain
✅ Memory MCP stores business context
✅ Feedback loops working
✅ QuickBooks skill + Business Analytics integration seamless

### Phase 2 Success
✅ Can answer cross-domain questions
✅ Strategic Analyst orchestrates multiple skills correctly
✅ Synthesis produces coherent, actionable insights
✅ Multi-domain correlations calculated accurately

### Phase 3 Success
✅ System demonstrates learning over time
✅ Context automatically enhances analysis quality
✅ Recommendations are grounded and actionable
✅ Knowledge Graph contains meaningful relationships

### Phase 4 Success
✅ Proactive insights delivered automatically
✅ Anomalies detected without prompting
✅ Forecasts inform decision-making
✅ High user engagement and satisfaction

### Overall Success
**User can ask any complex business question and receive insightful, contextualized, actionable answers that rival or exceed what a senior data analyst would provide.**

---

## Next Steps (Immediate)

1. **✅ COMPLETED: Stakeholder Decisions**
   - All 5 critical decisions approved
   - Phase 1 scope defined with 5 priority use cases
   - Ready to proceed with implementation

2. **Gather Pre-Implementation Information** ← **YOU ARE HERE**
   See [PHASE1_SCOPE.md](PHASE1_SCOPE.md) for complete list of questions:
   - Define "unit" for unit economics (job? customer? square foot?)
   - Confirm division structure in databases
   - Provide overhead account classification
   - Share target benchmarks (gross margin, overhead %, etc.)
   - Historical context (major events in past 12 months)

3. **Begin Phase 1 Implementation** (Week 1)
   - Implement Business Analytics Skill v1.0
   - Seed Memory MCP with business context
   - Enhance QuickBooks skill for priority use cases
   - Start testing with real Roof Squad & Work Ninjas data

---

## Questions for Discussion

Please review the materials and provide feedback on:

1. **Architecture Approach**
   - Does the three-layer design make sense?
   - Any concerns about complexity or maintainability?
   - Missing components or capabilities?

2. **Clarification Questions**
   - Your preferences on the 5 critical decisions above
   - Any other requirements or constraints?
   - Success metrics that matter most to you?

3. **Priorities**
   - Which phase delivers the most value soonest?
   - Any capabilities we should add or deprioritize?
   - Timeline constraints or preferences?

4. **Use Cases**
   - What are the top 5 questions you want to be able to ask?
   - Which data sources are most critical?
   - What analyses do you currently do manually that we should automate?

---

## Document Updates

- **v1.0** - 2025-10-28 - Initial project mapping creation
- **v1.1** - 2025-10-28 - Stakeholder decisions finalized, scope refined
  - Removed Aloha references
  - Added Roof Squad & Work Ninjas focus
  - Defined 5 priority use cases
  - Extended Phase 1 to 3 weeks for quality
- Next update: After Phase 1 implementation begins

---

## Contact & Collaboration

This is a living project. As we implement and learn, we'll update these documents to reflect:
- Decisions made
- Lessons learned
- Architecture refinements
- New capabilities added

**Ready for your review and feedback!**
