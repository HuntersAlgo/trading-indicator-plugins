---
description: Debug and troubleshoot Pine Script indicator errors
argument-hint: <filename> [--error <message>]
allowed-tools: Read, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch, WebSearch
---

# Debug Pine Script Indicator

Troubleshoot errors and issues in a Pine Script indicator. Arguments: $ARGUMENTS

## Debugging Process

1. Read the indicator file completely
2. If error message provided, analyze it
3. Check for common Pine Script issues
4. Identify the root cause
5. Suggest specific fixes

## Common Pine Script Errors

### Compilation Errors
| Error | Cause | Fix |
|-------|-------|-----|
| "Undeclared identifier" | Variable not defined | Define variable before use |
| "Cannot call 'X' with argument" | Wrong argument type | Check function signature |
| "Mismatched input" | Syntax error | Check brackets, commas |
| "line X: Syntax error" | Invalid syntax | Review line for typos |

### Runtime Errors
| Error | Cause | Fix |
|-------|-------|-----|
| "Study error" | Division by zero, invalid operation | Add guards |
| "Array is too long" | Exceeds max array size | Limit array growth |
| "Max labels exceeded" | Too many label objects | Set max_labels_count |
| "Max lines exceeded" | Too many line objects | Set max_lines_count |

### Logic Issues
| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Plot shows na | Calculation returns na | Use `nz()` or check `na()` |
| Plot doesn't appear | Condition never true | Debug condition logic |
| Wrong values | Incorrect formula | Verify calculation |
| Session not resetting | Wrong session detection | Check time() usage |

## Debugging Checklist

### Version Issues
- [ ] Correct version declaration (`//@version=6`)
- [ ] No deprecated functions for version
- [ ] Compatible syntax for version

### Data Access
- [ ] Not accessing future bars
- [ ] Sufficient history for lookback
- [ ] Proper `na` handling

### Calculations
- [ ] Division by zero protected
- [ ] Overflow prevention
- [ ] Correct operator precedence

### Session Handling
- [ ] Correct timezone
- [ ] Proper session string format
- [ ] Reset logic working

## Output Format

```markdown
## Debug Report: [Filename]

### Error Analysis
- **Error**: [error message]
- **Type**: [Compilation/Runtime/Logic]
- **Location**: Line [X]

### Root Cause
[Explanation of why the error occurs]

### Fix
```pinescript
// Before (problematic)
[code]

// After (fixed)
[code]
```

### Additional Recommendations
1. Recommendation 1
2. Recommendation 2
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradingview/`
