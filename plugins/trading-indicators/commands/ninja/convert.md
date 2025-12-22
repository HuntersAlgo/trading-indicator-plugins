---
description: Convert a NinjaScript indicator to another platform
argument-hint: <filename> --to <pine|tradovate>
allowed-tools: Read, Write, Edit, Glob, Grep, mcp__Ref__ref_search_documentation, mcp__Ref__ref_read_url, WebFetch
---

# Convert NinjaScript Indicator

Convert a NinjaTrader 8 NinjaScript indicator to Pine Script or Tradovate. Arguments: $ARGUMENTS

## Before Converting

1. Read the source NinjaScript file completely
2. Identify all properties, calculations, and plots
3. Note any NinjaScript-specific features that won't translate
4. Discuss the conversion plan with me before proceeding
5. Wait for my approval before creating the target file

## Conversion Mappings

### Data Access
| NinjaScript | Pine Script | Tradovate |
|-------------|-------------|-----------|
| `Close[0]` | `close` | `d.close()` |
| `Close[1]` | `close[1]` | `history.prior().close()` |
| `High[0]` | `high` | `d.high()` |
| `Low[0]` | `low` | `d.low()` |
| `Volume[0]` | `volume` | `d.volume()` |

### Built-in Indicators
| NinjaScript | Pine Script | Tradovate |
|-------------|-------------|-----------|
| `SMA(src, len)[0]` | `ta.sma(src, len)` | `SMA(len)(value)` |
| `EMA(src, len)[0]` | `ta.ema(src, len)` | `EMA(len)(value)` |
| `MAX(src, len)[0]` | `ta.highest(src, len)` | `MovingHigh(len)(value)` |
| `MIN(src, len)[0]` | `ta.lowest(src, len)` | `MovingLow(len)(value)` |
| `StdDev(src, len)[0]` | `ta.stdev(src, len)` | Custom calculation |
| `ATR(len)[0]` | `ta.atr(len)` | Custom calculation |

### Properties
| NinjaScript | Pine Script | Tradovate |
|-------------|-------------|-----------|
| `public int Period` | `input.int(def, "Period")` | `period: predef.paramSpecs.period(def)` |
| `public double Mult` | `input.float(def, "Mult")` | `{ type: ParamType.NUMBER, def }` |
| `public bool Show` | `input.bool(def, "Show")` | `{ type: ParamType.BOOLEAN, def }` |

### Session Detection
| NinjaScript | Pine Script | Tradovate |
|-------------|-------------|-----------|
| `Bars.IsFirstBarOfSession` | `ta.change(time("D")) != 0` | `d.tradeDate() !== this.lastDate` |

### State/Lifecycle
| NinjaScript | Pine Script | Tradovate |
|-------------|-------------|-----------|
| `State.SetDefaults` | Top of script | `module.exports` defaults |
| `State.DataLoaded` | `var` declarations | `init()` method |
| `OnBarUpdate()` | Main script body | `map()` method |
| `CurrentBar < n` | `bar_index < n` | `i < n` |

## Features That Won't Convert

**Manual handling required:**
- `Draw.Rectangle()`, `Draw.Line()` - Drawing APIs differ
- Multi-instrument support - Not available
- Strategy methods - Indicator only
- `SessionIterator` - Complex session handling

## Workflow

1. Read source indicator from `/Users/lgbarn/Personal/Indicators/Ninjatrader/`
2. Parse and understand the logic (ignore auto-generated code section)
3. Present conversion plan showing:
   - What will convert cleanly
   - What needs manual adjustment
   - What cannot be converted
4. Wait for approval
5. Generate target file in appropriate location:
   - Pine Script: `/Users/lgbarn/Personal/Indicators/Tradingview/`
   - Tradovate: `/Users/lgbarn/Personal/Indicators/Tradovate/`
6. Add conversion comments for review
7. Do NOT commit - I will test and commit manually

## Output Format

Generated file should include:
```
// Converted from: [original filename]
// Source platform: NinjaTrader 8
// Conversion date: [date]
// NOTE: Review sections marked // REVIEW for manual verification
```
