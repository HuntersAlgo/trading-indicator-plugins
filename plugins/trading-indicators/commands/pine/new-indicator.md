---
description: Create a new Pine Script v5/v6 indicator for TradingView
argument-hint: <indicator_name> [--v5|--v6]
allowed-tools: Read, Write, Edit, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Create New Pine Script Indicator

Create a new TradingView Pine Script indicator. Arguments: $ARGUMENTS

## Before Writing Code

1. Use doc-researcher agent or Ref MCP to verify current Pine Script syntax
2. Discuss the indicator design with me before generating code
3. Wait for my approval before creating any files

## Required Structure

### Header
```pinescript
// Released under the Mozilla Public License 2.0 - see https://mozilla.org/MPL/2.0/
// by Luther Barnum - [Indicator Name]

//@version=6
indicator("[Indicator Name]", shorttitle="[Short]", overlay=true)
```

### Input Organization
Use these standard groups:
- "Feature Toggles" - master enable/disable switches
- "[Indicator] Settings" - specific configuration
- "Session Settings" - time-based parameters
- "Display Options" - visual settings
- "Colors" - color configuration

### Session Defaults
- RTH: 9:30 AM - 4:00 PM ET
- Timezone: America/New_York

### File Naming
- Use `LB_[IndicatorName].pine` format
- Save to `/Users/lgbarn/Personal/Indicators/Tradingview/`

## Trading Context

Focus: /ES and /NQ futures, 5-minute timeframe
Key concepts: VWAP with 1 SD bands, TWAP, Initial Balance, Classic Pivots

## Workflow

1. Ask what type of indicator (VWAP, IB, pivots, custom)
2. Ask about features to include
3. Verify syntax with documentation
4. Present design for approval
5. Generate code after approval
6. Do NOT commit - I will test and commit manually
