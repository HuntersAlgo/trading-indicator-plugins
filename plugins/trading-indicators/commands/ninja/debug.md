---
description: Debug and troubleshoot NinjaScript indicator errors
argument-hint: <filename> [--error <message>]
allowed-tools: Read, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch, WebSearch
---

# Debug NinjaScript Indicator

Troubleshoot errors and issues in a NinjaScript indicator. Arguments: $ARGUMENTS

## Debugging Process

1. Read the indicator file completely
2. If error message provided, analyze it
3. Check for common NinjaScript issues
4. Identify the root cause
5. Suggest specific fixes

## Common NinjaScript Errors

### Compilation Errors
| Error | Cause | Fix |
|-------|-------|-----|
| "The name 'X' does not exist" | Variable not declared | Declare variable |
| "Cannot implicitly convert" | Type mismatch | Cast or fix types |
| "Inconsistent accessibility" | Wrong access modifier | Fix public/private |
| "Expected ';'" | Missing semicolon | Add semicolon |

### Runtime Errors
| Error | Cause | Fix |
|-------|-------|-----|
| "NullReferenceException" | Null object access | Add null checks |
| "IndexOutOfRangeException" | Invalid bar index | Check CurrentBar |
| "InvalidOperationException" | Wrong State operation | Move to correct State |
| "Object reference not set" | Uninitialized object | Initialize in DataLoaded |

### Logic Issues
| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| No plot appears | Not enough bars | Check BarsRequiredToPlot |
| NaN values | Invalid calculation | Add validation |
| Wrong values | Incorrect formula | Verify calculation |
| Session not resetting | Wrong detection | Use IsFirstBarOfSession |

## Debugging Checklist

### Lifecycle Issues
- [ ] SetDefaults only sets defaults
- [ ] Configure adds plots/data series
- [ ] DataLoaded initializes Series and indicators
- [ ] OnBarUpdate has proper guards

### State Checks
- [ ] `CurrentBar < X` before accessing `[X]`
- [ ] Null checks for indicators
- [ ] State checks before operations

### Bar Indexing
- [ ] Not accessing negative indices
- [ ] Not accessing beyond CurrentBar
- [ ] Correct BarsAgo values

### Series Objects
- [ ] Initialized in State.DataLoaded
- [ ] Assigned before reading
- [ ] Proper indexing [0] for current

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
```csharp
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

Default search path: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
