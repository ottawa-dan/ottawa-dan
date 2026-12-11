Aligning software to the hardware and converging on the physics.

Conway's law: a system ends up shaped like the organisations that built it. Each boundary between teams, projects or layers becomes a seam in the data path, and on the hot path every seam is paid for on every record: a copy, a conversion, a lock, a system call. I find those seams in the software I use, measure them, and remove them, upstream where the fix belongs.

The widest seam left is the one between memory and the processor. Long term, that points toward custom silicon, PIM, and analog compute.

### Upstream

- [WasmEdge #5772](https://github.com/WasmEdge/WasmEdge/pull/5772) (fixes [#5777](https://github.com/WasmEdge/WasmEdge/issues/5777)): an interruptible module took an atomic exchange on every loop iteration; loading the flag first takes a tight loop from 7.1 to 1.0 ns per iteration.
- [WasmEdge #5754](https://github.com/WasmEdge/WasmEdge/issues/5754): the runtime installed and removed its fault handlers around every call into compiled code, six system calls each and a crash when another thread traps; the fix in [#5764](https://github.com/WasmEdge/WasmEdge/pull/5764) incorporates my review.
- [WasmEdge #5776](https://github.com/WasmEdge/WasmEdge/issues/5776): a module compiled with gas metering trapped unless statistics were on; fixed upstream in [#5779](https://github.com/WasmEdge/WasmEdge/pull/5779).
- [arrow-nanoarrow #1072](https://github.com/apache/arrow-nanoarrow/pull/1072) (fixes [#1062](https://github.com/apache/arrow-nanoarrow/issues/1062)): encode slices of Arrow arrays, referencing rows where they already sit in memory.
- [arrow-nanoarrow #1063](https://github.com/apache/arrow-nanoarrow/issues/1063): encode a record batch without copying its buffers on the way to the network.
- [duckdb #29984](https://github.com/duckdb/duckdb/issues/29984): an ordered `string_agg` cannot spill to disk where the same answer by another route can.
