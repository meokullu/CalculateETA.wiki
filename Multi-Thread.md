# Counter Process
```
ResetCounter()
```
```
ResetCounterUint()
```

Returns true (value was not zero and resetted) or false (value was zero already) value. (bool)

# CalcETA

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

### Examples

* CalcETA<sup>4</sup>(10, 1000) => (long)1000
* CalcETA<sup>5</sup>(20, 50000000, 10000000) => (long)15
* CalcETA<sup>6</sup>(20, new TimeSpan(0, 0, 1, 5) => (double)195

### Output

* TimeSpanETA(90000) => (TimeSpan)00:01:30
* NumberFormatETA(90000) => "0:1:30"
* NameETA(90000) => "1 minute(s) and 30 second(s)" (recommended for high-CPU-intense algorithm)
* NameETABetterVisual(90000) => "1 minute and 30 seconds"(recommended for low-CPU-intense algorithm in order to offer better visual output)