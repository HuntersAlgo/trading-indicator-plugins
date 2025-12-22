---
description: Refactor an existing NinjaScript indicator for better organization and performance
argument-hint: <filename> [--organize|--lifecycle|--optimize|--cleanup]
allowed-tools: Read, Write, Edit, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Refactor NinjaScript Indicator

Refactor an existing NinjaTrader 8 NinjaScript indicator. Arguments: $ARGUMENTS

## Before Refactoring

1. Read the target file completely to understand current structure
2. Identify improvement opportunities (organization, lifecycle, performance)
3. Use doc-researcher to verify any API changes needed
4. Present a refactoring plan with specific changes
5. Wait for my approval before making any edits

## Refactoring Types

### --organize (Code Organization)
- Add/improve #region blocks:
  - `#region Using declarations`
  - `#region Variables`
  - `#region Properties`
  - `#region Lifecycle Methods`
- Group related properties with Display GroupName
- Order properties logically by Order attribute
- Standardize naming conventions

### --lifecycle (Lifecycle Optimization)
- Move initialization to correct State:
  - `State.SetDefaults`: Default property values
  - `State.Configure`: AddPlot(), AddDataSeries()
  - `State.DataLoaded`: Series initialization, indicator creation
- Ensure proper null checks before DataLoaded
- Optimize OnBarUpdate() entry conditions

### --optimize (Performance)
- Cache indicator references in State.DataLoaded
- Use Series<T> for bar-level data instead of recalculating
- Add early returns with `if (CurrentBar < BarsRequiredToPlot)`
- Reduce redundant calculations in OnBarUpdate()
- Use Calculate.OnBarClose when tick-by-tick not needed

### --cleanup (Code Cleanup)
- Remove unused using declarations
- Remove auto-generated code comments if not needed
- Simplify complex conditional logic
- Remove commented-out code
- Fix inconsistent indentation and spacing

## Refactoring Patterns

### Before: No Regions
```csharp
private EMA ema1;
private Series<double> myValues;
protected override void OnStateChange() { ... }
protected override void OnBarUpdate() { ... }
public int Period { get; set; }
```

### After: Organized with Regions
```csharp
#region Variables
private EMA ema1;
private Series<double> myValues;
#endregion

#region Lifecycle Methods
protected override void OnStateChange() { ... }
protected override void OnBarUpdate() { ... }
#endregion

#region Properties
[NinjaScriptProperty]
[Display(Name = "Period", Order = 1, GroupName = "Parameters")]
public int Period { get; set; }
#endregion
```

### Before: Wrong Lifecycle State
```csharp
if (State == State.SetDefaults)
{
    ema1 = EMA(Close, Period);  // WRONG - Period not set yet
}
```

### After: Correct Lifecycle State
```csharp
if (State == State.SetDefaults)
{
    Period = 14;
}
else if (State == State.DataLoaded)
{
    ema1 = EMA(Close, Period);  // CORRECT - Period is now set
}
```

### Before: Inefficient Calculation
```csharp
protected override void OnBarUpdate()
{
    double pivot = (High[0] + Low[0] + Close[0]) / 3.0;
    // pivot recalculated every tick
}
```

### After: Cached with Series
```csharp
private Series<double> pivotSeries;

// In State.DataLoaded:
pivotSeries = new Series<double>(this);

protected override void OnBarUpdate()
{
    if (IsFirstTickOfBar)
        pivotSeries[0] = (High[0] + Low[0] + Close[0]) / 3.0;
}
```

### Before: No Early Return
```csharp
protected override void OnBarUpdate()
{
    double value = SMA(Close, 20)[0];  // Fails on early bars
}
```

### After: With Early Return
```csharp
protected override void OnBarUpdate()
{
    if (CurrentBar < 20)
        return;

    double value = SMA(Close, 20)[0];  // Safe
}
```

## Workflow

1. Read and analyze the target file
2. Identify refactoring type from $ARGUMENTS (or suggest best option)
3. Create a refactoring plan with specific before/after examples
4. Present plan for approval
5. Make changes incrementally after approval
6. Do NOT commit - I will test and commit manually

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
