# Single-thread methods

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

### Output

* TimeSpanETA(90000) => (TimeSpan)00:01:30
* NumberFormatETA(90000) => "0:1:30"
* NameETA(90000) => "1 minute(s) and 30 second(s)" (recommended for high-CPU-intense algorithm)
* NameETABetterVisual(90000) => "1 minute and 30 seconds"(recommended for low-CPU-intense algorithm in order to offer better visual output)

### Single-Thread

* CalcETA<sup>1</sup>(5, 10, 1000) => (long)1000
* CalcETA<sup>2</sup>(5, 20, 50000000, 10000000) => (long)15
* CalcETA<sup>3</sup>(5, 20, new TimeSpan(0, 0, 1, 5) => (double)195