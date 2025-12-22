---
description: Validate NinjaScript syntax and structure
argument-hint: <filename>
allowed-tools: Read, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch, WebSearch
---

# Validate NinjaTrader Indicator

Validate a NinjaScript indicator against NinjaTrader 8 documentation. Arguments: $ARGUMENTS

## Validation Checks

### Namespace Compliance
- Must be `NinjaTrader.NinjaScript.Indicators.LB`
- Class must inherit from `Indicator`
- File naming: `*LB.cs`

### Lifecycle Methods
- Verify `OnStateChange()` handles required states
- Check `OnBarUpdate()` implementation
- Validate state transitions

### Property Attributes
- `[NinjaScriptProperty]` on public properties
- `[Display]` with Name, Order, GroupName
- `[Range]` for numeric bounds

### API Usage
- Verify method signatures match NT8 API
- Check for deprecated methods
- Validate Series initialization

### Common Issues
- Series not initialized in State.DataLoaded
- Missing null checks
- Incorrect bar indexing
- Plot configuration errors

## Workflow

1. Read the target file
2. Parse class structure and methods
3. Verify each against NinjaTrader 8 documentation
4. Report findings:
   - Errors (will not compile)
   - Warnings (runtime issues)
   - Suggestions (best practices)

## Output Format

```
## Validation Report: [filename]

### Namespace
- Status: [OK/ERROR]
- Issue: [if any]

### Lifecycle Methods
- OnStateChange: [OK/MISSING/INCOMPLETE]
- OnBarUpdate: [OK/MISSING/INCOMPLETE]

### Properties
- [property]: [OK/issue]

### API Compliance
- [method]: [OK/deprecated/incorrect]

### Recommendations
- [best practice suggestions]
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
