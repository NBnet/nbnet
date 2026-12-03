# nbnet validation and commits

For a review, a repair, or validation before a commit, apply the
[repository review checks](x-review.md) to the affected paths.

## Repair and commit validation

For Rust changes run `make fmt` and `make lint`. Run `make test` for changes
to execution, state, the transaction pool or RPC.
The [project commands](../../Makefile) define the targets.
Run formatters on an isolated candidate when they could rewrite unrelated files.

Use the repository's commit style and omit co-author trailers.
For a Rust repair committed by `$x-fix`, apply the same
[patch version rule](x-commit.md) as for `$x-commit`. An overhaul
owns this step once for its combined selection.
