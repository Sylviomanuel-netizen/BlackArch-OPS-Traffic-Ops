# BLACKARCH OPS | Benchmark evidence

Reported measurements from one BlackArch guest VM using a local Python HTTP test service on loopback. These are observed results supplied by the operator, not independently reproduced measurements or production capacity claims.

| Version | Target (req/s) | Actual (req/s) | Completed | Failed | P95 (ms) | Skipped |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| V2 | 50 | 36.1 | 1085 | 0 | 10.1 | Not reported |
| V3 | 50 | 49.1 | 1474 | 0 | 8.2 | 26 |
| V3 | 100 | 67.1 | 2021 | 0 | 10.9 | 979 |
| V4 | 100 | 98.8 | 2975 | 0 | 10.7 | 25 |

All visual runs lasted approximately 30 seconds with five workers. A separate 15-second headless diagnostic reported 100.0 req/s with 1500 successes and no failures; it used different scheduling semantics and is not a strictly identical control. V4 reduced skipped slots by 97.4% compared with V3 at the same nominal target. These results support a scheduling-overhead interpretation, not proof of saturation or availability failure.

[CSV evidence](../examples/benchmark-results.csv)
