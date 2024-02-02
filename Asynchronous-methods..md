Asynchronous methods calls method with `Task.Run(() => Method())`

* Single-thread
```
public static async Task<long?> CalcETAAsync(int? index, int totalIndex, long? totalElapsedTimeInMs);
```
* Multi-thread
```
 public static async Task<long?> CalcETAAsync(int? totalIndex, long? totalElapsedTime);
```
* Visualizations
```
public static async Task<string> NameETAAsync(long? etaTimeInMs);
```