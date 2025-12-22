---
description: Clean up Tradovate indicator code
argument-hint: <filename>
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Cleanup Tradovate Indicator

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
- Unused requires
- Unused parameters
- Commented-out code blocks

### Fix Formatting
- Consistent indentation (2 or 4 spaces)
- Consistent spacing
- Proper line breaks
- Remove trailing whitespace

### Improve Organization
- Order module.exports logically
- Group related code
- Add section comments
- Consistent naming (camelCase)

### Standardize Patterns
- Proper init() structure
- Consistent map() returns
- Standard filter() pattern
- Consistent exports order

## Cleanup Checklist

### Dead Code
- [ ] No unused variables
- [ ] No unused requires
- [ ] No unused params
- [ ] No commented-out code

### Formatting
- [ ] Consistent indentation
- [ ] Consistent spacing
- [ ] No trailing whitespace
- [ ] Logical line breaks

### Organization
- [ ] Exports ordered: name, description, calculator, params, validate, plots, etc.
- [ ] Class methods ordered: init, map, filter
- [ ] Section comments
- [ ] Consistent naming

## Output Format

```markdown
## Cleanup Report: [Filename]

### Changes Made
1. Removed unused variable `unusedVar` (line X)
2. Removed unused require `SMA` (line Y)
3. Reordered module.exports
4. Fixed indentation

### Before/After Example
```javascript
// Before
const SMA = require("./tools/SMA");  // unused
let unusedVar;
module.exports = {
    schemeStyles: { ... },
    name: "indicator",
    ...
};

// After
module.exports = {
    name: "indicator",
    description: "...",
    calculator: MyClass,
    params: { ... },
    plots: { ... },
    schemeStyles: { ... }
};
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

Default search path: `/Users/lgbarn/Personal/Indicators/Tradovate/`
