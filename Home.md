Welcome to the ScalaFix wiki!

This pages are still very rough and mostly though to be used by developers. 

Here follows the result of the benchmarks of ScalaFix on an Interl Core i5 2500K.

```
[info] Benchmark                                      Mode  Cnt      Score     Error  Units
[info] Chain.FWLFinite                                avgt    5    937.430 ±  26.726  us/op
[info] Chain.FWLGraph                                 avgt    5   1325.456 ±   9.754  us/op
[info] Chain.FWLGraphOptimized                        avgt    5    935.955 ±   9.226  us/op
[info] Chain.IWLInfinite                              avgt    5   1364.773 ±  10.772  us/op
[info] Chain.IWLInfiniteOptimized                     avgt    5   1341.976 ±   8.639  us/op
[info] Chain.RRFinite                                 avgt    5    193.573 ±   0.625  us/op
[info] Chain.RRFiniteWithCombos                       avgt    5    578.155 ±   6.753  us/op
[info] Chain.RRGraph                                  avgt    5    524.946 ±   7.627  us/op
[info] Chain.RRGraphWithCombos                        avgt    5    610.107 ±   2.809  us/op
[info] Chain.RRGraphWithLocalizedCombos               avgt    5    882.684 ±   9.832  us/op
[info] Clique.WLfinite                                avgt    5   5994.798 ±  35.210  us/op
[info] Clique.WLfiniteWithCombos                      avgt    5   5461.560 ±  26.615  us/op
[info] Clique.WLgraph                                 avgt    5   5302.853 ±  23.337  us/op
[info] Clique.WLgraphWithCombos                       avgt    5   5663.390 ±  36.329  us/op
[info] Clique.WLgraphWithLocalizedCombos              avgt    5  13935.051 ± 140.794  us/op
[info] Clique.finite                                  avgt    5   5817.366 ±  28.722  us/op
[info] Clique.finiteWithCombos                        avgt    5   5338.609 ±  20.098  us/op
[info] Clique.graph                                   avgt    5   5338.321 ±  17.619  us/op
[info] Clique.graphWithCombos                         avgt    5   5620.464 ± 104.237  us/op
[info] Clique.graphWithLocalizedCombos                avgt    5  14404.849 ± 132.751  us/op
[info] ReachingDefs.array                             avgt    5     29.546 ±   0.098  us/op
[info] ReachingDefs.arrayWithCombos                   avgt    5     47.623 ±   0.111  us/op
[info] ReachingDefs.hashMap                           avgt    5     30.515 ±   0.188  us/op
[info] ReachingDefs.hashMapWithCombos                 avgt    5     47.061 ±   0.141  us/op
[info] ReachingDefs.scalafix                          avgt    5     30.350 ±   0.070  us/op
[info] ReachingDefs.scalafixGraph                     avgt    5     34.758 ±   0.232  us/op
[info] ReachingDefs.scalafixGraphWithCombos           avgt    5     57.249 ±   0.241  us/op
[info] ReachingDefs.scalafixGraphWithLocalizedCombos  avgt    5     40.594 ±   0.202  us/op
[info] ReachingDefs.scalafixWithCombos                avgt    5     47.816 ±   0.308  us/op
```