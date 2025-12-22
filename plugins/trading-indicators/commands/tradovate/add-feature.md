---
description: Add a feature to an existing Tradovate indicator
argument-hint: <filename> <feature>
allowed-tools: Read, Write, Edit, Glob, Grep, WebFetch, WebSearch
---

# Add Feature to Tradovate Indicator

Add a feature to an existing Tradovate JavaScript indicator. Arguments: $ARGUMENTS

## Before Making Changes

1. Read the target file to understand current structure
2. Identify correct insertion points (class methods, exports)
3. Discuss the approach with me before making changes
4. Wait for my approval before editing

## Supported Features

### Calculations
- VWAP with standard deviation bands
- Session detection and reset
- Cumulative sums
- Moving averages

### Parameters
- New param definitions
- Parameter validation
- Default values

### Plots
- Additional plot lines
- Color schemes (dark/light)
- Plot styles

### Session Handling
- Chart type reset (per trading day)
- Session type reset (specific time)
- Rolling window reset

## Structure Considerations

### Adding to init()
```javascript
init() {
    this.newValue = 0;
    // existing initializations...
}
```

### Adding to map()
```javascript
map(d, i, history) {
    // Add calculations
    result.newPlot = this.newValue;
    return result;
}
```

### Adding to exports
```javascript
params: {
    newParam: predef.paramSpecs.period(14)
},
plots: {
    newPlot: { title: "New Plot" }
}
```

## Workflow

1. Read and analyze the target file
2. Identify what feature to add from $ARGUMENTS
3. Present proposed changes for approval
4. Make changes after approval
5. Do NOT commit - I will test and commit manually

## File Location

Default search path: `/Users/lgbarn/Personal/Indicators/Tradovate/`
