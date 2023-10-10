## Listed Methods

### Counter Process
```
ResetCounter()
```
```
ResetCounterUint()
```

Returns true (value was not zero and resetted) or false (value was zero already) value. (bool)

### Single-thread methods

<sup>1</sup>
```
CalcETA(int? index, int? totalIndex, long? totalElapsedTimeInMs)
```
```
CalcETAUnsafe(int? index, int? totalIndex, long? totalElapsedTimeInMs)
```
```
CalcETA(uint? index, uint? totalIndex, long? totalElapsedTimeInMs)
```
```
CalcETAUnsafe(uint? index, uint? totalIndex, long? totalElapsedTimeInMs)
```

Returns null if any of parameter is null or returns estimated left time in milliseconds (long?)

* int?/uint? index: Current index of loop. Index must not be zero.
 
* int?/uint? totalIndex: Total index of loop.

* long? totalElapsedTimeInMs: Passed time of loop in milliseconds.

<sup>2</sup>
```
CalcETA(int? index, int? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAUnsafe(int? index, int? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAHighDense(int? index, int? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAHighDenseUnsafe(int? index, int? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETA(uint? index, uint? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAUnsafe(uint? index, uint? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAHighDense(uint? index, uint? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAHighDenseUnsafe(uint? index, uint? totalIndex, long? totalElapsedTicks, long? frequency)
```

Returns null if any of parameter is null or returns estimated left time in milliseconds (long?)

* int?/uint? index: Current index of loop. Index must not be zero.
 
* int?/uint? totalIndex: Total index of loop.

* long? totalElapsedTicks: Passed ticks of loop.

* long? frequency: Tick of frequency. Frequency must not be zero.

<sup>3</sup>
```
CalcETA(int? index, int? totalIndex, TimeSpan? timeSpan)
```
```
CalcETAUnsafe(int? index, int? totalIndex, TimeSpan? timeSpan)
```
```
CalcETA(uint? index, uint? totalIndex, TimeSpan? timeSpan)
```
```
CalcETAUnsafe(uint? index, uint? totalIndex, TimeSpan? timeSpan)
```

Returns null if any of parameter is null or returns estimated left time in milliseconds (double?)

* int?/uint? index: Current index of loop. Index must not be zero.
 
* int?/uint? totalIndex: Total index of loop.

* TimeSpan? timeSpan: Passed time of loop in TimeSpan format.

### Multi-thread methods

<sup>4</sup>
```
CalcETA(int? totalIndex, long? totalElapsedTimeInMs)
```
```
CalcETAUnsafe(int? totalIndex, long? totalElapsedTimeInMs)
```
```
CalcETA(uint? totalIndex, long? totalElapsedTimeInMs)
```
```
CalcETAUnsafe(uint? totalIndex, long? TotalElapsedTimeInMs)
```

Returns null if any of parameter is null or returns estimated left time in milliseconds (long?)

* int?/uint? index: Current index of loop. Index must not be zero.

* long? totalElapsedTimeInMs: Passed time of loop in milliseconds.

<sup>5</sup>
```
CalcETA(int? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAUnSafe(int? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAHighDense(int? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAHighDenseUnsafe(int? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETA(uint? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAUnsafe(uint? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAHighDense(uint? totalIndex, long? totalElapsedTicks, long? frequency)
```
```
CalcETAHighDenseUnsafe(uint? totalIndex, long? totalElapsedTicks, long? frequency)
```

Returns null if any of parameter is null or returns estimated left time in milliseconds (long?)

* int?/uint? index: Current index of loop. Index must not be zero.

* long? totalElapsedTicks: Passed ticks of loop.

* long? frequency: Tick of frequency. Frequency must not be zero.

<sup>6</sup>
```
CalcETA(int? totalIndex, TimeSpan? timeSpan)
```
```
CalcETAUnsafe(int? totalIndex, TimeSpan? timeSpan)
```
```
CalcETA(uint? totalIndex, TimeSpan? timeSpan)
```
```
CalcETAUnsafe(uint? totalIndex, TimeSpan? timeSpan)
```

Returns null if any of parameter is null or returns estimated left time in milliseconds (double?)

* int?/uint? index: Current index of loop. Index must not be zero.

* TimeSpan? timeSpan: Passed time of loop in TimeSpan format.

### Visualization of output 

```
TimeSpanETA(long? eTATimeInMs)
```
```
TimeSpanETAUnsafe(long eTATimeInMs)
```

Returns null if eTATimeInMs is null. Returns TimeSpan.Zero if etaTimeInMs is negative. Returns left time. Unsafe method returns left time directly on same format. (TimeSpan)

* long?: Estimated time to finish in milliseconds.

```
NumberFormatETA(long? eTATimeInMs)
```
```
NumberFormatETAUnsafe(long? eTATimeInMs)
```

Returns "Uncalculatable" if eTATimeInMs is null, returns "Negative" if eTATimeInMs is negative, returns "Too long" if eTATimeInMs is for more than a day, returns left time in {hh:mm:ss}. Unsafe method returns left time on same format. (string)

* long?: Estimated time to finish in milliseconds.

```
NameETA(long? eTATimeInMs)
```
```
NameETAUnsafe(long? eTATimeInMs)
```

Returns "Uncalculatable" if eTATimeInMs is null, returns "Negative" if eTATimeInMs is negative (string)

Returns {} second(s), {} minute(s) and {} second(s), {} hour(s) and {} minute(s), or {} day(s) and {} hour(s). Unsafe method returns left time directly on same format. 

* long?: Estimated time to finish in milliseconds.

```
NameETABetterVisual(long? eTATimeInMs)
```
```
NameETABetterVisualUnsafe(long? eTATimeInMs)
```

Returns "Uncalculatable" if eTATimeInMs is null, returns "Negative" if eTATimeInMs is negative (string)

Returns {} second/seconds, {} minute/minutes and {} second/seconds, {} hour/hours and {} minute/minutes, or {} day/days and {} hour/hours. Unsafe method returns left time directly on same format.

* long?: Estimated time to finish in milliseconds.