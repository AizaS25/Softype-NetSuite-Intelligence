# Softype NetSuite Intelligence

This repository contains Softype's custom skill definitions and intelligence tools for Claude Code.

## Available Skills

### Enabled Skills

| Skill | Trigger | Description |
|-------|---------|-------------|
| `netsuite-mcp-intelligence` | `/netsuite-analysis` | Comprehensive NetSuite instance analysis via MCP connection. Generates intelligence reports with Lite Holdings visual style. |
| `prezi-html-presentation` | `/prezi` | Create Prezi-style interactive HTML presentations with zooming canvas navigation, flower/petal layouts. |
| `change-order` | `/change-order` | Creates professional Change Order documents for Softype implementation projects. |
| `echo-product` | `/echo` | ECHO transaction portal platform knowledge — real-time NetSuite integration, branch ops, vendor/customer self-service. |
| `softype-workforce` | `/workforce` | Softype workforce management and team capabilities. |
| `softype-estimation` | `/estimation` | Standardized estimation framework — roles, productivity ratios, billing rates, effort calculation methodology. |
| `scout` | `/scout` | NetSuite instance analysis — presales (win deals), upsell (expand accounts), rescue (stabilize). 8 functional dimensions. |
| `oscar-skill` | `/oscar` | Senior Odoo Implementation Consultant — prospect fit, implementation design, proposal documents. |
| `netsuite-consultant-skill` | `/nancy` | Expert NetSuite consultant (Nancy) — meeting analysis, implementation plans, BOM, roadmaps, timelines, resource allocation. |
| `brand` | `/brand` | Softype official brand guidelines — logo, colors, typography, communication voice. |
| `achi-skill` | `/achi` | Achi (Big Sister) — Aquarius/Sea Ninja expert for client discovery, technical feasibility, and LOE estimates. |
| `softype-fit` | `/fit` | Product-market fit assessment — gap taxonomy, fit scoring, decision framework across all Softype solutions. |

### Disabled Skills (Reference Only)

| Skill | Description |
|-------|-------------|
| `desmark-desstrong-echo` | Legacy Desmark/Des Strong ECHO implementation knowledge base. |
| `desmark-echo` | Older Desmark ECHO knowledge base (superseded by desmark-desstrong-echo). |

## Usage

To invoke a skill, use: `/<skill-trigger>` (e.g., `/netsuite-analysis`)

## Project Structure

```
.claude/skills/                          — Skill prompt definitions
  netsuite-mcp-intelligence.md            (Enabled)
  prezi-html-presentation.md              (Enabled)
  change-order.md                         (Enabled)
  echo-product.md                         (Enabled)
  softype-workforce.md                    (Enabled)
  softype-estimation.md                   (Enabled)
  scout.md                                (Enabled)
  oscar-skill.md                          (Enabled)
  netsuite-consultant-skill.md            (Enabled)
  brand.md                                (Enabled)
  achi-skill.md                           (Enabled)
  softype-fit.md                          (Enabled)
  desmark-desstrong-echo.md               (Reference/Disabled)
  desmark-echo.md                         (Reference/Disabled)
```

## Quick Reference

- **Total Skills**: 14 (12 enabled, 2 reference/disabled)
- **Primary Analysis Tools**: `netsuite-mcp-intelligence`, `scout`
- **Consultant Personas**: `netsuite-consultant-skill` (Nancy), `oscar-skill` (Oscar), `achi-skill` (Achi)
- **Estimation & Fit**: `softype-estimation`, `softype-fit`
- **Presentation Tool**: `prezi-html-presentation`
- **Document Tool**: `change-order`
- **Product Knowledge**: `echo-product`, `desmark-desstrong-echo`, `desmark-echo`
- **Team & Brand**: `softype-workforce`, `brand`
