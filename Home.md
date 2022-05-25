Welcome to the ScalaFix wiki!

This pages are still very rough and mostly though to be used by developers. 

Here follows the result of the benchmarks of ScalaFix on an Interl Core i5 2500K.

```
[info] Benchmark                                           Mode  Cnt      Score      Error  Units
[info] ChainBench.FWLFinite                                avgt    5    961.433 ±    3.149  us/op
[info] ChainBench.FWLGraph                                 avgt    5   1312.580 ±    1.249  us/op
[info] ChainBench.FWLGraphOptimized                        avgt    5    950.021 ±    3.758  us/op
[info] ChainBench.IWLInfinite                              avgt    5   1522.936 ±   38.849  us/op
[info] ChainBench.IWLInfiniteOptimized                     avgt    5   1300.350 ±    5.264  us/op
[info] ChainBench.RRFinite                                 avgt    5    196.792 ±    1.523  us/op
[info] ChainBench.RRFiniteWithCombos                       avgt    5    613.278 ±    3.828  us/op
[info] ChainBench.RRGraph                                  avgt    5    510.733 ±    2.583  us/op
[info] ChainBench.RRGraphWithCombos                        avgt    5    602.121 ±    4.990  us/op
[info] ChainBench.RRGraphWithLocalizedCombos               avgt    5    935.072 ±   25.649  us/op
[info] CliqueBench.WLfinite                                avgt    5   5072.671 ±   32.267  us/op
[info] CliqueBench.WLfiniteWithCombos                      avgt    5   5417.602 ±   38.180  us/op
[info] CliqueBench.WLgraph                                 avgt    5   5503.376 ±   41.808  us/op
[info] CliqueBench.WLgraphWithCombos                       avgt    5   5699.070 ±   63.861  us/op
[info] CliqueBench.WLgraphWithLocalizedCombos              avgt    5  13929.212 ±  103.119  us/op
[info] CliqueBench.finite                                  avgt    5   5096.701 ±   19.542  us/op
[info] CliqueBench.finiteWithCombos                        avgt    5   4827.601 ±   15.643  us/op
[info] CliqueBench.graph                                   avgt    5   5778.961 ±   43.581  us/op
[info] CliqueBench.graphWithCombos                         avgt    5   5618.793 ±  204.670  us/op
[info] CliqueBench.graphWithLocalizedCombos                avgt    5  14771.505 ±   99.115  us/op
[info] DFOrderingBench.chainFinite                         avgt    5    205.304 ±    1.651  us/op
[info] DFOrderingBench.chainGraph                          avgt    5    229.374 ±    2.388  us/op
[info] DFOrderingBench.cliqueFinite                        avgt    5  59361.134 ± 2354.012  us/op
[info] DFOrderingBench.cliqueGraph                         avgt    5  79631.702 ± 2219.367  us/op
[info] ReachingDefsBench.array                             avgt    5     29.546 ±    0.322  us/op
[info] ReachingDefsBench.arrayWithCombos                   avgt    5     47.940 ±    0.178  us/op
[info] ReachingDefsBench.hashMap                           avgt    5     30.764 ±    0.110  us/op
[info] ReachingDefsBench.hashMapWithCombos                 avgt    5     48.135 ±    0.413  us/op
[info] ReachingDefsBench.scalafix                          avgt    5     30.163 ±    0.133  us/op
[info] ReachingDefsBench.scalafixGraph                     avgt    5     36.277 ±    0.326  us/op
[info] ReachingDefsBench.scalafixGraphWithCombos           avgt    5     58.380 ±    0.342  us/op
[info] ReachingDefsBench.scalafixGraphWithLocalizedCombos  avgt    5     41.462 ±    0.429  us/op
[info] ReachingDefsBench.scalafixWithCombos                avgt    5     48.399 ±    0.373  us/op
```