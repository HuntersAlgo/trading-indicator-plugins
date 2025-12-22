---
description: Validate Pine Script syntax against official documentation
argument-hint: <filename>
allowed-tools: Read, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch, WebSearch
---

# Validate Pine Script Indicator

Validate a Pine Script indicator against official TradingView documentation. Arguments: $ARGUMENTS

## Validation Checks

### Version Compatibility
- Check `//@version=` directive
- Identify v5 vs v6 syntax
- Flag deprecated functions

### Function Signatures
- Verify all function calls match current documentation
- Check parameter types and order
- Identify removed or renamed functions

### Best Practices
- Input organization with groups
- Session-aware calculations
- Resource limits (max_bars_back, max_labels_count)
- Timezone handling

### Common Issues
- Deprecated `security()` vs `request.security()`
- v5 → v6 breaking changes
- Incorrect continuation indentation (no multiples of 4 spaces)
- Global scope in conditionals (use ternary instead)

## Workflow

1. Read the target file
2. Extract all function calls and patterns
3. Verify each against official Pine Script reference
4. Report findings:
   - Errors (will not compile)
   - Warnings (deprecated, may break)
   - Suggestions (best practices)
5. Provide fixes where applicable

## Output Format

```
## Validation Report: [filename]

### Errors
- Line X: [issue] - [fix]

### Warnings
- Line X: [issue] - [recommendation]

### Suggestions
- [best practice recommendation]

### Version Compatibility
- Current: v[X]
- Recommended: v[Y] because [reason]
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradingview/`
