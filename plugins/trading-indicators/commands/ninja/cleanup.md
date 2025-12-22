---
description: Clean up NinjaScript indicator code
argument-hint: <filename>
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Cleanup NinjaScript Indicator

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
- Unused properties
- Unused using declarations
- Commented-out code blocks

### Fix Formatting
- Consistent indentation (tabs or 4 spaces)
- Consistent brace style
- Proper spacing
- Remove trailing whitespace

### Improve Organization
- Add #region blocks
- Group related properties
- Order by Display Order attribute
- Consistent naming (PascalCase for properties)

### Standardize Patterns
- Proper State handling
- Consistent null checks
- Standard property attributes
- Consistent plot naming

## Cleanup Checklist

### Dead Code
- [ ] No unused variables
- [ ] No unused using declarations
- [ ] No commented-out code blocks
- [ ] No unreachable code paths

### Formatting
- [ ] Consistent indentation
- [ ] Consistent brace style
- [ ] No trailing whitespace
- [ ] Logical section breaks

### Organization
- [ ] #region blocks present
- [ ] Properties have correct attributes
- [ ] Logical ordering by Order
- [ ] Consistent naming

## Output Format

```markdown
## Cleanup Report: [Filename]

### Changes Made
1. Removed unused variable `unusedVar` (line X)
2. Removed unused using `System.Linq` (line Y)
3. Added #region blocks
4. Fixed indentation

### Before/After Example
```csharp
// Before
using System.Linq;  // unused
private double unusedVar;
public int Period { get; set; }  // missing attributes

// After
#region Properties
[NinjaScriptProperty]
[Display(Name = "Period", Order = 1, GroupName = "Parameters")]
public int Period { get; set; }
#endregion
```

### Statistics
- Lines removed: X
- Variables cleaned: X
- Formatting fixes: X
```

## Preserve Auto-Generated Code

Do NOT modify the auto-generated section:
```
#region NinjaScript generated code
```

## Workflow

1. Read the file
2. Identify all cleanup opportunities
3. Present summary for approval
4. Make changes after approval
5. Do NOT commit - I will test and commit manually

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
