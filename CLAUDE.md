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

### Disabled Skills (Reference Only)

| Skill | Description |
|-------|-------------|
| `desmark-desstrong-echo` | Legacy Desmark/Des Strong ECHO implementation knowledge base. |
| `desmark-echo` | Older Desmark ECHO knowledge base (superseded by desmark-desstrong-echo). |

## Usage

To invoke a skill, use: `/<skill-trigger>` (e.g., `/netsuite-analysis`)

## Project Structure

```
.claude/skills/          — Skill prompt definitions
  netsuite-mcp-intelligence.md   (Enabled)
  prezi-html-presentation.md     (Enabled)
  change-order.md                (Enabled)
  echo-product.md                (Enabled)
  softype-workforce.md           (Enabled)
  desmark-desstrong-echo.md      (Reference/Disabled)
  desmark-echo.md                (Reference/Disabled)
```

## Quick Reference

- **Total Skills**: 7 (5 enabled, 2 reference/disabled)
- **Primary Analysis Tool**: `netsuite-mcp-intelligence`
- **Presentation Tool**: `prezi-html-presentation`
- **Document Tool**: `change-order`
- **Product Knowledge**: `echo-product`, `desmark-desstrong-echo`, `desmark-echo`
- **Team Knowledge**: `softype-workforce`
