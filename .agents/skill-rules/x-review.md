# Review nbnet

Map the diff to the affected operations in the [review guide](../../docs/ai/review-core.md).
Use the matching [subsystem checks](../../docs/ai/patterns/) and
[technical patterns](../../docs/ai/technical-patterns.md) to trace candidates,
then verify their triggers against the [false-positive guide](../../docs/ai/false-positive-guide.md).

Check a changed Application operation in both EvmExecutor and SharedExecutor.
Trace exact execution nonce, reverted state, and cache flush before the state
root. Check RPC answers and precompile addresses against the same state and
constants. Upstream consensus internals belong to Hotmint; here the boundary
is the application data and result supplied to it.
