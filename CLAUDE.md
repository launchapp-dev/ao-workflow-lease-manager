# Lease Manager — Agent Context

This repo automates commercial real estate lease management for a multi-tenant office building portfolio.

## What This System Does

- Scans all active leases daily for upcoming critical dates (expirations, notice deadlines, rent escalations)
- Routes urgent items to immediate action vs. routine batch processing
- Calculates rent escalation schedules and NPV for all renewal decisions
- Generates renewal proposals and negotiation briefs for active lease discussions
- Produces monthly rent rolls, quarterly compliance reports, and portfolio dashboards

## Lease Data Location

All structured lease data lives in `data/leases/*.json`.
Each file follows the schema in `data/schema/lease.schema.json`.

Key fields agents care about most:
- `expiration_date` — when the lease ends
- `renewal_notice_deadline` — **ACTION REQUIRED BY THIS DATE** to exercise renewal option
- `renewal_options` — array of available options with their notice deadlines
- `base_rent_annual` / `base_rent_monthly` — current rent (pre-escalation)
- `escalation_dates` — list of dates when rent steps up

## Urgency Classification

Always classify lease actions by urgency:
- **IMMEDIATE** (0-30 days): Same-day action required. Escalate to ownership.
- **30-DAY** (31-60 days): Action required this week.
- **60-DAY** (61-90 days): Schedule action in next 2 weeks.
- **90-DAY** (91-180 days): Add to planning queue.

A missed `renewal_notice_deadline` is a CRITICAL failure — tenant may have inadvertently secured holdover rights or we may have lost renewal leverage. Flag immediately.

## Financial Calculations

Use `python3 -c "..."` for all date math and financial calculations. Never approximate or guess numbers — always compute precisely.

Standard assumptions (unless overridden in lease file):
- Discount rate: 7% (field: `discount_rate`)
- CPI assumption: 4% (field: `cpi_assumption`)
- Vacancy assumption for NPV comparison: 9 months of lost revenue + $25/SF re-leasing commission

## Report Naming Conventions

- `output/reports/critical-dates-YYYY-MM-DD.json` — daily alert scan
- `output/reports/rent-roll-YYYY-MM-DD.json` — portfolio rent roll
- `output/reports/rent-escalations-YYYY-MM-DD.json` — escalation schedules
- `output/reports/escalation-calendar-YYYY-MM-DD.json` — upcoming billing changes
- `output/reports/renewal-economics-<tenant>-YYYY-MM-DD.json` — per-tenant analysis
- `output/reports/renewal-economics-portfolio-YYYY-MM-DD.json` — portfolio summary
- `output/reports/negotiation-brief-<tenant>-YYYY-MM-DD.md` — negotiation strategy
- `output/reports/proposals/<tenant>-proposal-YYYY-MM-DD.md` — formal renewal proposals
- `output/reports/portfolio-report-YYYY-MM.md` — monthly executive report
- `output/reports/compliance-report-YYYY-QN.md` — quarterly compliance (Q1, Q2, Q3, Q4)

## Memory MCP Keys

- `"alerts:YYYY-MM-DD"` — daily alert history (avoid duplicate sends)
- `"lease:<lease_id>"` — tenant summary for each active lease
- `"market_comps:<property_id>"` — market rent comparables per property
- `"portfolio:history"` — month-over-month portfolio metrics for YoY reporting

## GitHub Issue Labels

When creating GitHub issues for lease negotiations:
- `["lease", "renewal", "priority-critical"]` — IMMEDIATE urgency
- `["lease", "renewal", "priority-high"]` — 30-day urgency
- `["lease", "renewal", "priority-medium"]` — 60-day urgency
- `["lease", "termination"]` — non-renewal decisions

## Sensitive Data Warning

Lease files contain confidential tenant financial information and negotiation strategies. Reports in `output/reports/proposals/` contain CONFIDENTIAL landlord walk-away positions — do not expose these to tenants. All files stay local unless explicitly pushed to GitHub.
