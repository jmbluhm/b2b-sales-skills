# B2B Enterprise Sales Skills for AI Agents

A comprehensive library of 27 battle-tested B2B sales methodologies in Agent Skills format, backed by research from 1.8 million sales conversations analyzed by Gong Labs.

## Overview

This skills library provides AI agents with expert knowledge of enterprise B2B sales methodologies, from discovery through close. Each skill includes specific frameworks, talk tracks, objection handling scripts, and data-driven insights that have been proven effective in complex sales environments.

**Key Features:**
- 27 atomic skills covering the complete sales cycle
- Data-driven insights from 1.8M sales conversations (Gong Labs)
- Word-for-word talk tracks and scripts
- Research-backed methodologies (SPIN, Challenger, MEDDPICC, Chris Voss)
- Progressive disclosure design (quick reference + detailed scripts)
- Integration guidance showing how skills work together

## Installation

### For Claude Code

```bash
git clone https://github.com/jmbluhm/b2b-sales-skills ~/.claude/skills/b2b-sales-skills
```

### For VS Code with Agent Skills

```bash
git clone https://github.com/jmbluhm/b2b-sales-skills ~/agent-skills/b2b-sales-skills
```

### For Other AI Agents

Place the `b2b-sales-skills` directory in your agent's skills directory. Skills will be automatically discovered.

## Skills Index

### Discovery (4 skills)

Skills for uncovering customer needs and building urgency in discovery calls.

| Skill | Description | When to Use |
|-------|-------------|-------------|
| **spin-selling** | SPIN Selling framework with 4 question types (Situation, Problem, Implication, Need-Payoff). Based on 35,000+ sales calls research. | Complex B2B discovery calls, enterprise sales >$50K, systematic needs uncovering |
| **challenger-sale** | Challenger Sale with 6-step Commercial Teaching choreography. 53% of customer loyalty comes from sales experience. | Teaching new insights, reframing buyer thinking, differentiation through insight |
| **gap-selling** | Gap Selling framework analyzing Current State to Future State. Width of gap = motivation to buy. | Value quantification, building urgency, showing cost of inaction |
| **sandler-pain-funnel** | Sandler Pain Funnel with 8 levels from surface problems to emotional impact. "People buy emotionally, justify logically." | Emotional discovery, uncovering deep motivations, moving beyond surface symptoms |

### Qualification (3 skills)

Frameworks for qualifying enterprise deals and mapping buying committees.

| Skill | Description | When to Use |
|-------|-------------|-------------|
| **meddpicc** | MEDDPICC 7-component enterprise qualification framework. Used by 73% of SaaS companies >$100K ARR. 18% higher win rates. | Enterprise deals >$100K, complex B2B sales, systematic deal assessment |
| **neat-selling** | NEAT Selling framework (Need, Economic Impact, Access to Authority, Timeline). Modern alternative to BANT focused on buyer value. | Buyer-centric qualification, non-linear sales processes, consultative selling |
| **multi-threading** | Multi-threading deal strategy with 6 stakeholder mapping. 130% higher win rates for deals >$50K with multiple contacts. | Enterprise deals, complex buying committees, reducing single-threaded risk |

### Objection Handling (5 skills)

Techniques for addressing prospect concerns and resistance at every stage.

| Skill | Description | When to Use |
|-------|-------------|-------------|
| **laer-framework** | LAER Framework (Listen, Acknowledge, Explore, Respond). Universal objection handling structure. Top performers spend 57% of time listening. | Any objection, especially during qualification and negotiation |
| **feel-felt-found** | Feel-Felt-Found (3 F's) technique using social proof. Best for emotionally-driven objections. | Emotional concerns, risk aversion, when customer stories apply |
| **isolate-and-address** | Isolate and Address technique to surface all objections before claiming resolution. One objection often masks others. | Multiple hidden concerns, ensuring readiness to proceed |
| **prospecting-turnaround** | Jeb Blount's 3-step Prospecting Turnaround (Ledge, Disrupt, Ask). Pattern break for cold outreach. | Prospecting brush-offs, cold calling, early-stage objections |
| **objection-scripts** | Collection of specific response scripts for common objections: Price, Budget, Timing, Authority, Current Solution. | Specific objections requiring pre-crafted responses |

### Closing (6 skills)

Techniques for advancing deals and securing commitments in complex B2B sales.

| Skill | Description | When to Use |
|-------|-------------|-------------|
| **assumptive-close** | Assumptive Close acting as if sale is decided, discussing implementation. | Strong buying signals, all objections addressed, clear fit |
| **summary-close** | Summary Close recapping pain, solutions, and differentiators before transition to next steps. | Complex deals needing recap, multiple stakeholders, end of presentations |
| **sharp-angle-close** | Sharp Angle Close responding to concession requests with conditional close. | Concession requests, negotiation, conditional commitments |
| **scale-close** | Scale/Gauge Close using 1-10 temperature check to diagnose readiness. | Uncertain deal status, identifying remaining objections |
| **takeaway-close** | Takeaway Close triggering loss aversion by suggesting non-fit. | Stalled deals, prospect indecision, psychological closing |
| **mutual-action-plan** | Mutual Action Plan (MAP) documenting all steps to close with owners and dates. Critical for enterprise deal orchestration. | Enterprise deals, complex approval processes, preventing ambiguity |

### Negotiation (3 skills)

Frameworks for navigating pricing, procurement, and contract negotiations.

| Skill | Description | When to Use |
|-------|-------------|-------------|
| **chris-voss-framework** | Chris Voss negotiation framework with Tactical Empathy, Mirroring, Calibrated Questions, Accusation Audit. Former FBI negotiator techniques. | Any negotiation, pricing discussions, handling procurement |
| **procurement-tactics** | Procurement Tactics with 5 common tactics and specific counters: Deflecting Value, Commoditizing, Limiting Access, Past Performance, Hardball. | Procurement involvement, RFP processes, vendor management challenges |
| **contract-navigation** | Contract and Legal Navigation for MSA clauses, security reviews, and legal acceleration. | Contract negotiation, legal review, security assessments |

### Deal Orchestration (5 skills)

Methodologies for managing complex deals, demos, and multi-stakeholder processes.

| Skill | Description | When to Use |
|-------|-------------|-------------|
| **miller-heiman-blue-sheet** | Miller Heiman Blue Sheet mapping 4 Buying Influences: Economic, User, Technical, Coach. Emphasis on personal wins. | Complex deals, buying influence mapping, strategic account planning |
| **command-of-message** | Command of the Message 9-step value framework connecting discovery to demo to proposal. | Value articulation, consistent messaging, cross-stakeholder communication |
| **value-selling-roi** | Value Selling ROI framework with business case construction and ROI calculation. Quantifies financial justification. | Building business cases, CFO engagement, financial justification |
| **demo-execution** | Demo Execution strategy based on Gong analysis of 70,000 demos. Successful demos are 30.5% longer with specific structure. | Product demonstrations, solution presentations, proof of concept |
| **deal-risk-management** | Deal Risk Management framework monitoring deal health, email velocity, and advancement signals. | Deal forecasting, identifying at-risk deals, pipeline management |

## Quick Start Guide

### Not Sure Which Skill to Use?

Start with these meta skills that help route to the right framework:

- `_meta-discovery` - Helps choose the appropriate discovery framework
- `_meta-qualification` - Routes to the right qualification technique
- `_meta-objections` - Selects objection handling approach based on type
- `_meta-closing` - Identifies the best closing technique for your situation
- `_meta-negotiation` - Routes to negotiation framework based on scenario
- `_meta-orchestration` - Selects deal orchestration methodology

### Usage Examples

#### Discovery Call Preparation
```
User: I have a discovery call with a $150K prospect tomorrow. Help me prepare.
Agent: [Activates spin-selling + sandler-pain-funnel]
```

#### Handling Price Objection
```
User: Prospect said we're too expensive compared to competitors.
Agent: [Activates laer-framework + objection-scripts]
```

#### Qualifying an Enterprise Deal
```
User: Need to assess if this $500K opportunity is qualified.
Agent: [Activates meddpicc + multi-threading]
```

#### Preparing for Contract Negotiation
```
User: Going into final contract negotiation with procurement team.
Agent: [Activates chris-voss-framework + procurement-tactics + contract-navigation]
```

## Integration Guide

Skills are designed to work together across the sales process. See [METHODOLOGY_GUIDE.md](METHODOLOGY_GUIDE.md) for detailed integration patterns:

| Sales Stage | Primary Skills | Supporting Skills |
|-------------|----------------|-------------------|
| **Prospecting** | gap-selling | prospecting-turnaround |
| **Discovery** | spin-selling, sandler-pain-funnel | gap-selling, challenger-sale |
| **Qualification** | meddpicc | neat-selling, multi-threading |
| **Demo** | demo-execution | command-of-message |
| **Proposal** | value-selling-roi | miller-heiman-blue-sheet, command-of-message |
| **Negotiation** | chris-voss-framework | procurement-tactics, contract-navigation |
| **Closing** | mutual-action-plan | assumptive-close, summary-close |

## Data Sources and Research

All methodologies are validated with rigorous research:

- **Gong Labs**: 1.8 million sales calls analyzed
- **SPIN Selling**: Neil Rackham, 35,000 calls over 12 years
- **Challenger Sale**: CEB/Gartner research, 6,000 reps across 90 companies
- **MEDDPICC**: 73% of SaaS companies >$100K ARR use it, 18% higher win rates reported
- **Chris Voss**: Former FBI lead international kidnapping negotiator, author of "Never Split the Difference"
- **Multi-threading**: Gong data shows 130% higher win rates for deals >$50K with multiple contacts

Statistics include sample sizes and publication years. See [assets/GONG_RESEARCH_SUMMARY.md](assets/GONG_RESEARCH_SUMMARY.md) for complete research documentation.

## Skill Structure

Each skill follows a consistent structure:

```markdown
---
name: skill-name
description: [What it does, when to use it, research backing, key benefits]
---

# Skill Name

## Overview
Brief description with origin/author

## When to Use / When NOT to Use
Clear context for application

## Core Framework
Main methodology with examples

## Talk Tracks
Word-for-word scripts for various scenarios

## Data-Driven Insights
Gong Labs statistics and research findings

## Integration with Other Skills
Related skills and how to combine them

## Quick Reference
One-page cheat sheet

## Additional Resources
Links to references/ with detailed content
```

## Contributing

We welcome contributions of additional sales methodologies, updated research data, and improved talk tracks. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache License 2.0 - See [LICENSE](LICENSE) file for details.

## About Agent Skills

This library uses the [Agent Skills](https://agentskills.io) open standard created by Anthropic and adopted by OpenAI, Microsoft, and leading AI coding tools. Agent Skills provide a standardized way for AI agents to discover and use specialized knowledge.

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Review the [METHODOLOGY_GUIDE.md](METHODOLOGY_GUIDE.md) for integration help
- Check individual skill documentation in `skills/[category]/[skill-name]/SKILL.md`

---

**Built for AI agents helping with enterprise B2B sales. Backed by research. Ready to use.**
