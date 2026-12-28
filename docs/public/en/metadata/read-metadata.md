# Read metadata and LIST/GET

The scalar catalog supplies descriptors to the CDS resolver. Applications register physical, logical and
projection snapshots explicitly. The resolver compiles metadata without reading rows or connecting to a database.
Only integer interval containment is demonstrated as physical compatibility; other dimensions remain `not-verified`.
Publication is atomic per generation; failed or stale work cannot replace a newer catalog.

The storage-neutral `ListGetHost` uses an application-supplied target registry, context and authorizer.
LIST uses complete integer primary keys and keyset pagination; GET uses every key component.
Authorization and generation checks protect publication. Hidden keys use authenticated opaque tokens.
The host supports conjunctions of integer column equalities, not arbitrary policy predicates.
Applications own identity, policy revision, composition and invalidation. This is not a general module engine,
write API or HTTP transport.

See the [CDS API](../../../cds-read-002.md), [physical observation](../../../cds-read-003.md),
[LIST/GET invocation boundary](../../../listget-001.md) and [storage-neutral architecture](../../../sql-refactor-java-001.md).
