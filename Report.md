Reporting module added since [version_number]. It can be called after calling any kind of CalcETA...() methods and if fills list either in double or long. `GetDoubleListReport()` and `GetLongListReport()` can be called after iteration is done.

```
public static long? AddReport(this long? etaTime)
```
```
public static double? AddReport(this double? etaTime)
```
```
public static double?[] GetDoubleListReport()
```
```
public static long?[] GetLongListReport()
```