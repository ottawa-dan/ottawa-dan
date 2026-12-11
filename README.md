Aligning software to the hardware and converging on the physics.

Most of what a data path costs is not the work itself but what surrounds it: copies, conversions, locks and system calls paid again on every record. I find those on the hot path, measure them, and remove them, upstream where the fix belongs.

Next: an ASIC, likely soon, then maybe analog compute.

### Upstream

- [WasmEdge #5772](https://github.com/WasmEdge/WasmEdge/pull/5772): an interruptible module took an atomic exchange on every loop iteration; loading the flag first takes a tight loop from 7.1 to 1.0 ns per iteration.
- [WasmEdge #5754](https://github.com/WasmEdge/WasmEdge/issues/5754): fault handlers installed and removed around every call, six system calls each and a crash when another thread traps; the fix in [#5764](https://github.com/WasmEdge/WasmEdge/pull/5764) takes up my review.
- [WasmEdge #5776](https://github.com/WasmEdge/WasmEdge/issues/5776): a module compiled with gas metering trapped unless statistics were on; fixed upstream in [#5779](https://github.com/WasmEdge/WasmEdge/pull/5779).
- [arrow-nanoarrow #1072](https://github.com/apache/arrow-nanoarrow/pull/1072): encode slices of Arrow arrays, referencing rows where they already sit in memory.
- [arrow-nanoarrow #1063](https://github.com/apache/arrow-nanoarrow/issues/1063): encode a record batch without copying its buffers.
- [duckdb #29984](https://github.com/duckdb/duckdb/issues/29984): an ordered `string_agg` cannot spill to disk where the same answer by another route can.
