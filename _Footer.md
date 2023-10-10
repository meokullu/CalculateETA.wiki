### Single-Thread

* CalcETA<sup>1</sup>(5, 10, 1000) => (long)1000
* CalcETA<sup>2</sup>(5, 20, 50000000, 10000000) => (long)15
* CalcETA<sup>3</sup>(5, 20, new TimeSpan(0, 0, 1, 5) => (double)195
  
### Multi-Thread

* CalcETA<sup>4</sup>(10, 1000) => (long)1000
* CalcETA<sup>5</sup>(20, 50000000, 10000000) => (long)15
* CalcETA<sup>6</sup>(20, new TimeSpan(0, 0, 1, 5) => (double)195