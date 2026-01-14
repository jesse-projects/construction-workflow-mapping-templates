---
schema: cc.md.v1
title: Workflow Mapping Templates - Questions to Complete
type: plan
status: active
owner: jesse
created: 2026/01/08
updated: 2026/01/08
tags: [questions, completion-guide, workflow-mapping]
---

# Questions to Complete This Repo

Answer these questions based on your real consulting projects to create portfolio-quality workflow mapping templates.

---

## 1. RFP-to-Invoice Workflow

**Question:** Walk me through the OnSite Pros RFP-to-Invoice workflow in detail.

**What to document:**
- How does an RFP arrive? (Email? Phone? Web form?)
- Who reviews it? What do they check?
- How is it assigned to a location/project?
- How are subcontractors selected and notified?
- How do bids come back? (Email attachments? Phone quotes?)
- How is bid leveling/comparison done?
- How are subs awarded work?
- How is work tracked (scheduled, in progress, completed)?
- How are invoices submitted by subs?
- How are invoices approved and paid?
- How does financial data get to QuickBooks?

**Template structure:**
```
## Current State Workflow
[Step-by-step with actors, actions, tools used, pain points]

## Pain Points
- [Where does it break?]
- [Where is data lost or duplicated?]
- [Where are manual handoffs?]

## Future State Workflow
[How it should work after implementation]

## Technology Requirements
[What must the platform do to support this workflow?]
```

**Your task:** Document OnSite Pros workflow (anonymized) as the example. Create a blank template version for others to fill in.

---

## 2. Multi-Site Project Workflow

**Question:** How does OnSite Pros coordinate 200-1000 locations per project?

**Specific details to capture:**
- How are locations created in the system?
- How is scope assigned to each location?
- How are subcontractors matched to locations?
- How are schedules coordinated across locations?
- How do you track status (not started, in progress, complete) per location?
- How do you roll up financials (200 locations → 1 project margin)?
- How do you identify at-risk locations?
- How do you communicate with subs across all locations?

**Template structure:**
```
## Location Creation Process
[How locations are added to the project]

## Scope Assignment
[How work is defined per location]

## Subcontractor Assignment
[How subs are matched to locations]

## Schedule Coordination
[How timelines are managed across sites]

## Status Tracking
[How you know what's done vs. pending]

## Financial Rollups
[How costs roll up from locations to project]
```

**Your task:** Document OSP multi-site workflow. Include examples of edge cases (e.g., "What happens when a sub is assigned to 50 locations but can only do 10 at a time?").

---

## 3. Subcontractor Coordination Workflow

**Question:** Walk through the full subcontractor lifecycle.

**Phases to document:**
- Pre-qualification (COI, license, insurance, DBE/WBE status)
- Bid solicitation (RFP sent, deadline, Q&A)
- Bid submission (how bids arrive, format, completeness check)
- Bid evaluation (comparison, leveling, reference checks)
- Award (notification, contract, scope confirmation)
- Execution (work performed, QA checks, change orders)
- Invoicing (invoice submitted, approval, payment)
- Closeout (final payment, lien release, performance review)

**Template structure:**
```
## Phase 1: Pre-Qualification
- Actors: [Who's involved]
- Actions: [What happens]
- Tools: [Current tools used]
- Data: [What data is collected]
- Pain points: [What breaks]

[Repeat for each phase]
```

**Your task:** Document a real subcontractor workflow from one of your projects. Include specific pain points (e.g., "COI expirations aren't tracked, so we discover expired insurance during work").

---

## 4. Change Order Workflow

**Question:** How does a change order flow from request to approval to billing?

**Key questions:**
- Who can request a change order? (Owner? GC? Sub?)
- What information is required?
- Who reviews and approves? (Levels of approval based on $$ amount?)
- How is the change communicated to affected parties?
- How does it impact schedule?
- How does it impact budget?
- How is it billed? (T&M? Lump sum? Unit price?)
- How does it get to accounting/invoicing?

**Template structure:**
```
## Change Order Types
[List types: Owner-driven, Field condition, Design error, etc.]

## Request Process
[How it starts]

## Approval Workflow
[Who approves, at what thresholds]

## Communication
[How stakeholders are notified]

## Budget/Schedule Impact
[How impacts are tracked]

## Billing
[How it gets invoiced]
```

**Your task:** Document a change order workflow you've seen or designed. Include approval thresholds (e.g., "<$5k: PM approval, $5k-$50k: Director approval, >$50k: Executive approval").

---

## 5. Daily Field Report Workflow

**Question:** How do field teams report daily progress, issues, and conditions?

**What to capture:**
- Who fills out the report? (Superintendent? Foreman? PM?)
- What data is collected? (Weather, crew count, work performed, delays, safety incidents, photos?)
- When is it submitted? (End of day? Next morning?)
- How is it submitted? (Paper? Email? App?)
- Who reviews it?
- What happens with the data? (Filed? Entered into system? Used for billing?)
- How is it used? (Progress tracking? Schedule updates? Client invoicing?)

**Template structure:**
```
## Report Sections
[List all fields captured]

## Submission Process
[How and when it's submitted]

## Review & Approval
[Who checks it, what they look for]

## Data Usage
[Where does the data go, how is it used]
```

**Your task:** Create a daily field report workflow based on construction best practices. Include both paper-based and app-based versions for comparison.

---

## 6. Workflow Mapping Methodology

**Question:** What's your step-by-step process for facilitating a workflow mapping session?

**Process to document:**
1. **Preparation**
   - Who to invite? (all stakeholders? just process owners?)
   - What materials to prepare?
   - How long does it take? (2 hours? 4 hours? full day?)

2. **Facilitation**
   - How do you start the session?
   - How do you capture current state without getting bogged down in debates?
   - How do you identify pain points constructively?
   - How do you design future state collaboratively?

3. **Documentation**
   - What format? (Flowchart? Swimlane diagram? Narrative?)
   - What level of detail?
   - How do you validate the map with stakeholders?

4. **Next Steps**
   - How does the workflow map inform technology decisions?
   - How does it inform implementation planning?

**Your task:** Document your facilitation approach. Include tips (e.g., "Start with the happy path first, then add exceptions") and common pitfalls (e.g., "Don't let the group redesign the workflow in the first session - document current state first").

---

## 7. Visual Workflow Examples

**Question:** Can you create visual examples of workflow maps?

**Options:**
- Flowchart (simple boxes and arrows)
- Swimlane diagram (different actors in different lanes)
- BPMN diagram (formal business process modeling notation)
- Narrative with numbered steps

**Your task:** Create 2-3 visual examples in different formats. Export as PDF or PNG for the examples/ folder.

**Tool recommendations:**
- Lucidchart
- Draw.io (free)
- Miro
- Even just PowerPoint boxes and arrows

---

## 8. Before/After Comparison

**Question:** Can you show a before/after example where workflow mapping improved a process?

**Structure:**
```
## Before: How It Used To Work
[Current state workflow with pain points highlighted]

## Problems Identified
[Specific issues discovered during mapping]

## After: How It Works Now
[Future state workflow]

## Results
- Time saved: [X hours/week]
- Error reduction: [Y% fewer errors]
- Cost savings: [Z dollars]
- User satisfaction: [Qualitative feedback]
```

**Your task:** Document a real before/after from one of your projects (anonymized). Quantify improvements where possible.

---

## 9. Workflow Integration Points

**Question:** How do different workflows connect to each other?

**Example:** The "RFP-to-Invoice" workflow connects to:
- Subcontractor Qualification (need to check if sub is qualified before bidding)
- Change Order Workflow (changes impact original bid)
- Daily Field Reports (work progress updates invoice status)
- Accounting (invoices trigger payments)

**Your task:** Create an integration map showing how the 5 core workflows (RFP-to-Invoice, Multi-Site, Subcontractor, Change Order, Daily Reports) connect to each other. Where does data flow between workflows?

---

## 10. Technology Selection Checklist

**Question:** After mapping a workflow, what checklist do you use to evaluate whether a platform fits?

**Checklist categories:**
- Can the platform model all actors/roles?
- Can it capture all required data fields?
- Can it enforce approval workflows?
- Can it trigger notifications at the right points?
- Can it integrate with upstream/downstream systems?
- Can it handle exceptions (not just the happy path)?

**Your task:** Create a "Workflow-to-Platform Fit Checklist" that helps evaluate whether a platform can support a mapped workflow.

---

## Next Steps

**Priority order:**
1. Q1: RFP-to-Invoice (OnSite Pros as example)
2. Q2: Multi-Site Project (OnSite Pros as example)
3. Q6: Workflow mapping methodology
4. Q7: Visual examples
5. Q3-5, 8-10: Supporting workflows and advanced topics

**Estimated time:** 10-15 hours to create comprehensive repo with real examples.

---

## Portfolio Value

This repo showcases:
- **Process thinking** (not just technical skills)
- **Facilitation skills** (how you work with clients to understand their needs)
- **"Workflow before tools" philosophy** (your differentiator)
- **Real-world examples** (anonymized but authentic)

**LinkedIn pitch:** "Before recommending Monday.com or ClickUp, I map how work actually happens. Here are templates I use with construction clients."
