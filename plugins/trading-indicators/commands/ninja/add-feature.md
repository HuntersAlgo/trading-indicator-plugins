---
description: Add a feature to an existing NinjaTrader indicator
argument-hint: <filename> <feature>
allowed-tools: Read, Write, Edit, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Add Feature to NinjaTrader Indicator

Add a feature to an existing NinjaTrader 8 NinjaScript indicator. Arguments: $ARGUMENTS

## Before Making Changes

1. Read the target file to understand current structure
2. Use doc-researcher to verify API for the new feature
3. Identify correct insertion points (regions, methods)
4. Discuss the approach with me before making changes
5. Wait for my approval before editing

## Supported Features

### Price Levels
- VWAP with standard deviation bands
- Initial Balance extensions
- Pivot points
- Opening Range levels

### Visual Elements
- Drawing objects (rectangles, lines)
- Text labels
- Background shading

### Calculations
- Session detection (IsFirstBarOfSession)
- Series objects for historical tracking
- Multi-timeframe data

### Properties
- New NinjaScriptProperty attributes
- Display grouping
- Range validation

## Structure Considerations

### Regions
Add new code within appropriate regions:
- `#region Using declarations`
- `#region Private Fields`
- `#region Properties`

### State Handling
- Initialize Series in `State.DataLoaded`
- Set defaults in `State.SetDefaults`
- Configure plots in `State.Configure`

## Workflow

1. Read and analyze the target file
2. Identify what feature to add from $ARGUMENTS
3. Verify API with documentation
4. Present proposed changes for approval
5. Make changes after approval
6. Do NOT commit - I will test and commit manually

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
