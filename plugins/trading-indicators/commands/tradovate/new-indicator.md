---
description: Create a new Tradovate JavaScript indicator
argument-hint: <indicator_name>
allowed-tools: Read, Write, Edit, Glob, Grep, WebFetch, WebSearch
---

# Create New Tradovate Indicator

Create a new Tradovate JavaScript indicator. Arguments: $ARGUMENTS

## Before Writing Code

1. Discuss the indicator design with me before generating code
2. Wait for my approval before creating any files

## Required Structure

### Class Definition
```javascript
class IndicatorName {
    init() {
        // One-time initialization
    }

    map(d, i, history) {
        // Per-bar calculation
        // d = current bar data
        // i = bar index
        // history = historical data access
        return result;
    }

    filter() {
        // Optional validation
        return true;
    }
}
```

### Export Pattern
```javascript
const predef = require("./tools/predef");
const meta = require("./tools/meta");

module.exports = {
    name: "indicator-name",
    description: "Indicator description",
    calculator: IndicatorName,
    params: { /* parameters */ },
    plots: { /* plot definitions */ },
    inputType: meta.InputType.BARS,
    tags: ["Luther Barnum"],
    schemeStyles: { /* color schemes */ }
};
```

### File Naming
- Use `[IndicatorName]LB.js` or `[IndicatorName]ProLB.js` format
- Save to `/Users/lgbarn/Personal/Indicators/Tradovate/`

## Trading Context

Focus: /ES and /NQ futures, 5-minute timeframe
Key concepts: VWAP with bands, Session detection, Cumulative calculations

## Workflow

1. Ask what type of indicator
2. Ask about features to include
3. Present design for approval
4. Generate code after approval
5. Do NOT commit - I will test and commit manually
