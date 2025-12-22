---
description: Validate and test a NinjaScript indicator
argument-hint: <filename> [--validate|--logic]
allowed-tools: Read, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Test NinjaScript Indicator

Validate structure and test logic of a NinjaScript indicator. Arguments: $ARGUMENTS

## Test Modes

### --validate (Structure Validation)
Check that the indicator follows NinjaScript best practices:
- Proper namespace and class structure
- All States handled correctly
- Properties have correct attributes
- Plots defined properly

### --logic (Logic Testing)
Trace through the calculation logic:
- Verify formulas are mathematically correct
- Check edge cases are handled
- Validate session logic
- Confirm plot assignments

## Validation Checklist

### Structure
- [ ] Namespace follows convention (LB)
- [ ] Class inherits from Indicator
- [ ] Using declarations present
- [ ] Author comment

### Lifecycle
- [ ] State.SetDefaults sets defaults only
- [ ] State.Configure adds plots/data
- [ ] State.DataLoaded initializes Series
- [ ] OnBarUpdate has proper guards

### Properties
- [ ] NinjaScriptProperty attribute
- [ ] Display attribute with Order
- [ ] Range attribute if needed
- [ ] Browsable(false) for Series

### Calculations
- [ ] CurrentBar check before access
- [ ] Null checks for indicators
- [ ] No negative bar index
- [ ] Session handling correct

## Logic Test Cases

### Edge Cases to Verify
1. **First bar**: What happens when CurrentBar = 0?
2. **Insufficient data**: Period > CurrentBar?
3. **Zero volume**: Volume[0] = 0 scenario?
4. **Session start**: IsFirstBarOfSession handling?
5. **Tick vs Close**: Calculate mode handling?

### Calculation Verification
- SMA: Indicator returns correct values
- Series: Proper indexing [0] for current
- Cumulative: Reset on session start
- State: Correct initialization order

## Output Format

```markdown
## Test Report: [Filename]

### Summary
- Tests Run: X
- Passed: X
- Failed: X
- Warnings: X

### Structure Tests
- [x] Namespace follows convention
- [x] Class structure valid
- [ ] WARNING: Missing #region blocks

### Lifecycle Tests
- [x] SetDefaults correct
- [x] DataLoaded initializes Series
- [ ] FAIL: Indicator accessed before DataLoaded

### Logic Tests
- [x] CurrentBar guard present
- [x] Division by zero protected
- [ ] FAIL: Series not assigned on all paths

### Recommendations
1. Add CurrentBar < Period check
2. Initialize Series in DataLoaded, not Configure
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
