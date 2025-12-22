---
description: Create a new NinjaTrader 8 NinjaScript indicator
argument-hint: <indicator_name>
allowed-tools: Read, Write, Edit, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Create New NinjaTrader Indicator

Create a new NinjaTrader 8 NinjaScript indicator. Arguments: $ARGUMENTS

## Before Writing Code

1. Use doc-researcher agent or Ref MCP to verify NinjaTrader 8 API
2. Discuss the indicator design with me before generating code
3. Wait for my approval before creating any files

## Required Structure

### Namespace
```csharp
namespace NinjaTrader.NinjaScript.Indicators.LB
{
    public class [IndicatorName]LB : Indicator
    {
        // Implementation
    }
}
```

### Header
```csharp
// Author: Luther Barnum
// [Indicator Name] - [Description]
```

### Lifecycle Methods
- `OnStateChange()` - Handle State.SetDefaults, State.Configure, State.Active
- `OnBarUpdate()` - Per-bar calculations

### Properties
```csharp
[NinjaScriptProperty]
[Display(Name = "PropertyName", Order = 1, GroupName = "Parameters")]
[Range(1, int.MaxValue)]
public int PropertyName { get; set; }
```

### File Naming
- Use `[IndicatorName]LB.cs` format
- Save to `/Users/lgbarn/Personal/Indicators/Ninjatrader/`

## Trading Context

Focus: /ES and /NQ futures, 5-minute timeframe
Key concepts: VWAP with bands, Initial Balance, Pivots

## Workflow

1. Ask what type of indicator
2. Ask about features to include
3. Verify API with documentation
4. Present design for approval
5. Generate code after approval
6. Do NOT commit - I will test and commit manually
