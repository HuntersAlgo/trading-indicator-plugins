---
description: Add a feature to an existing Pine Script indicator
argument-hint: <filename> <feature>
allowed-tools: Read, Write, Edit, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Add Feature to Pine Script Indicator

Add a feature to an existing TradingView Pine Script indicator. Arguments: $ARGUMENTS

## Before Making Changes

1. Read the target file to understand current structure
2. Use doc-researcher to verify syntax for the new feature
3. Identify the correct insertion points
4. Discuss the approach with me before making changes
5. Wait for my approval before editing

## Supported Features

### Price Levels
- VWAP bands (1 SD, 2 SD, 3 SD)
- Initial Balance extensions (2x, 2.5x, 3x, 3.5x, 4x)
- Pivot points (daily, weekly, monthly)
- Opening Range levels

### Visual Elements
- Labels with price values
- Background shading
- Candle coloring
- Dashboard/table display

### Calculations
- TWAP (Time Weighted Average Price)
- Standard deviation bands
- Session detection
- Multi-timeframe data

### Interactivity
- Alert conditions
- Feature toggles
- Theme switching (light/dark)

## Workflow

1. Read and analyze the target file
2. Identify what feature to add from $ARGUMENTS
3. Verify syntax with documentation
4. Present proposed changes for approval
5. Make changes after approval
6. Do NOT commit - I will test and commit manually

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradingview/`
