---
description: Generate documentation for a Pine Script indicator
argument-hint: <filename> [--format <md|inline>]
allowed-tools: Read, Write, Glob, Grep
---

# Document Pine Script Indicator

Generate documentation for a Pine Script indicator. Arguments: $ARGUMENTS

## Documentation Modes

### --format md (Default)
Generate a separate README.md file with:
- Indicator overview
- Parameter documentation
- Usage examples
- Trading interpretation

### --format inline
Add documentation comments to the source code:
- Header block with description
- Input tooltips
- Calculation explanations

## Documentation Process

1. Read the indicator file completely
2. Extract indicator name and purpose
3. Document all inputs with types and defaults
4. Explain calculation logic
5. Document all plots
6. Generate output in requested format

## Output Format (Markdown)

```markdown
# [Indicator Name]

[Brief description]

## Overview

[2-3 sentences about what the indicator does and when to use it]

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| period | int | 14 | Lookback period for calculation |
| mult | float | 1.0 | Multiplier for bands |

## Plots

| Plot | Color | Description |
|------|-------|-------------|
| VWAP | Blue | Volume-weighted average price |
| Upper | Red | Upper standard deviation band |

## Calculation

[Plain English explanation of the calculation]

## Trading Signals

| Signal | Condition | Interpretation |
|--------|-----------|----------------|
| Bullish | Price > VWAP | Above average price |
| Bearish | Price < VWAP | Below average price |

## Example Usage

1. Add indicator to chart
2. Configure [parameters] for your timeframe
3. Look for [signals]

## Author

Luther Barnum

## Version History

- v1.0.0: Initial release
```

## Inline Documentation Format

```pinescript
//@version=6
// =============================================================================
// [Indicator Name]
// =============================================================================
// Description: [What it does]
// Author: Luther Barnum
// Version: 1.0.0
// =============================================================================

// -----------------------------------------------------------------------------
// INPUTS
// -----------------------------------------------------------------------------
period = input.int(14, "Period", tooltip="Lookback period for the calculation")
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradingview/`
Output path: Same directory as source file
