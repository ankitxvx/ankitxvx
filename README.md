# Ankit Vishwakarma

**AI infrastructure · ML compilers · Distributed systems**

I work on the systems that run machine learning workloads, from the GPU code a compiler generates to the way CPUs and GPUs exchange data. I contribute to OpenXLA, StableHLO, TensorFlow, and Seastar.

## Selected contributions

| Area | Work shipped upstream |
| --- | --- |
| GPU code generation | Fixed a [bit-shift error in XLA’s GPU emitter](https://github.com/openxla/xla/commit/7fb551198a70211b4c74f89bcd0e0e14bc290ed3) and corrected [PTX version selection for SM107](https://github.com/openxla/xla/commit/f527414fc7e5c41f0d83c7135b50f7c491db2041). |
| Distributed computing | [Coalesced CPU all-reduce buffers in Gloo](https://github.com/openxla/xla/commit/c0b7f6c7d324efbdc74c4d5a4a9b13a70dea9bc9) and [handled empty slices in XLA’s NCCL fallback](https://github.com/openxla/xla/commit/7dee167e447f5fcfe5bab068e2e0b24f71d8265c). |
| ML compilers | Fixed [StableHLO’s lowering of dynamic broadcasts to Linalg](https://github.com/openxla/stablehlo/commit/ca90b95c3ea7222d19e600a74c51e20ea2ddec19) and added [TensorFlow XLA kernels for image transforms](https://github.com/tensorflow/tensorflow/pull/126685). |
| Build systems | Fixed [TensorFlow linker failures when using system libraries](https://github.com/tensorflow/tensorflow/pull/126112). |
| Networking and memory | Fixed [TCP congestion window handling](https://github.com/scylladb/seastar/pull/3596) and [memory alignment](https://github.com/scylladb/seastar/pull/3505) in Seastar, and added a [TLS handshake error metric](https://github.com/scylladb/seastar/pull/3550). |

## Systems projects

- [Distributed Computing Framework](https://github.com/ankitxvx/Distributed-Computing-Framework) — A C++ and MPI framework for splitting work across nodes and balancing load.
- [Limit Order Book Feed Handler](https://github.com/ankitxvx/Limit-Order-Book-Feed-Handler) — A C++20 market data pipeline that uses lock-free queues and a custom memory pool to process binary messages.

I work primarily in C++ and Python. I graduated from Netaji Subhas University of Technology (NSUT).
