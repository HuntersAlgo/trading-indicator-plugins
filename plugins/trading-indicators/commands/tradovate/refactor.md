---
description: Refactor an existing Tradovate JavaScript indicator for better organization and performance
argument-hint: <filename> [--organize|--validate|--optimize|--cleanup]
allowed-tools: Read, Write, Edit, Glob, Grep, WebFetch, WebSearch
---

# Refactor Tradovate Indicator

Refactor an existing Tradovate JavaScript indicator. Arguments: $ARGUMENTS

## Before Refactoring

1. Read the target file completely to understand current structure
2. Identify improvement opportunities (organization, validation, performance)
3. Use WebSearch to verify any API patterns if needed
4. Present a refactoring plan with specific changes
5. Wait for my approval before making any edits

## Refactoring Types

### --organize (Code Organization)
- Order class methods: init() → map() → filter()
- Group related code with comments
- Organize module.exports sections:
  - Required fields first (name, description, calculator)
  - params, validate, plots
  - inputType, tags, schemeStyles
- Standardize naming conventions

### --validate (Add Validation)
- Add validate() function for parameter checking
- Add filter() method to hide invalid data points
- Add null/undefined checks in map()
- Use `predef.filters.isNumber()` for plot validation

### --optimize (Performance)
- Initialize SMA/EMA helpers in init() instead of map()
- Cache history lookups
- Reduce redundant calculations
- Use early returns for insufficient data
- Optimize session detection

### --cleanup (Code Cleanup)
- Remove unused imports
- Remove unused parameters
- Simplify complex conditional logic
- Remove commented-out code
- Fix inconsistent indentation

## Refactoring Patterns

### Before: No Organization
```javascript
module.exports = {
    schemeStyles: { ... },
    name: "my-indicator",
    calculator: MyClass,
    params: { ... },
    description: "...",
    plots: { ... }
};
```

### After: Organized Exports
```javascript
module.exports = {
    // Required
    name: "my-indicator",
    description: "My Indicator Description",
    calculator: MyClass,

    // Parameters
    params: {
        period: predef.paramSpecs.period(14)
    },

    // Validation
    validate(obj) {
        if (obj.period < 1) {
            return meta.error("period", "Period must be >= 1");
        }
    },

    // Plots
    plots: {
        value: { title: "Value" }
    },

    // Configuration
    inputType: meta.InputType.BARS,
    tags: ["Luther Barnum"],

    // Styling
    schemeStyles: {
        dark: {
            value: predef.styles.plot("#00FF00")
        }
    }
};
```

### Before: No Validation
```javascript
module.exports = {
    params: {
        fast: predef.paramSpecs.period(3),
        slow: predef.paramSpecs.period(10)
    }
    // No validate function
};
```

### After: With Validation
```javascript
module.exports = {
    params: {
        fast: predef.paramSpecs.period(3),
        slow: predef.paramSpecs.period(10)
    },
    validate(obj) {
        if (obj.slow <= obj.fast) {
            return meta.error("slow", "Slow must be greater than fast");
        }
    }
};
```

### Before: Inefficient Initialization
```javascript
map(d, i, history) {
    const sma = SMA(this.props.period);  // Created every bar!
    return { value: sma(d.value()) };
}
```

### After: Proper Initialization
```javascript
init() {
    this.sma = SMA(this.props.period);  // Created once
}

map(d, i, history) {
    return { value: this.sma(d.value()) };
}
```

### Before: No Filter
```javascript
map(d, i, history) {
    let signal;
    if (i >= this.props.period) {
        signal = this.sma(d.value());
    }
    return { signal };  // undefined on early bars
}
// No filter - plots undefined values
```

### After: With Filter
```javascript
map(d, i, history) {
    if (i < this.props.period - 1) {
        return { signal: undefined };
    }
    return { signal: this.sma(d.value()) };
}

filter(d) {
    return predef.filters.isNumber(d.signal);
}
```

### Before: No History Checks
```javascript
map(d, i, history) {
    const prev = history.prior();
    const change = d.close() - prev.close();  // Crashes if prev is null
}
```

### After: Safe History Access
```javascript
map(d, i, history) {
    const prev = history.prior();
    if (!prev) {
        return { change: 0 };
    }
    const change = d.close() - prev.close();
    return { change };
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

Default search path: `/Users/lgbarn/Personal/Indicators/Tradovate/`
