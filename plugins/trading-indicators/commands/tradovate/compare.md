---
description: Compare Tradovate indicators or versions
argument-hint: <file1> <file2> [--cross-platform]
allowed-tools: Read, Glob, Grep
---

# Compare Tradovate Indicators

Compare two Tradovate indicators or a Tradovate indicator with another platform. Arguments: $ARGUMENTS

## Comparison Modes

### Same Platform Comparison
Compare two Tradovate files to identify differences in:
- Parameters and their defaults
- map() calculation logic
- Plot definitions
- Validation logic

### Cross-Platform Comparison (--cross-platform)
Compare a Tradovate indicator with its Pine Script or NinjaScript equivalent to verify:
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

### Parameters
| Parameter | File 1 | File 2 | Match |
|-----------|--------|--------|-------|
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
| vwap | Yes | Yes | Yes |
| upper | Yes | No | NO |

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
- New/removed parameters
- Modified defaults
- Filter/validate changes

### For Cross-Platform
- Equivalent helpers used
- Same calculation order
- Matching defaults
- Consistent behavior

## File Locations

- Tradovate: `/Users/lgbarn/Personal/Indicators/Tradovate/`
- Pine Script: `/Users/lgbarn/Personal/Indicators/Tradingview/`
- NinjaScript: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
