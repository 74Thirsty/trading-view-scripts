//@version=6
indicator("STRATAGEM // PREDATOR v3.1", shorttitle="PREDv3.1", overlay=true, max_lines_count=50, max_labels_count=150)

// ============================================================
// STRATAGEM // PREDATOR v3.1
// ADAPTIVE MARKET INTELLIGENCE
// LONG-ONLY | BUY / HOLD / SELL / WAIT
// 1M EXECUTION | 5M / 15M / 1H / 4H CONFIRMATION
//
// Revision notes vs v3.0:
//  1. Stop/target are no longer evaluated on the entry bar itself.
//  2. Target now uses the nearer of the ATR target and the Fibonacci
//     1.618 extension (the previous version computed this and never used it).
//  3. R:R shown is the live R:R of the open position, not only the plan.
//  4. Closed-trade outcome tracking (wins, losses, win rate, average R) added
//     to the dashboard.
//  5. na-safe clamping: an early or missing series no longer poisons the
//     tactical/fusion scores.
//  6. Execution readiness also accepts seconds charts.
//  7. SELL long-exit and SELL alert are separated cleanly.
// ============================================================

// -------------------- CONFIGURATION --------------------

gCore = "01 // CORE ENGINE"
gMTF = "02 // MULTI-TIMEFRAME"
gSignals = "03 // SIGNAL INTELLIGENCE"
gStructure = "04 // LIQUIDITY & FIBONACCI"
gRisk = "05 // RISK & FORECAST"
gVisual = "06 // VISUAL SYSTEM"

fastLen = input.int(5, "Fast EMA", minval=2, group=gCore)
slowLen = input.int(13, "Slow EMA", minval=3, group=gCore)
rsiLen = input.int(7, "RSI Length", minval=2, group=gCore)
atrLen = input.int(14, "ATR Length", minval=2, group=gCore)
volumeLen = input.int(20, "Volume Baseline", minval=2, group=gCore)
velocityLen = input.int(9, "Velocity Lookback", minval=3, group=gCore)

adxLen = input.int(14, "ADX Length", minval=2, group=gCore)
adxSmooth = input.int(14, "ADX Smoothing", minval=2, group=gCore)

bullThreshold = input.float(30, "Bullish Fusion Threshold", group=gSignals)
sellThreshold = input.float(-25, "Bearish Fusion Threshold", group=gSignals)
minConfidence = input.float(45, "Minimum BUY Confidence", minval=0, maxval=100, group=gSignals)
minRVOL = input.float(0.80, "Minimum Relative Volume", minval=0, step=0.05, group=gSignals)
minADX = input.float(15, "Minimum Trend Strength", minval=1, group=gSignals)

pivotLen = input.int(5, "Swing Pivot Length", minval=2, maxval=30, group=gStructure)
sweepLen = input.int(20, "Liquidity Sweep Lookback", minval=3, group=gStructure)
breakoutLen = input.int(20, "Breakout Lookback", minval=3, group=gStructure)

stopATR = input.float(1.2, "Stop ATR Multiplier", minval=0.1, step=0.1, group=gRisk)
targetATR = input.float(2.0, "Target ATR Multiplier", minval=0.1, step=0.1, group=gRisk)
forecastBars = input.int(3, "Forecast Horizon", minval=1, maxval=20, group=gRisk)
forecastATR = input.float(0.5, "Forecast ATR Limit", minval=0.05, step=0.05, group=gRisk)

showDashboard = input.bool(true, "Landscape Dashboard", group=gVisual)
showEMAs = input.bool(true, "Show EMAs", group=gVisual)
showVWAP = input.bool(true, "Show VWAP", group=gVisual)
showFib = input.bool(true, "Show Fibonacci Levels", group=gVisual)
showRisk = input.bool(true, "Show Long Risk Levels", group=gVisual)
showForecast = input.bool(true, "Show Forecast", group=gVisual)
showSignals = input.bool(true, "Show BUY / SELL Markers", group=gVisual)

// -------------------- COLORS --------------------

green = color.rgb(0, 255, 145)
red = color.rgb(255, 45, 75)
blue = color.rgb(0, 180, 255)
gold = color.rgb(255, 190, 40)
purple = color.rgb(180, 105, 255)
dark = color.rgb(5, 10, 18)
panel = color.rgb(12, 23, 36)
muted = color.rgb(130, 150, 170)
neutral = color.rgb(170, 180, 195)

// -------------------- UTILITIES --------------------

// na-safe clamp: a missing series contributes 0 instead of poisoning the score.
f_clamp(float x, float lo, float hi) =>
    na(x) ? 0.0 : math.max(lo, math.min(hi, x))

f_htfScore() =>
    float f = ta.ema(close, 21)[1]
    float s = ta.ema(close, 55)[1]
    float r = ta.rsi(close, 14)[1]
    float m = ta.roc(close, 5)[1]
    float a = ta.atr(14)[1]
    float safeA = math.max(nz(a, syminfo.mintick), syminfo.mintick)
    float t = f_clamp((f-s)/safeA, -1, 1)
    float rs = f_clamp((r-50)/50, -1, 1)
    float ms = f_clamp(m/1.0, -1, 1)
    (t*0.55 + rs*0.25 + ms*0.20)*100

// -------------------- TIMEFRAME VALIDATION --------------------

chartReady = timeframe.isseconds or (timeframe.isminutes and timeframe.multiplier == 1)

// -------------------- MULTI-TIMEFRAME INTELLIGENCE --------------------

// Every HTF value comes from the previous completed candle.
// lookahead_on is used only with the one-bar offset in f_htfScore().

score5 = nz(request.security(syminfo.tickerid, "5", f_htfScore(), gaps=barmerge.gaps_off, lookahead=barmerge.lookahead_on))
score15 = nz(request.security(syminfo.tickerid, "15", f_htfScore(), gaps=barmerge.gaps_off, lookahead=barmerge.lookahead_on))
score60 = nz(request.security(syminfo.tickerid, "60", f_htfScore(), gaps=barmerge.gaps_off, lookahead=barmerge.lookahead_on))
score240 = nz(request.security(syminfo.tickerid, "240", f_htfScore(), gaps=barmerge.gaps_off, lookahead=barmerge.lookahead_on))

// -------------------- TACTICAL DATA --------------------

atr = ta.atr(atrLen)
safeATR = math.max(nz(atr, syminfo.mintick), syminfo.mintick)

emaFast = ta.ema(close, fastLen)
emaSlow = ta.ema(close, slowLen)

rsi = ta.rsi(close, rsiLen)
roc = ta.roc(close, 3)

vwap = ta.vwap(hlc3)
safeVWAP = nz(vwap, close)

volumeAverage = ta.sma(volume, volumeLen)
volumeRatio = not na(volumeAverage) and volumeAverage > 0 ? volume/volumeAverage : na

// -------------------- VELOCITY / ACCELERATION --------------------

lrNow = ta.linreg(close, velocityLen, 0)
lrPrevious = ta.linreg(close, velocityLen, 1)

velocity = lrNow-lrPrevious
acceleration = velocity-nz(velocity[1], velocity)

velocityScore = f_clamp(velocity*forecastBars/safeATR, -1, 1)
accelerationScore = f_clamp(acceleration*forecastBars*forecastBars/safeATR, -1, 1)

// -------------------- ORDER FLOW PROXY --------------------

// Candle-pressure volume estimate.
// This is NOT exchange-level bid/ask delta or actual order flow.

candleRange = math.max(high-low, syminfo.mintick)
candlePressure = (2*close-high-low)/candleRange

pressureVolume = candlePressure*nz(volume, 0)
pressureAverage = ta.ema(pressureVolume, 5)

flowScore = not na(volumeAverage) and volumeAverage > 0 ? f_clamp(pressureAverage/volumeAverage, -1, 1) : 0

// -------------------- TREND / MOMENTUM --------------------

trendScore = f_clamp((emaFast-emaSlow)/safeATR, -1, 1)
rsiScore = f_clamp((rsi-50)/50, -1, 1)
rocScore = f_clamp(roc/0.30, -1, 1)
vwapScore = f_clamp((close-safeVWAP)/safeATR, -1, 1)

volumeScore = na(volumeRatio) ? 0 : f_clamp((volumeRatio-1)/1.5, -1, 1)*math.sign(nz(roc, 0))

tacticalScore = (
     velocityScore*0.20 +
     accelerationScore*0.05 +
     trendScore*0.20 +
     rsiScore*0.15 +
     rocScore*0.15 +
     vwapScore*0.10 +
     volumeScore*0.10 +
     flowScore*0.05
)*100

// -------------------- ADX / DIRECTIONAL STRENGTH --------------------

[plusDI, minusDI, adx] = ta.dmi(adxLen, adxSmooth)

trendText = adx >= 40 ? "EXTREME" :
     adx >= 25 ? "STRONG" :
     adx >= minADX ? "DEVELOPING" : "WEAK"

// -------------------- FIBONACCI SWING ENGINE --------------------

pivotHigh = ta.pivothigh(high, pivotLen, pivotLen)
pivotLow = ta.pivotlow(low, pivotLen, pivotLen)

var float swingHigh = na
var float swingLow = na
var int swingHighBar = na
var int swingLowBar = na

if not na(pivotLow)
    swingLow := pivotLow
    swingLowBar := bar_index-pivotLen

if not na(pivotHigh)
    swingHigh := pivotHigh
    swingHighBar := bar_index-pivotLen

fibValid = not na(swingLow) and not na(swingHigh) and not na(swingLowBar) and not na(swingHighBar) and swingHighBar > swingLowBar and swingHigh > swingLow

swingRange = fibValid ? swingHigh-swingLow : na

fib382 = fibValid ? swingHigh-swingRange*0.382 : na
fib500 = fibValid ? swingHigh-swingRange*0.500 : na
fib618 = fibValid ? swingHigh-swingRange*0.618 : na
fib786 = fibValid ? swingHigh-swingRange*0.786 : na
fibExtension = fibValid ? swingLow+swingRange*1.618 : na

fibZone = fibValid and close <= fib382 and close >= fib618
fibDeepZone = fibValid and close <= fib618 and close >= fib786

fibText = not fibValid ? "WAITING" :
     fibDeepZone ? "DEEP RETRACE" :
     fibZone ? "GOLDEN ZONE" : "OUTSIDE ZONE"

fibColor = fibZone ? green : fibDeepZone ? gold : muted

// -------------------- LIQUIDITY SWEEP ENGINE --------------------

// Detect a move below recent lows followed by a close back above.
// This is a potential sell-side liquidity sweep and reclaim.

priorLiquidityLow = ta.lowest(low[1], sweepLen)

liquiditySweep = not na(priorLiquidityLow) and low < priorLiquidityLow and close > priorLiquidityLow and barstate.isconfirmed

// -------------------- BREAKOUT / RETEST ENGINE --------------------

priorResistance = ta.highest(high[1], breakoutLen)

breakout = not na(priorResistance) and close > priorResistance and barstate.isconfirmed

retest = not na(priorResistance) and low <= priorResistance and close > priorResistance and close > open and barstate.isconfirmed

// -------------------- MARKET REGIME --------------------

atrAverage = ta.sma(atr, 50)

volatilityRatio = not na(atrAverage) and atrAverage > 0 ? atr/atrAverage : 1.0

regimeText = volatilityRatio > 1.30 and adx >= minADX ? "TREND EXPANSION" :
     volatilityRatio > 1.30 ? "VOL EXPANSION" :
     volatilityRatio < 0.75 ? "COMPRESSION" :
     adx >= 25 ? "DIRECTIONAL TREND" : "RANGE / BALANCED"

regimeColor = volatilityRatio > 1.30 ? gold : adx >= 25 ? blue : neutral

// -------------------- FIVE-TIMEFRAME FUSION --------------------

// Weighted directional model.
// Score range approximately -100 to +100.

fusionScore = (
     score240*0.15 +
     score60*0.30 +
     score15*0.20 +
     score5*0.15 +
     tacticalScore*0.20
)

// -------------------- MTF AGREEMENT --------------------

bullCount = (score5 > 0 ? 1 : 0) +
     (score15 > 0 ? 1 : 0) +
     (score60 > 0 ? 1 : 0) +
     (score240 > 0 ? 1 : 0) +
     (tacticalScore > 0 ? 1 : 0)

bearCount = (score5 < 0 ? 1 : 0) +
     (score15 < 0 ? 1 : 0) +
     (score60 < 0 ? 1 : 0) +
     (score240 < 0 ? 1 : 0) +
     (tacticalScore < 0 ? 1 : 0)

agreement = math.max(bullCount, bearCount)/5.0

// -------------------- INDEPENDENT CONFIDENCE --------------------

// This is a heuristic agreement score, not a probability.

participationScore = na(volumeRatio) ? 0 : f_clamp(volumeRatio/1.5, 0, 1)

adxScore = f_clamp(adx/40, 0, 1)

flowConfirmation = math.abs(flowScore)

structureConfirmation = (fibZone ? 0.4 : 0) +
     (liquiditySweep ? 0.35 : 0) +
     (breakout or retest ? 0.25 : 0)

confidence = f_clamp(
     agreement*0.45 +
     participationScore*0.20 +
     adxScore*0.15 +
     flowConfirmation*0.10 +
     structureConfirmation*0.10,
     0, 1
)*100

confidenceText = confidence >= 80 ? "ELITE" :
     confidence >= 65 ? "HIGH" :
     confidence >= 45 ? "MODERATE" : "LOW"

// -------------------- DIRECTIONAL STATE --------------------

bullishBias = fusionScore >= bullThreshold and score60 > 0 and tacticalScore > 0

bearishBias = fusionScore <= sellThreshold and tacticalScore < 0

// -------------------- BUY QUALIFICATION --------------------

// No short entries are generated.
// Structure bonuses improve confidence but are not mandatory.

buyReady = chartReady and
     bullishBias and
     score15 > 0 and
     close > safeVWAP and
     emaFast > emaSlow and
     plusDI > minusDI and
     adx >= minADX and
     not na(volumeRatio) and
     volumeRatio >= minRVOL and
     confidence >= minConfidence

// -------------------- EARLY SELL WARNING --------------------

// An early warning is intentionally less restrictive than SELL.

sellWarning = chartReady and
     fusionScore < 0 and
     tacticalScore < -10 and
     close < safeVWAP and
     emaFast < emaSlow

// -------------------- CONFIRMED SELL CONDITIONS --------------------

// SELL means bearish downside conditions.
// It never opens a short position.

sellReady = chartReady and
     bearishBias and
     close < safeVWAP and
     emaFast < emaSlow and
     minusDI > plusDI and
     barstate.isconfirmed

sellFire = sellReady and not sellReady[1]

// -------------------- LONG RISK LEVELS --------------------

// ATR plan target, improved by the Fibonacci extension when it sits
// between the entry and the ATR target. (Defined before use.)

fibTargetValid = fibValid and fibExtension > close

planTarget = fibTargetValid ? math.min(close+safeATR*targetATR, fibExtension) : close+safeATR*targetATR

planRR = (planTarget-close)/math.max(safeATR*stopATR, syminfo.mintick)

// -------------------- LONG POSITION STATE --------------------

var bool longActive = false
var float trackedEntry = na
var float trackedStop = na
var float trackedTarget = na

var int tradeWins = 0
var int tradeLosses = 0
var float tradeRSum = 0.0

buySignal = buyReady and not longActive and barstate.isconfirmed
sellExit = sellReady and longActive
sellSignal = barstate.isconfirmed and (sellExit or sellFire)

bool enteredThisBar = false

if buySignal
    longActive := true
    enteredThisBar := true
    trackedEntry := close
    trackedStop := close-safeATR*stopATR
    trackedTarget := planTarget

// Exits are evaluated only after the entry bar.
// A stop hit takes precedence over a target hit and over a SELL exit.
float exitPrice = na

if longActive and not enteredThisBar and not na(trackedStop) and not na(trackedTarget)
    if low <= trackedStop
        exitPrice := trackedStop
    else if high >= trackedTarget
        exitPrice := trackedTarget

if longActive and na(exitPrice) and sellExit
    exitPrice := close

if not na(exitPrice)
    float rMult = (exitPrice-trackedEntry)/math.max(trackedEntry-trackedStop, syminfo.mintick)
    if exitPrice > trackedEntry
        tradeWins += 1
    else
        tradeLosses += 1
    tradeRSum += rMult
    longActive := false
    trackedEntry := na
    trackedStop := na
    trackedTarget := na

closedTrades = tradeWins+tradeLosses
winRate = closedTrades > 0 ? tradeWins*100.0/closedTrades : na
avgR = closedTrades > 0 ? tradeRSum/closedTrades : na

// -------------------- EXECUTION STATE --------------------

stateText = sellReady ? "SELL ▼" :
     sellWarning ? "SELL WARNING !" :
     longActive ? "HOLD ◆" :
     buyReady ? "BUY ▲" : "WAIT ◇"

stateColor = sellReady ? red :
     sellWarning ? gold :
     longActive ? blue :
     buyReady ? green : neutral

// -------------------- FORECAST ENGINE --------------------

// Bounded velocity / acceleration extrapolation.
// Forecast is an estimate, not a guaranteed target.

rawForecast = velocity*forecastBars +
     acceleration*0.5*forecastBars*forecastBars

forecastMove = f_clamp(rawForecast, -safeATR*forecastATR, safeATR*forecastATR)

projectedPrice = close+forecastMove

forecastDirection = projectedPrice > close ? 1 : projectedPrice < close ? -1 : 0

var line forecastLine = na

if barstate.islast and showForecast
    if na(forecastLine)
        forecastLine := line.new(bar_index, close, bar_index+forecastBars, projectedPrice, color=forecastDirection > 0 ? green : forecastDirection < 0 ? red : neutral, width=3, style=line.style_dashed)
    else
        line.set_xy1(forecastLine, bar_index, close)
        line.set_xy2(forecastLine, bar_index+forecastBars, projectedPrice)
        line.set_color(forecastLine, forecastDirection > 0 ? green : forecastDirection < 0 ? red : neutral)

if barstate.islast and not showForecast and not na(forecastLine)
    line.delete(forecastLine)
    forecastLine := na

// -------------------- FORECAST PERFORMANCE --------------------

// Every completed bar creates one forecast record.
// After the configured horizon, compare forecast direction
// and projected price with actual price.

var float[] forecastTargets = array.new_float()
var float[] forecastOrigins = array.new_float()
var int[] forecastDueBars = array.new_int()
var int[] forecastDirections = array.new_int()

var int forecastCorrect = 0
var int forecastTotal = 0
var float forecastErrorSum = 0.0

if barstate.isconfirmed and not na(projectedPrice)
    array.push(forecastTargets, projectedPrice)
    array.push(forecastOrigins, close)
    array.push(forecastDueBars, bar_index+forecastBars)
    array.push(forecastDirections, forecastDirection)

    if array.size(forecastTargets) > 250
        array.shift(forecastTargets)
        array.shift(forecastOrigins)
        array.shift(forecastDueBars)
        array.shift(forecastDirections)

while array.size(forecastDueBars) > 0 and array.get(forecastDueBars, 0) <= bar_index
    float predicted = array.shift(forecastTargets)
    float origin = array.shift(forecastOrigins)
    array.shift(forecastDueBars)
    int predictedDirection = array.shift(forecastDirections)

    int actualDirection = close > origin ? 1 : close < origin ? -1 : 0

    if predictedDirection == actualDirection
        forecastCorrect += 1

    forecastTotal += 1
    forecastErrorSum += origin != 0 ? math.abs(close-predicted)/math.abs(origin)*100 : 0

forecastAccuracy = forecastTotal > 0 ? forecastCorrect*100.0/forecastTotal : na

forecastMAE = forecastTotal > 0 ? forecastErrorSum/forecastTotal : na

// -------------------- LIVE RISK DISPLAY --------------------

currentStop = longActive ? trackedStop : na
currentTarget = longActive ? trackedTarget : na

liveRR = longActive and not na(trackedEntry) and not na(trackedStop) and not na(trackedTarget) ? (trackedTarget-trackedEntry)/math.max(trackedEntry-trackedStop, syminfo.mintick) : planRR

plot(showRisk and longActive ? currentStop : na, "PREDATOR LONG STOP", color=red, linewidth=2, style=plot.style_linebr)
plot(showRisk and longActive ? currentTarget : na, "PREDATOR LONG TARGET", color=green, linewidth=2, style=plot.style_linebr)

// -------------------- FIBONACCI CHART VISUALS --------------------

plot(showFib and fibValid ? fib382 : na, "FIB 0.382", color=color.new(blue, 35), style=plot.style_linebr)
plot(showFib and fibValid ? fib500 : na, "FIB 0.500", color=color.new(gold, 25), style=plot.style_linebr)
plot(showFib and fibValid ? fib618 : na, "FIB 0.618", color=color.new(green, 20), linewidth=2, style=plot.style_linebr)
plot(showFib and fibValid ? fib786 : na, "FIB 0.786", color=color.new(purple, 35), style=plot.style_linebr)
plot(showFib and fibValid ? fibExtension : na, "FIB 1.618 EXTENSION", color=color.new(green, 55), style=plot.style_linebr)

// -------------------- CHART VISUALS --------------------

plot(showEMAs ? emaFast : na, "PREDATOR FAST EMA", color=green, linewidth=2)
plot(showEMAs ? emaSlow : na, "PREDATOR SLOW EMA", color=blue, linewidth=2)
plot(showVWAP ? vwap : na, "PREDATOR VWAP", color=gold, linewidth=2)

plotshape(showSignals and buySignal, title="PREDATOR BUY", style=shape.labelup, location=location.belowbar, color=green, text="BUY ▲", textcolor=color.black, size=size.small)

plotshape(showSignals and sellSignal, title="PREDATOR SELL", style=shape.labeldown, location=location.abovebar, color=red, text="SELL ▼", textcolor=color.white, size=size.small)

plotshape(showSignals and sellWarning and not sellReady, title="PREDATOR SELL WARNING", style=shape.labeldown, location=location.abovebar, color=gold, text="WARNING", textcolor=color.black, size=size.tiny)

plotshape(showSignals and liquiditySweep, title="LIQUIDITY SWEEP", style=shape.diamond, location=location.belowbar, color=purple, text="SWEEP", textcolor=color.white, size=size.tiny)

plotshape(showSignals and breakout, title="BREAKOUT", style=shape.triangleup, location=location.belowbar, color=blue, text="BREAK", textcolor=blue, size=size.tiny)

plotshape(showSignals and retest, title="RETEST", style=shape.circle, location=location.belowbar, color=green, size=size.tiny)

// -------------------- ALERT CONDITIONS --------------------

alertcondition(buySignal, "PREDATOR // BUY", "PREDATOR: Qualified long-only BUY conditions.")
alertcondition(sellSignal, "PREDATOR // SELL", "PREDATOR: Bearish SELL conditions. Review long exposure.")
alertcondition(sellWarning and not sellReady, "PREDATOR // EARLY SELL WARNING", "PREDATOR: Early bearish deterioration detected.")
alertcondition(liquiditySweep, "PREDATOR // LIQUIDITY SWEEP", "PREDATOR: Potential sell-side liquidity sweep and reclaim.")
alertcondition(breakout, "PREDATOR // BREAKOUT", "PREDATOR: Resistance breakout detected.")
alertcondition(retest, "PREDATOR // RETEST", "PREDATOR: Potential breakout retest detected.")

// -------------------- LANDSCAPE COMMAND DASHBOARD --------------------

var table hud = table.new(position.top_center, 8, 6, bgcolor=dark, frame_color=blue, frame_width=2, border_color=color.rgb(35, 55, 75), border_width=1)

if barstate.isfirst
    table.merge_cells(hud, 0, 0, 7, 0)

if barstate.islast and showDashboard

    // TITLE
    table.cell(hud, 0, 0, "S T R A T A G E M     //     P R E D A T O R   v3.1     |     ADAPTIVE MARKET INTELLIGENCE", text_color=blue, bgcolor=panel, text_size=size.normal)

    // HEADER ROW
    table.cell(hud, 0, 1, "ENGINE", text_color=muted, bgcolor=panel)
    table.cell(hud, 1, 1, "4H BIAS", text_color=muted, bgcolor=panel)
    table.cell(hud, 2, 1, "1H BIAS", text_color=muted, bgcolor=panel)
    table.cell(hud, 3, 1, "15M", text_color=muted, bgcolor=panel)
    table.cell(hud, 4, 1, "5M", text_color=muted, bgcolor=panel)
    table.cell(hud, 5, 1, "1M TACTICAL", text_color=muted, bgcolor=panel)
    table.cell(hud, 6, 1, "FUSION", text_color=muted, bgcolor=panel)
    table.cell(hud, 7, 1, "CONFIDENCE", text_color=muted, bgcolor=panel)

    // DIRECTION ROW
    table.cell(hud, 0, 2, stateText, text_color=stateColor, bgcolor=color.new(stateColor, 82), text_size=size.normal)
    table.cell(hud, 1, 2, score240 > 0 ? "BULL ▲" : score240 < 0 ? "BEAR ▼" : "NEUTRAL", text_color=score240 > 0 ? green : score240 < 0 ? red : neutral, bgcolor=dark)
    table.cell(hud, 2, 2, score60 > 0 ? "BULL ▲" : score60 < 0 ? "BEAR ▼" : "NEUTRAL", text_color=score60 > 0 ? green : score60 < 0 ? red : neutral, bgcolor=dark)
    table.cell(hud, 3, 2, str.tostring(score15, "#.0"), text_color=score15 > 0 ? green : red, bgcolor=dark)
    table.cell(hud, 4, 2, str.tostring(score5, "#.0"), text_color=score5 > 0 ? green : red, bgcolor=dark)
    table.cell(hud, 5, 2, str.tostring(tacticalScore, "#.0"), text_color=tacticalScore > 0 ? green : red, bgcolor=dark)
    table.cell(hud, 6, 2, str.tostring(fusionScore, "#.0"), text_color=fusionScore > 0 ? green : red, bgcolor=panel)
    table.cell(hud, 7, 2, str.tostring(confidence, "#.0")+" | "+confidenceText, text_color=confidence >= 65 ? green : gold, bgcolor=dark)

    // MARKET INTELLIGENCE ROW
    table.cell(hud, 0, 3, "MARKET", text_color=muted, bgcolor=panel)
    table.cell(hud, 1, 3, regimeText, text_color=regimeColor, bgcolor=dark)
    table.cell(hud, 2, 3, "ADX "+str.tostring(adx, "#.0"), text_color=adx >= 25 ? green : gold, bgcolor=dark)
    table.cell(hud, 3, 3, "RVOL "+(na(volumeRatio) ? "N/A" : str.tostring(volumeRatio, "#.00")+"x"), text_color=not na(volumeRatio) and volumeRatio >= 1 ? green : gold, bgcolor=dark)
    table.cell(hud, 4, 3, close >= safeVWAP ? "VWAP ABOVE" : "VWAP BELOW", text_color=close >= safeVWAP ? green : red, bgcolor=dark)
    table.cell(hud, 5, 3, "FLOW "+str.tostring(flowScore, "#.00"), text_color=flowScore > 0 ? green : red, bgcolor=dark)
    table.cell(hud, 6, 3, fibText, text_color=fibColor, bgcolor=dark)
    table.cell(hud, 7, 3, liquiditySweep ? "SWEEP DETECTED" : breakout ? "BREAKOUT" : retest ? "RETEST" : "SCANNING", text_color=liquiditySweep ? purple : breakout or retest ? blue : muted, bgcolor=dark)

    // EXECUTION ROW
    table.cell(hud, 0, 4, "EXECUTION", text_color=muted, bgcolor=panel)
    table.cell(hud, 1, 4, longActive and not na(trackedEntry) ? "ENTRY "+str.tostring(trackedEntry, format.mintick) : "NO POSITION", text_color=longActive ? green : muted, bgcolor=dark)
    table.cell(hud, 2, 4, longActive ? "STOP "+str.tostring(trackedStop, format.mintick) : "STOP —", text_color=red, bgcolor=dark)
    table.cell(hud, 3, 4, longActive ? "TARGET "+str.tostring(trackedTarget, format.mintick) : "TARGET —", text_color=green, bgcolor=dark)
    table.cell(hud, 4, 4, "R:R 1:"+str.tostring(liveRR, "#.00"), text_color=blue, bgcolor=dark)
    table.cell(hud, 5, 4, "FCST "+(forecastDirection > 0 ? "UP ▲" : forecastDirection < 0 ? "DOWN ▼" : "FLAT"), text_color=forecastDirection > 0 ? green : forecastDirection < 0 ? red : neutral, bgcolor=dark)
    table.cell(hud, 6, 4, "ACC "+(na(forecastAccuracy) ? "N/A" : str.tostring(forecastAccuracy, "#.0")+"%"), text_color=not na(forecastAccuracy) and forecastAccuracy >= 55 ? green : gold, bgcolor=dark)
    table.cell(hud, 7, 4, "MAE "+(na(forecastMAE) ? "N/A" : str.tostring(forecastMAE, "#.00")+"%"), text_color=blue, bgcolor=dark)

    // TRACK RECORD ROW
    table.cell(hud, 0, 5, "PERFORMANCE", text_color=muted, bgcolor=panel)
    table.cell(hud, 1, 5, "CLOSED "+str.tostring(closedTrades), text_color=neutral, bgcolor=dark)
    table.cell(hud, 2, 5, "W "+str.tostring(tradeWins), text_color=green, bgcolor=dark)
    table.cell(hud, 3, 5, "L "+str.tostring(tradeLosses), text_color=red, bgcolor=dark)
    table.cell(hud, 4, 5, "WIN "+(na(winRate) ? "N/A" : str.tostring(winRate, "#.0")+"%"), text_color=not na(winRate) and winRate >= 50 ? green : gold, bgcolor=dark)
    table.cell(hud, 5, 5, "AVG R "+(na(avgR) ? "N/A" : str.tostring(avgR, "#.00")), text_color=not na(avgR) and avgR >= 0 ? green : red, bgcolor=dark)
    table.cell(hud, 6, 5, "ΣR "+str.tostring(tradeRSum, "#.00"), text_color=tradeRSum >= 0 ? green : red, bgcolor=dark)
    table.cell(hud, 7, 5, trendText, text_color=adx >= 25 ? green : gold, bgcolor=dark)

if barstate.islast and not showDashboard
    table.clear(hud, 0, 0, 7, 5)
