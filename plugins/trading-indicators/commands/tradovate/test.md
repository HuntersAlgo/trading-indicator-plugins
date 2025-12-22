---
description: Validate and test a Tradovate indicator
argument-hint: <filename> [--validate|--logic]
allowed-tools: Read, Glob, Grep, WebFetch, WebSearch
---

# Test Tradovate Indicator

Validate structure and test logic of a Tradovate JavaScript indicator. Arguments: $ARGUMENTS

## Test Modes

### --validate (Structure Validation)
Check that the indicator follows Tradovate best practices:
- Proper class structure
- Required exports present
- Params match usage
- Plots match returns

### --logic (Logic Testing)
Trace through the calculation logic:
- Verify formulas are mathematically correct
- Check edge cases are handled
- Validate session logic
- Confirm filter behavior

## Validation Checklist

### Structure
- [ ] Required imports present
- [ ] Class has init() method
- [ ] Class has map() method
- [ ] filter() if needed

### Module Exports
- [ ] name is kebab-case string
- [ ] description present
- [ ] calculator references class
- [ ] inputType defined

### Parameters
- [ ] All params have specs
- [ ] Defaults are reasonable
- [ ] validate() checks constraints
- [ ] Params match init() usage

### Calculations
- [ ] History null checks
- [ ] Division by zero protected
- [ ] Sufficient history checked
- [ ] filter() validates output

## Logic Test Cases

### Edge Cases to Verify
1. **First bar**: What happens when i = 0?
2. **Insufficient data**: Period > i?
3. **No prior**: history.prior() null?
4. **Zero volume**: d.volume() = 0?
5. **Session start**: tradeDate change?

### Calculation Verification
- SMA: Helper initialized in init()
- History: Proper null checking
- Session: Reset logic correct
- Filter: Returns false for invalid

## Output Format

```markdown
## Test Report: [Filename]

### Summary
- Tests Run: X
- Passed: X
- Failed: X
- Warnings: X

### Structure Tests
- [x] Required imports present
- [x] Class structure valid
- [ ] WARNING: No validate() function

### Export Tests
- [x] name is valid
- [x] calculator defined
- [ ] FAIL: Plot 'upper' not returned by map()

### Logic Tests
- [x] Helpers initialized in init()
- [x] Division by zero protected
- [ ] FAIL: history.prior() not null-checked

### Recommendations
1. Add validate() function
2. Check history.prior() before access
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradovate/`
