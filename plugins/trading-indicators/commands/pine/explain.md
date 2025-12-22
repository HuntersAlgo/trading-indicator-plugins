---
description: Analyze and explain what a Pine Script indicator does
argument-hint: <filename>
allowed-tools: Read, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Explain Pine Script Indicator

Analyze a Pine Script indicator and explain what it does in plain language. Arguments: $ARGUMENTS

## Analysis Process

1. Read the indicator file completely
2. Identify the indicator's purpose from name and description
3. Extract all inputs and their purposes
4. Trace the calculation logic
5. Identify all plots and what they represent
6. Explain trading signals if any

## Output Format

```markdown
## Indicator Analysis: [Name]

### Purpose
[1-2 sentences describing what this indicator does]

### Inputs
| Input | Type | Default | Purpose |
|-------|------|---------|---------|
| name | type | value | what it controls |

### Calculations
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

### Key Logic
[Explanation of any important conditional logic or session handling]

### Dependencies
- External libraries: [list any imports]
- Other indicators used: [list any]

### Potential Use Cases
1. Use case 1
2. Use case 2
```

## Analysis Focus Areas

### For VWAP Indicators
- Session reset logic
- Band calculation method
- Volume weighting approach

### For Moving Average Indicators
- MA type (SMA, EMA, WMA, etc.)
- Crossover logic if any
- Multi-period analysis

### For Oscillators
- Overbought/oversold levels
- Signal line calculations
- Divergence detection

### For Session-Based Indicators
- Session time handling
- Timezone considerations
- Reset behavior

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradingview/`
