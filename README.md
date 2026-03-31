# Lease Management Pipeline

Autonomous commercial lease management system — tracks expirations, generates renewal proposals, calculates rent escalations, executes negotiation strategy, and delivers portfolio compliance reports.

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                  DAILY CRITICAL DATE CHECK (7 AM)               │
│                                                                 │
│  scan-critical-dates  ──►  compute-rent-escalations             │
│         │                         │                            │
│         ▼                         ▼                            │
│  calendar-rent-escalations   route-alerts                       │
│                                   │                            │
│              ┌────────────────────┴──────────────┐             │
│              │                                   │             │
│          immediate                           monitor           │
│              │                                   │             │
│              ▼                                   ▼             │
│  analyze-renewal-economics          generate-rent-roll         │
│              │                                                  │
│              ▼                                                  │
│   draft-renewal-proposal                                        │
│              │                                                  │
│              ▼                                                  │
│    review-proposals ──► [rework loop, max 2x] ──► approved     │
│              │                                                  │
│              ▼                                                  │
│      generate-rent-roll                                         │
└─────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────┐
│                   LEASE INTAKE (on-demand)                        │
│                                                                   │
│  parse-lease-document ──► review-lease-parse                      │
│                                    │                              │
│                          ┌─────────┴───────────┐                 │
│                       approved              rework (max 3x)       │
│                          │                      │                 │
│                          ▼                      ▼                 │
│                  scan-critical-dates    fix-lease-parse           │
└───────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────┐
│               MONTHLY PORTFOLIO REPORT (1st of month)             │
│                                                                   │
│  compute-rent-escalations ──► generate-rent-roll                  │
│                                       │                           │
│                                       ▼                           │
│                           generate-portfolio-report               │
└───────────────────────────────────────────────────────────────────┘
```

## Quick Start

```bash
cd workflows/lease-manager
ao daemon start

# Run daily critical date check now
ao workflow run daily-critical-date-check

# Ingest a new lease document
# 1. Drop lease document into data/leases/incoming/
ao workflow run lease-intake

# Generate monthly portfolio report
ao workflow run monthly-portfolio-report

# Run quarterly compliance review
ao workflow run quarterly-compliance-review
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **lease-parser** | claude-sonnet-4-6 | Parses lease documents, extracts structured data, flags unusual clauses |
| **date-tracker** | claude-haiku-4-5 | Monitors critical dates daily, generates urgency-ranked alerts |
| **escalation-calculator** | claude-sonnet-4-6 | Computes rent schedules, NPV analysis, renewal economics scenarios |
| **negotiation-briefer** | claude-opus-4-6 | Drafts renewal proposals, negotiation strategy, deal recommendations |
| **portfolio-reporter** | gemini/gemini-2.5-flash | Generates rent rolls, compliance reports, executive dashboards |

## AO Features Demonstrated

| Feature | Where Used |
|---|---|
| **Scheduled workflows** | Daily 7 AM date check, monthly rent roll, quarterly compliance |
| **Decision routing** | `route-alerts` routes to immediate escalation vs. monitor path |
| **Rework loops** | Lease parse review loops back up to 3x; proposal review loops up to 2x |
| **Manual gates** | `review-proposals` requires human approval before sending renewal proposals |
| **Command phases** | Python3 for rent escalation math, NPV, rent roll aggregation |
| **Multi-agent pipeline** | 5 specialized agents with different models across the pipeline |
| **Output contracts** | Structured JSON for all financial reports, alerts, and rent rolls |
| **Decision contracts** | `route-alerts`, `review-lease-parse` require `verdict` + `reasoning` |
| **Memory MCP** | Portfolio history, market comps, tenant relationship context |
| **GitHub MCP** | Creates issues for each active lease negotiation |
| **Retry policies** | Lease parse retries 2x on failure |

## Requirements

### API Keys
```bash
export GH_TOKEN=your_github_token  # For creating negotiation tracking issues
```

### Tools
- `node` / `npx` — for MCP servers
- `python3` — for financial calculations (standard library only)

### MCP Servers
All installed automatically via `npx -y`:
- `@modelcontextprotocol/server-filesystem` — reads/writes lease files and reports
- `@modelcontextprotocol/server-memory` — portfolio history and market comparables
- `@modelcontextprotocol/server-sequential-thinking` — lease and negotiation analysis
- `gh-cli-mcp` — creates GitHub issues for negotiation tracking

## Directory Structure

```
lease-manager/
├── .ao/workflows/
│   ├── agents.yaml          # 5 agent profiles
│   ├── phases.yaml          # 13 phases across 3 workflows
│   ├── workflows.yaml       # 4 workflow pipelines
│   ├── mcp-servers.yaml     # 4 MCP servers
│   └── schedules.yaml       # 3 cron schedules
├── data/
│   ├── leases/              # Structured lease JSON files
│   │   ├── incoming/        # Drop new lease docs here for intake
│   │   ├── processed/       # Parsed source documents
│   │   └── flags/           # Unusual clause flags
│   └── schema/
│       └── lease.schema.json
└── output/
    └── reports/
        ├── critical-dates-YYYY-MM-DD.json
        ├── rent-roll-YYYY-MM-DD.json
        ├── rent-escalations-YYYY-MM-DD.json
        ├── escalation-calendar-YYYY-MM-DD.json
        ├── renewal-economics-portfolio-YYYY-MM-DD.json
        ├── portfolio-report-YYYY-MM.md
        ├── compliance-report-YYYY-QN.md
        └── proposals/
            └── <tenant>-proposal-YYYY-MM-DD.md
```

## Sample Data

Three sample leases are pre-loaded:
- **Acme Software Corp** (Suite 1200) — renewal notice deadline PAST DUE, below-market rent
- **Bay Area Law Partners** (Suite 800) — renewal notice due May 2025, anchor tenant, exclusivity clause
- **FreshBite Cafe** (Suite 100) — long-term NNN with building-wide food exclusivity

One incoming lease document is ready for intake:
- `data/leases/incoming/NEW-LEASE-TEMPLATE.txt` — NextGen Biotech, 7-year full service lease
