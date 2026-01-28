# B2B Enterprise Sales Skills - Implementation Summary

## Status: Core 12 Skills ✅ COMPLETE

You now have a production-ready, installable library of the 12 most critical B2B sales skills in Agent Skills format!

## What's Been Built

### 📚 Documentation (3 files)
1. **[README.md](README.md)** - Complete guide with skill index, installation instructions, usage examples
2. **[METHODOLOGY_GUIDE.md](METHODOLOGY_GUIDE.md)** - 8,000+ word integration guide showing how skills work together across sales stages
3. **[CONTRIBUTING.md](CONTRIBUTING.md)** - Guidelines for community contributions
4. **[LICENSE](LICENSE)** - Apache 2.0 open source license

### 🎯 Core 12 Skills (All Categories Covered)

#### Discovery (3 skills)
- ✅ **[spin-selling](skills/discovery/spin-selling/SKILL.md)** - 4 question types, 11-14 questions, 35,000 calls research
- ✅ **[challenger-sale](skills/discovery/challenger-sale/SKILL.md)** - 6-step teaching choreography, 53% of loyalty from sales experience
- ✅ **[sandler-pain-funnel](skills/discovery/sandler-pain-funnel/SKILL.md)** - 8-level emotional discovery, "people buy emotionally"

#### Qualification (2 skills)
- ✅ **[meddpicc](skills/qualification/meddpicc/SKILL.md)** - 7-8 components, used by 73% of SaaS companies >$100K ARR, 18% higher win rates
- ✅ **[multi-threading](skills/qualification/multi-threading/SKILL.md)** - 6 stakeholder mapping, 130% higher win rates, 58% win rate with 4+ contacts

#### Objection Handling (3 skills)
- ✅ **[feel-felt-found](skills/objection-handling/feel-felt-found/SKILL.md)** - 3 F's emotional technique
- ✅ **[laer-framework](skills/objection-handling/laer-framework/SKILL.md)** - Listen, Acknowledge, Explore, Respond - universal objection handling
- ✅ **[objection-scripts](skills/objection-handling/objection-scripts/SKILL.md)** - Price, Budget, Timing, Authority, Current Solution scripts

#### Closing (1 skill)
- ✅ **[mutual-action-plan](skills/closing/mutual-action-plan/SKILL.md)** - Enterprise deal orchestration, 53% more time on next steps

#### Negotiation (1 skill)
- ✅ **[chris-voss-framework](skills/negotiation/chris-voss-framework/SKILL.md)** - Tactical Empathy, Mirroring, Calibrated Questions, Accusation Audit, Ackerman Model

#### Deal Orchestration (2 skills)
- ✅ **[value-selling-roi](skills/deal-orchestration/value-selling-roi/SKILL.md)** - Business case construction, ROI calculations
- ✅ **[demo-execution](skills/deal-orchestration/demo-execution/SKILL.md)** - Gong analysis of 70,000 demos, 30.5% longer successful demos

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
Place the `b2b-sales-skills` directory in your agent's skills directory.

## Usage Examples

### Discovery Call Prep
```
User: I have a discovery call with a $150K prospect tomorrow
Agent: [Activates spin-selling + sandler-pain-funnel]
```

### Handling Price Objection
```
User: Prospect said we're too expensive
Agent: [Activates laer-framework + objection-scripts + value-selling-roi]
```

### Qualifying Enterprise Deal
```
User: Need to assess if this $500K opportunity is qualified
Agent: [Activates meddpicc + multi-threading]
```

### Negotiation Prep
```
User: Going into final contract negotiation with procurement
Agent: [Activates chris-voss-framework]
```

## Key Features

✅ **Data-Driven**: All skills backed by research (Gong Labs 1.8M calls, academic studies)
✅ **Comprehensive**: Full sales cycle covered from discovery to close
✅ **Actionable**: Word-for-word talk tracks and scripts
✅ **Integrated**: Skills reference each other with clear integration points
✅ **Agent-Optimized**: YAML frontmatter designed for AI agent triggering
✅ **Progressive Disclosure**: Concise SKILL.md files with references/ for details

## Statistics & Research Backing

- **Gong Labs**: 1.8 million sales calls analyzed
- **SPIN Selling**: Neil Rackham, 35,000 calls over 12 years
- **Challenger Sale**: CEB/Gartner, 6,000 reps across 90 companies
- **MEDDPICC**: 73% of SaaS companies >$100K ARR, 18% higher win rates
- **Chris Voss**: Former FBI lead international kidnapping negotiator
- **Multi-threading**: 130% higher win rates for deals >$50K

## What Makes This Library Special

1. **Curated Core Set**: The 12 MOST CRITICAL skills (not overwhelming 27)
2. **Battle-Tested**: Fortune 500-adopted methodologies
3. **Quantified**: Every technique has statistics and sample sizes
4. **Integrated**: Clear guidance on combining skills
5. **Enterprise-Ready**: Focus on complex B2B deals >$50K
6. **Open Source**: Apache 2.0 license, community contributions welcome

## Directory Structure

```
b2b-sales-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── METHODOLOGY_GUIDE.md
├── skills/
│   ├── discovery/
│   │   ├── spin-selling/SKILL.md
│   │   ├── challenger-sale/SKILL.md
│   │   └── sandler-pain-funnel/SKILL.md
│   ├── qualification/
│   │   ├── meddpicc/SKILL.md
│   │   └── multi-threading/SKILL.md
│   ├── objection-handling/
│   │   ├── feel-felt-found/SKILL.md
│   │   ├── laer-framework/SKILL.md
│   │   └── objection-scripts/SKILL.md
│   ├── closing/
│   │   └── mutual-action-plan/SKILL.md
│   ├── negotiation/
│   │   └── chris-voss-framework/SKILL.md
│   └── deal-orchestration/
│       ├── value-selling-roi/SKILL.md
│       └── demo-execution/SKILL.md
└── assets/
```

## Next Steps (Optional Enhancements)

If you want to expand the library further, here are the remaining 15 skills from the original plan:

### Discovery (1 more)
- gap-selling (Current to Future State analysis)

### Closing (5 more)
- assumptive-close
- summary-close
- sharp-angle-close
- scale-close
- takeaway-close

### Qualification (1 more)
- neat-selling (Modern BANT alternative)

### Objection Handling (2 more)
- isolate-and-address
- prospecting-turnaround (Jeb Blount)

### Negotiation (2 more)
- procurement-tactics
- contract-navigation

### Deal Orchestration (3 more)
- miller-heiman-blue-sheet
- command-of-message
- deal-risk-management

### Meta Skills (6)
- _meta-discovery (Routes to appropriate discovery framework)
- _meta-qualification (Routes to qualification technique)
- _meta-objections (Routes to objection handling approach)
- _meta-closing (Routes to closing technique)
- _meta-negotiation (Routes to negotiation framework)
- _meta-orchestration (Routes to deal orchestration skill)

**But the core 12 you have now cover the essentials for most enterprise B2B scenarios!**

## Testing the Skills

Try these prompts with an AI agent that has access to the skills:

1. "I have a discovery call tomorrow with a VP of Sales at a $200M company. Help me prepare."
2. "The prospect said our price is too high. How should I respond?"
3. "Walk me through qualifying this enterprise deal using MEDDPICC."
4. "I'm negotiating with procurement. They want a 30% discount. What should I do?"
5. "How do I run a successful product demo?"

The agent should automatically activate relevant skills and provide guidance based on the frameworks.

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Adding new skills
- Updating research data
- Improving talk tracks
- Fixing errors

## License

Apache License 2.0 - See [LICENSE](LICENSE) file.

## About Agent Skills Format

This library uses the [Agent Skills](https://agentskills.io) open standard created by Anthropic and adopted by OpenAI, Microsoft, and leading AI coding tools.

---

**Built for AI agents helping with enterprise B2B sales. Ready to use. Backed by research from 1.8M+ sales conversations.**

Created: January 2026
Version: 1.0.0
Status: Production Ready ✅
