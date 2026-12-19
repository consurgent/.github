[Consurgent](https://consurgent.net/) means *to rise together*.

We build software that people can run on their own terms.

### [IkeaHT](https://github.com/consurgent/ikeaht)

Our first project is a header-only C++20 hash map and set for data-intensive applications.

How much of a 32-bit key has to sit beside its value? In [one IkeaHT layout](https://github.com/consurgent/ikeaht/blob/HEAD/docs/Architecture.md#paying-for-a-key-once), just **six bits**. The bucket address accounts for twelve bits and a fingerprint holds another fourteen. The table can recover the exact key, and more of the index fits in cache.

[Count an event stream](https://github.com/consurgent/ikeaht#count-an-event-stream) · [Explore the measurements](https://github.com/consurgent/ikeaht/blob/HEAD/docs/Performance.md) · [Run a comparison](https://github.com/consurgent/ikeaht/blob/HEAD/bench/README.md#one-short-comparison)
