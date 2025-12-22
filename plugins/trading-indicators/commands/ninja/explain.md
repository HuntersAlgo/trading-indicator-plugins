---
description: Analyze and explain what a NinjaScript indicator does
argument-hint: <filename>
allowed-tools: Read, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Explain NinjaScript Indicator

Analyze a NinjaScript indicator and explain what it does in plain language. Arguments: $ARGUMENTS

## Analysis Process

1. Read the indicator file completely
2. Identify the indicator's purpose from Name and Description properties
3. Extract all NinjaScriptProperty parameters
4. Trace the OnBarUpdate calculation logic
5. Identify all plots from AddPlot calls
6. Explain trading signals if any

## Output Format

```markdown
## Indicator Analysis: [Name]

### Purpose
[1-2 sentences describing what this indicator does]

### Properties
| Property | Type | Default | Purpose |
|----------|------|---------|---------|
| name | type | value | what it controls |

### Lifecycle
- **SetDefaults**: [what's initialized]
- **Configure**: [what's configured]
- **DataLoaded**: [what's loaded]

### Calculations (OnBarUpdate)
[Step-by-step explanation of what the indicator calculates]

1. **Step 1**: Description
2. **Step 2**: Description

### Plots
| Plot | Color | Description |
|------|-------|-------------|
| name | color | what it shows |

### Trading Interpretation
- **Bullish signal**: When [condition]
- **Bearish signal**: When [condition]
- **Neutral**: When [condition]

### Series Objects
[List any custom Series<T> and their purpose]

### Dependencies
- Other indicators used: [list any EMA(), SMA(), etc.]
- Drawing objects: [list any Draw.* calls]

### Potential Use Cases
1. Use case 1
2. Use case 2
```

## Analysis Focus Areas

### For VWAP Indicators
- Session reset logic (IsFirstBarOfSession)
- Cumulative volume tracking
- Standard deviation bands

### For Moving Average Indicators
- MA type and period
- Crossover detection
- State persistence

### For Oscillators
- Overbought/oversold thresholds
- Signal line implementation
- Histogram calculations

### For Session-Based Indicators
- Session boundary handling
- Series object usage
- State management across sessions

## Ignore Sections

Skip the auto-generated code section at the bottom:
```
#region NinjaScript generated code
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
