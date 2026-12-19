[Consurgent](https://consurgent.net/) means *to rise together*.

We build software that people can run on their own terms.

### [IkeaHT](https://github.com/consurgent/IkeaHT)

IkeaHT is a header-only C++20 hash map and set for building indexes and grouping large datasets in parallel.

In our NYC taxi benchmark, IkeaHT took **5.8 ms to group 2.5 million trips** by pickup zone, drop-off zone and hour. Boost’s concurrent flat map took **36.9 ms**. Both used eight workers on a Ryzen 9700X, and the timings include writing all 935,538 counts.

With the same setup, IkeaHT finished ahead of Boost in [all ten grouping workloads](https://github.com/consurgent/IkeaHT/blob/main/docs/Performance.md#counting-recorded-events) and used less memory in eight. The median reduction in peak RAM above the input was **38%**.

[Try the C++ example](https://github.com/consurgent/IkeaHT#count-an-event-stream) · [Compare workloads](https://github.com/consurgent/IkeaHT/blob/main/docs/Performance.md#throughput-by-workload) · [Run a benchmark](https://github.com/consurgent/IkeaHT/blob/main/bench/README.md#one-short-comparison)
