---
description: Compare NinjaScript indicators or versions
argument-hint: <file1> <file2> [--cross-platform]
allowed-tools: Read, Glob, Grep
---

# Compare NinjaScript Indicators

Compare two NinjaScript indicators or a NinjaScript indicator with another platform. Arguments: $ARGUMENTS

## Comparison Modes

### Same Platform Comparison
Compare two NinjaScript files to identify differences in:
- Properties and their defaults
- OnBarUpdate calculation logic
- Plot definitions
- State handling

### Cross-Platform Comparison (--cross-platform)
Compare a NinjaScript indicator with its Pine Script or Tradovate equivalent to verify:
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

### Properties/Parameters
| Property | File 1 | File 2 | Match |
|----------|--------|--------|-------|
| Period | 14 | 14 | Yes |
| Mult | 1.0 | 2.0 | NO |

### Calculations
| Calculation | File 1 | File 2 | Match |
|-------------|--------|--------|-------|
| VWAP | cumVol/cumVwap | same | Yes |
| Bands | +/- 1 SD | +/- 2 SD | NO |

### Plots
| Plot | File 1 | File 2 | Match |
|------|--------|--------|-------|
| VWAP | Yes | Yes | Yes |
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
- New/removed properties
- Modified defaults
- State handling changes

### For Cross-Platform
- Equivalent APIs used
- Same calculation order
- Matching defaults
- Consistent behavior

## Ignore Sections

Skip the auto-generated code section:
```
#region NinjaScript generated code
```

## File Locations

- NinjaScript: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
- Pine Script: `/Users/lgbarn/Personal/Indicators/Tradingview/`
- Tradovate: `/Users/lgbarn/Personal/Indicators/Tradovate/`
