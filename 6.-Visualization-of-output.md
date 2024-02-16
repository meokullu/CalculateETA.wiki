### TimeSpanETA

```
TimeSpanETA(long? eTATimeInMs)
```
```
TimeSpanETAUnsafe(long eTATimeInMs)
```

Returns null if eTATimeInMs is null. Returns TimeSpan.Zero if etaTimeInMs is negative. Returns left time. Unsafe method returns left time directly on same format. (TimeSpan)

* long?: Estimated time to finish in milliseconds.

### NumberFormatETA

```
NumberFormatETA(long? eTATimeInMs)
```
```
NumberFormatETAUnsafe(long? eTATimeInMs)
```

Returns "Uncalculatable" if eTATimeInMs is null, returns "Negative" if eTATimeInMs is negative, returns "Too long" if eTATimeInMs is for more than a day, returns left time in {hh:mm:ss}. Unsafe method returns left time on same format. (string)

* long?: Estimated time to finish in milliseconds.

### NameETA

```
NameETA(long? eTATimeInMs)
```
```
NameETAUnsafe(long? eTATimeInMs)
```

Returns "Uncalculatable" if eTATimeInMs is null, returns "Negative" if eTATimeInMs is negative (string)

Returns {} second(s), {} minute(s) and {} second(s), {} hour(s) and {} minute(s), or {} day(s) and {} hour(s). Unsafe method returns left time directly on same format. 

* long?: Estimated time to finish in milliseconds.

### NameBetterVisualETA

```
NameETABetterVisual(long? eTATimeInMs)
```
```
NameETABetterVisualUnsafe(long? eTATimeInMs)
```

Returns "Uncalculatable" if eTATimeInMs is null, returns "Negative" if eTATimeInMs is negative (string)

Returns {} second/seconds, {} minute/minutes and {} second/seconds, {} hour/hours and {} minute/minutes, or {} day/days and {} hour/hours. Unsafe method returns left time directly on same format.

* long?: Estimated time to finish in milliseconds.

### Output

* TimeSpanETA(90000) => (TimeSpan)00:01:30
* NumberFormatETA(90000) => "0:1:30"
* NameETA(90000) => "1 minute(s) and 30 second(s)" (recommended for high-CPU-intense algorithm)
* NameETABetterVisual(90000) => "1 minute and 30 seconds"(recommended for low-CPU-intense algorithm in order to offer better visual output)
