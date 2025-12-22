---
description: Convert a Pine Script indicator to another platform
argument-hint: <filename> --to <ninja|tradovate>
allowed-tools: Read, Write, Edit, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Convert Pine Script Indicator

Convert a TradingView Pine Script indicator to NinjaScript or Tradovate. Arguments: $ARGUMENTS

## Before Converting

1. Read the source Pine Script file completely
2. Identify all inputs, calculations, and plots
3. Note any Pine-specific features that won't translate
4. Discuss the conversion plan with me before proceeding
5. Wait for my approval before creating the target file

## Conversion Mappings

### Data Access
| Pine Script | NinjaScript | Tradovate |
|-------------|-------------|-----------|
| `close` | `Close[0]` | `d.close()` |
| `close[1]` | `Close[1]` | `history.prior().close()` |
| `high` | `High[0]` | `d.high()` |
| `low` | `Low[0]` | `d.low()` |
| `volume` | `Volume[0]` | `d.volume()` |
| `hlc3` | `(High[0]+Low[0]+Close[0])/3` | `(d.high()+d.low()+d.close())/3` |

### Built-in Functions
| Pine Script | NinjaScript | Tradovate |
|-------------|-------------|-----------|
| `ta.sma(src, len)` | `SMA(src, len)[0]` | `SMA(len)(value)` |
| `ta.ema(src, len)` | `EMA(src, len)[0]` | `EMA(len)(value)` |
| `ta.highest(src, len)` | `MAX(src, len)[0]` | `MovingHigh(len)(value)` |
| `ta.lowest(src, len)` | `MIN(src, len)[0]` | `MovingLow(len)(value)` |
| `ta.stdev(src, len)` | `StdDev(src, len)[0]` | Custom calculation |
| `math.sqrt(x)` | `Math.Sqrt(x)` | `Math.sqrt(x)` |

### Inputs
| Pine Script | NinjaScript | Tradovate |
|-------------|-------------|-----------|
| `input.int(14, "Period")` | `public int Period { get; set; }` | `period: predef.paramSpecs.period(14)` |
| `input.float(1.0, "Mult")` | `public double Mult { get; set; }` | `{ type: ParamType.NUMBER, def: 1.0 }` |
| `input.bool(true, "Show")` | `public bool Show { get; set; }` | `{ type: ParamType.BOOLEAN, def: true }` |

### Session Detection
| Pine Script | NinjaScript | Tradovate |
|-------------|-------------|-----------|
| `ta.change(time("D")) != 0` | `Bars.IsFirstBarOfSession` | `d.tradeDate() !== this.lastDate` |

## Features That Won't Convert

**Manual handling required:**
- `request.security()` - Multi-timeframe not supported
- `alertcondition()` - Platform-specific alerts
- `label.new()`, `line.new()` - Dynamic drawing differs
- `plotshape()`, `plotchar()` - Platform-specific
- `barcolor()` - Not available on all platforms

## Workflow

1. Read source indicator from `/Users/lgbarn/Personal/Indicators/Tradingview/`
2. Parse and understand the logic
3. Present conversion plan showing:
   - What will convert cleanly
   - What needs manual adjustment
   - What cannot be converted
4. Wait for approval
5. Generate target file in appropriate location:
   - NinjaScript: `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
   - Tradovate: `/Users/lgbarn/Personal/Indicators/Tradovate/`
6. Add conversion comments for review
7. Do NOT commit - I will test and commit manually

## Output Format

Generated file should include:
```
// Converted from: [original filename]
// Source platform: Pine Script [version]
// Conversion date: [date]
// NOTE: Review sections marked // REVIEW for manual verification
```
