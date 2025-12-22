---
description: Refactor an existing Pine Script indicator for better organization and performance
argument-hint: <filename> [--organize|--modernize|--optimize|--cleanup]
allowed-tools: Read, Write, Edit, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Refactor Pine Script Indicator

Refactor an existing TradingView Pine Script indicator. Arguments: $ARGUMENTS

## Before Refactoring

1. Read the target file completely to understand current structure
2. Identify improvement opportunities (organization, performance, modernization)
3. Use doc-researcher to verify any syntax changes needed
4. Present a refactoring plan with specific changes
5. Wait for my approval before making any edits

## Refactoring Types

### --organize (Code Organization)
- Group related inputs using `group=` parameter
- Organize code into logical sections with comments
- Standardize input group names:
  - "Feature Toggles", "VWAP Settings", "Session Settings"
  - "Display Options", "Colors"
- Order inputs logically (toggles first, then settings, then display)

### --modernize (Version Migration)
- Upgrade v4/v5 to v6 syntax
- Replace deprecated functions:
  - `study()` → `indicator()`
  - `transp` parameter → `color.new()`
  - `security()` → `request.security()`
- Update function signatures to current syntax
- Add explicit type declarations

### --optimize (Performance)
- Use `var` keyword for session-persistent variables
- Reduce redundant calculations
- Cache repeated function calls
- Set appropriate `max_bars_back` values
- Optimize loop structures

### --cleanup (Code Cleanup)
- Remove unused variables and inputs
- Simplify complex conditional logic
- Remove commented-out code
- Standardize naming conventions (camelCase)
- Fix inconsistent indentation

## Refactoring Patterns

### Before: No Input Groups
```pinescript
showVwap = input.bool(true, "Show VWAP")
vwapColor = input.color(color.blue, "VWAP Color")
period = input.int(14, "Period")
```

### After: Organized Input Groups
```pinescript
// === FEATURE TOGGLES ===
showVwap = input.bool(true, "Show VWAP", group="Feature Toggles")

// === VWAP SETTINGS ===
period = input.int(14, "Period", group="VWAP Settings")

// === COLORS ===
vwapColor = input.color(color.blue, "VWAP Color", group="Colors")
```

### Before: Deprecated Syntax (v4)
```pinescript
study("My Indicator", overlay=true)
plot(close, color=red, transp=20)
```

### After: Modern Syntax (v6)
```pinescript
indicator("My Indicator", overlay=true)
plot(close, color=color.new(color.red, 20))
```

### Before: Inefficient Calculation
```pinescript
if condition
    cumVol := cumVol + volume
    cumVwap := cumVwap + volume * hlc3
```

### After: Session-Persistent Variables
```pinescript
var float cumVol = 0.0
var float cumVwap = 0.0

if isNewSession
    cumVol := 0.0
    cumVwap := 0.0

cumVol += volume
cumVwap += volume * hlc3
```

## Workflow

1. Read and analyze the target file
2. Identify refactoring type from $ARGUMENTS (or suggest best option)
3. Create a refactoring plan with specific before/after examples
4. Present plan for approval
5. Make changes incrementally after approval
6. Do NOT commit - I will test and commit manually

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradingview/`
