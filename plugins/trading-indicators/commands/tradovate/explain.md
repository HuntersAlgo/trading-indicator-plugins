---
description: Analyze and explain what a Tradovate indicator does
argument-hint: <filename>
allowed-tools: Read, Glob, Grep, WebFetch, WebSearch
---

# Explain Tradovate Indicator

Analyze a Tradovate JavaScript indicator and explain what it does in plain language. Arguments: $ARGUMENTS

## Analysis Process

1. Read the indicator file completely
2. Identify the indicator's purpose from name and description in exports
3. Extract all params and their purposes
4. Trace the map() calculation logic
5. Identify all plots from the plots object
6. Explain trading signals if any

## Output Format

```markdown
## Indicator Analysis: [Name]

### Purpose
[1-2 sentences describing what this indicator does]

### Parameters
| Parameter | Type | Default | Purpose |
|-----------|------|---------|---------|
| name | type | value | what it controls |

### Class Structure
- **init()**: [what's initialized]
- **map()**: [what's calculated]
- **filter()**: [what's filtered]

### Calculations
[Step-by-step explanation of what the indicator calculates]

1. **Step 1**: Description
2. **Step 2**: Description

### Plots
| Plot | Description |
|------|-------------|
| name | what it shows |

### Trading Interpretation
- **Bullish signal**: When [condition]
- **Bearish signal**: When [condition]
- **Neutral**: When [condition]

### Helper Functions
[List any imported helpers: SMA, EMA, MovingHigh, etc.]

### Validation
[Describe any validate() logic]

### Potential Use Cases
1. Use case 1
2. Use case 2
```

## Analysis Focus Areas

### For VWAP Indicators
- Session reset logic (tradeDate comparison)
- Cumulative tracking in instance variables
- Band calculations

### For Moving Average Indicators
- Helper initialization in init()
- Value passing in map()
- Filter conditions

### For Oscillators
- Signal calculations
- Histogram logic
- Filter thresholds

### For Session-Based Indicators
- tradeDate() usage
- Instance variable resets
- History access patterns

## Module Exports Analysis

Key sections to examine:
- `name` and `description`
- `params` object
- `validate` function
- `plots` object
- `inputType` and `areaChoice`
- `schemeStyles`

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradovate/`
