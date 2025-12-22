---
description: Debug and troubleshoot Tradovate indicator errors
argument-hint: <filename> [--error <message>]
allowed-tools: Read, Glob, Grep, WebFetch, WebSearch
---

# Debug Tradovate Indicator

Troubleshoot errors and issues in a Tradovate JavaScript indicator. Arguments: $ARGUMENTS

## Debugging Process

1. Read the indicator file completely
2. If error message provided, analyze it
3. Check for common Tradovate issues
4. Identify the root cause
5. Suggest specific fixes

## Common Tradovate Errors

### Module Errors
| Error | Cause | Fix |
|-------|-------|-----|
| "Module not found" | Wrong require path | Check path |
| "X is not a function" | Missing import | Add require() |
| "X is not defined" | Undeclared variable | Define variable |
| "Unexpected token" | Syntax error | Check syntax |

### Runtime Errors
| Error | Cause | Fix |
|-------|-------|-----|
| "Cannot read property of undefined" | Null access | Add null check |
| "X is not a constructor" | Wrong class usage | Check class definition |
| "Maximum call stack exceeded" | Infinite recursion | Fix recursion |

### Logic Issues
| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| NaN in plot | Invalid calculation | Add validation |
| Plot missing | filter() returning false | Check filter logic |
| Wrong values | Incorrect formula | Verify calculation |
| Session not resetting | Wrong date comparison | Check tradeDate() |

## Debugging Checklist

### Class Structure
- [ ] init() initializes helpers
- [ ] map() returns all plots
- [ ] filter() returns boolean
- [ ] No syntax errors in class

### Module Exports
- [ ] name is valid string
- [ ] calculator references class
- [ ] params match usage
- [ ] plots match return values

### History Access
- [ ] history.prior() null checked
- [ ] history.get(i) bounds checked
- [ ] Sufficient history for period

### Validation
- [ ] validate() checks params
- [ ] filter() filters invalid data
- [ ] Safe division operations

## Output Format

```markdown
## Debug Report: [Filename]

### Error Analysis
- **Error**: [error message]
- **Type**: [Module/Runtime/Logic]
- **Location**: Line [X]

### Root Cause
[Explanation of why the error occurs]

### Fix
```javascript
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

Default search path: `/Users/lgbarn/Personal/Indicators/Tradovate/`
