---
description: Clean up Pine Script indicator code
argument-hint: <filename>
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Cleanup Pine Script Indicator

Remove dead code, fix formatting, and improve organization. Arguments: $ARGUMENTS

## Before Making Changes

1. Read the indicator file completely
2. Identify cleanup opportunities
3. Present proposed changes for approval
4. Wait for my approval before editing
5. Make changes incrementally

## Cleanup Operations

### Remove Dead Code
- Unused variables
- Unused inputs
- Commented-out code blocks
- Unreachable code

### Fix Formatting
- Consistent indentation (4 spaces)
- Consistent spacing around operators
- Proper line breaks between sections
- Remove trailing whitespace

### Improve Organization
- Group inputs by category
- Order inputs logically
- Add section comments
- Consistent naming (camelCase)

### Standardize Patterns
- Use `var` for session-persistent variables
- Use `nz()` for potential NA values
- Use consistent color.new() format
- Use consistent plot() format

## Cleanup Checklist

### Dead Code
- [ ] No unused variables
- [ ] No unused inputs
- [ ] No commented-out code blocks
- [ ] No unreachable code paths

### Formatting
- [ ] Consistent indentation
- [ ] Proper spacing
- [ ] No trailing whitespace
- [ ] Logical section breaks

### Organization
- [ ] Inputs grouped with `group=`
- [ ] Logical ordering
- [ ] Section comments
- [ ] Consistent naming

## Output Format

```markdown
## Cleanup Report: [Filename]

### Changes Made
1. Removed unused variable `unusedVar` (line X)
2. Removed commented code block (lines X-Y)
3. Fixed indentation (throughout)
4. Added input groups

### Before/After Example
```pinescript
// Before
unusedVar = ta.sma(close, 10)
showVwap = input.bool(true, "Show VWAP")
// some old code
//plot(something)

// After
showVwap = input.bool(true, "Show VWAP", group="Feature Toggles")
```

### Statistics
- Lines removed: X
- Variables cleaned: X
- Formatting fixes: X
```

## Workflow

1. Read the file
2. Identify all cleanup opportunities
3. Present summary for approval
4. Make changes after approval
5. Do NOT commit - I will test and commit manually

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradingview/`
