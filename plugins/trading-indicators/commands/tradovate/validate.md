---
description: Validate Tradovate indicator structure and exports
argument-hint: <filename>
allowed-tools: Read, Glob, Grep, WebFetch, WebSearch
---

# Validate Tradovate Indicator

Validate a Tradovate JavaScript indicator structure and exports. Arguments: $ARGUMENTS

## Validation Checks

### Class Structure
- Has `init()` method
- Has `map(d, i, history)` method
- Optional `filter()` method
- Proper `this` context usage

### Export Structure
- `module.exports` present
- Required fields: name, description, calculator, params, plots
- Tags include "Luther Barnum"
- inputType defined

### Dependencies
- `require("./tools/predef")` present
- `require("./tools/meta")` present

### Common Issues
- Missing return statement in map()
- Incorrect history access
- Missing initialization in init()
- Plot/param mismatch

## Workflow

1. Read the target file
2. Parse class and export structure
3. Verify required elements
4. Check for common issues
5. Report findings

## Output Format

```
## Validation Report: [filename]

### Class Structure
- init(): [OK/MISSING]
- map(): [OK/MISSING/INCOMPLETE]
- filter(): [OK/MISSING/N/A]

### Exports
- name: [OK/MISSING]
- description: [OK/MISSING]
- calculator: [OK/MISSING]
- params: [OK/MISSING/MISMATCH]
- plots: [OK/MISSING/MISMATCH]
- tags: [OK/MISSING "Luther Barnum"]

### Dependencies
- predef: [OK/MISSING]
- meta: [OK/MISSING]

### Issues Found
- [list of issues with line numbers]

### Recommendations
- [best practice suggestions]
```

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradovate/`
