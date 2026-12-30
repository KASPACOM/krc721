# Rusty Kaspa v2.1.0 mempool fix

`rusty-kaspa/` is a source snapshot of `kaspanet/rusty-kaspa` at tag
`v2.1.0` (`01b532e8b553523216471682649693af92f0fd16`) with the
two-file mempool fix committed as `e218cde`. Its upstream ISC license is in
`rusty-kaspa/LICENSE`.

The change removes an orphan copy when the same transaction is admitted to
the regular pool. This prevents a later eviction from removing only the orphan
and falsely treating the regular pool's bytes as freed. The source remains
vendored until a stable, accessible patched Rusty Kaspa repository can be
pinned. All Kaspa workspace dependencies resolve to this one snapshot.
