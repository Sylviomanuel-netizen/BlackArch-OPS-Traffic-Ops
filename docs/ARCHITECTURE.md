# BLACKARCH OPS | Architecture

Traffic Ops V4 separates scheduling, bounded request execution, metric collection and terminal presentation. The dashboard records completions, failures, rolling throughput, latency, scheduling skips and VM resource utilization. Target slots and actual completed requests are separate measurements.

| Component | Responsibility |
| --- | --- |
| Local fixture | HTTP service inside the guest loopback boundary |
| Metrics | Counts, latency, elapsed time and skipped slots |
| Dashboard | Independent terminal presentation using Rich |
| Resource telemetry | VM-wide CPU and RAM observations |

Public executable release is pending validation of local-only transport, redirect behavior, and process ownership. The reported V4 results refer to the original laboratory build, not a subsequently hardened release.
