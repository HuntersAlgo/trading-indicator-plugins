---
description: Generate documentation for a NinjaScript indicator
argument-hint: <filename> [--format <md|inline>]
allowed-tools: Read, Write, Glob, Grep
---

# Document NinjaScript Indicator

Generate documentation for a NinjaScript indicator. Arguments: $ARGUMENTS

## Documentation Modes

### --format md (Default)
Generate a separate README.md file with:
- Indicator overview
- Property documentation
- Usage examples
- Trading interpretation

### --format inline
Add documentation comments to the source code:
- XML documentation comments
- Property descriptions
- Method summaries

## Documentation Process

1. Read the indicator file completely
2. Extract Name and Description properties
3. Document all NinjaScriptProperty properties
4. Explain calculation logic
5. Document all plots
6. Generate output in requested format

## Output Format (Markdown)

```markdown
# [Indicator Name]

[Brief description from Description property]

## Overview

[2-3 sentences about what the indicator does and when to use it]

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| Period | int | 14 | Lookback period for calculation |
| Multiplier | double | 1.0 | Multiplier for bands |

## Plots

| Plot | Color | Description |
|------|-------|-------------|
| VWAP | Blue | Volume-weighted average price |
| UpperBand | Red | Upper standard deviation band |

## Calculation

[Plain English explanation of the calculation]

## Trading Signals

| Signal | Condition | Interpretation |
|--------|-----------|----------------|
| Bullish | Close > VWAP | Above average price |
| Bearish | Close < VWAP | Below average price |

## Example Usage

1. Add indicator to chart
2. Configure [properties] for your timeframe
3. Look for [signals]

## Author

Luther Barnum

## Version History

- v1.0.0: Initial release
```

## Inline Documentation Format

```csharp
/// <summary>
/// [Indicator Name] - [Brief description]
/// </summary>
/// <remarks>
/// Author: Luther Barnum
/// Version: 1.0.0
/// </remarks>
public class IndicatorLB : Indicator
{
    /// <summary>
    /// Lookback period for calculation
    /// </summary>
    [NinjaScriptProperty]
    [Display(Name = "Period", Description = "Lookback period", Order = 1)]
    public int Period { get; set; }
}
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
Output path: Same directory as source file
