---
description: Compare Pine Script indicators or versions
argument-hint: <file1> <file2> [--cross-platform]
allowed-tools: Read, Glob, Grep
---

# Compare Pine Script Indicators

Compare two Pine Script indicators or a Pine Script indicator with another platform. Arguments: $ARGUMENTS

## Comparison Modes

### Same Platform Comparison
Compare two Pine Script files to identify differences in:
- Inputs and their defaults
- Calculation logic
- Plot definitions
- Session handling

### Cross-Platform Comparison (--cross-platform)
Compare a Pine Script indicator with its NinjaScript or Tradovate equivalent to verify:
- Logic equivalence
- Parameter mapping
- Output consistency

## Comparison Process

1. Read both files completely
2. Extract key components from each
3. Compare component by component
4. Highlight differences
5. Note any concerns

## Output Format

```markdown
## Comparison Report

### Files Compared
- **File 1**: [path] ([platform])
- **File 2**: [path] ([platform])

### Inputs/Parameters
| Input | File 1 | File 2 | Match |
|-------|--------|--------|-------|
| period | 14 | 14 | Yes |
| mult | 1.0 | 2.0 | NO |

### Calculations
| Calculation | File 1 | File 2 | Match |
|-------------|--------|--------|-------|
| VWAP | cumVol/cumVwap | same | Yes |
| Bands | +/- 1 SD | +/- 2 SD | NO |

### Plots
| Plot | File 1 | File 2 | Match |
|------|--------|--------|-------|
| Main | Yes | Yes | Yes |
| Upper | Yes | No | NO |

### Key Differences
1. Difference 1: Description
2. Difference 2: Description

### Logic Equivalence
[Assessment of whether the indicators produce equivalent results]

### Recommendations
- Recommendation 1
- Recommendation 2
```

## Focus Areas

### For Version Comparison
- Changed calculations
- New/removed inputs
- Modified defaults
- Bug fixes

### For Cross-Platform
- Equivalent functions used
- Same calculation order
- Matching defaults
- Consistent behavior

## File Locations

- Pine Script: `/Users/lgbarn/Personal/Indicators/Tradingview/`
- NinjaScript: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
- Tradovate: `/Users/lgbarn/Personal/Indicators/Tradovate/`
