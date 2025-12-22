---
description: Validate and test a Pine Script indicator
argument-hint: <filename> [--validate|--logic]
allowed-tools: Read, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Test Pine Script Indicator

Validate structure and test logic of a Pine Script indicator. Arguments: $ARGUMENTS

## Test Modes

### --validate (Structure Validation)
Check that the indicator follows Pine Script best practices:
- Version declaration present
- Proper indicator() call
- All inputs defined correctly
- All plots have valid sources
- No deprecated functions (for version)

### --logic (Logic Testing)
Trace through the calculation logic:
- Verify formulas are mathematically correct
- Check edge cases are handled
- Validate session logic
- Confirm plot conditions

## Validation Checklist

### Structure
- [ ] Version declaration (`//@version=6`)
- [ ] indicator() or strategy() present
- [ ] License header if required
- [ ] Author attribution

### Inputs
- [ ] All inputs have valid types
- [ ] Default values are reasonable
- [ ] Groups are organized
- [ ] Tooltips where helpful

### Calculations
- [ ] No division by zero
- [ ] NA values handled
- [ ] Sufficient bar history checked
- [ ] Session boundaries handled

### Plots
- [ ] All plots have valid sources
- [ ] Colors defined appropriately
- [ ] Conditional plots have conditions
- [ ] Resource limits set if needed

## Logic Test Cases

### Edge Cases to Verify
1. **First bar**: What happens when bar_index = 0?
2. **Insufficient data**: Period > available bars?
3. **Zero volume**: Volume = 0 scenario?
4. **Session start**: First bar of session?
5. **Gaps**: Missing data handling?

### Calculation Verification
- SMA: Sum / Period
- EMA: Multiplier application correct
- VWAP: Volume weighting correct
- Stdev: Variance calculation correct

## Output Format

```markdown
## Test Report: [Filename]

### Summary
- Tests Run: X
- Passed: X
- Failed: X
- Warnings: X

### Structure Tests
- [x] Version declaration present
- [x] indicator() call valid
- [ ] WARNING: No input groups defined

### Logic Tests
- [x] SMA calculation correct
- [x] Division by zero protected
- [ ] FAIL: Session reset not handling first bar

### Edge Case Analysis
- First bar: [Handled/Not handled]
- Zero volume: [Handled/Not handled]
- Session boundary: [Handled/Not handled]

### Recommendations
1. Add check for bar_index < period
2. Use nz() for potential NA values
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradingview/`
