# Architecture

ARP Java separates declarative business metadata from storage-specific execution. The application owns composition, identity, authorization policy and connection configuration; the library supplies reusable validation, metadata resolution and read execution.

## Component boundaries

| Layer | Responsibility | Reference |
| --- | --- | --- |
| Scalar dictionary | Immutable catalogs, exact scalar validation and bounded parsing | [Dictionary architecture](../architecture.md) |
| CDS resolver | Compile physical, logical and projection metadata without row I/O | [CDS resolution](../cds-read-002.md) |
| Physical catalog | Observe registered objects, publish complete generations and invalidate stale metadata | [Physical observation](../cds-read-003.md) |
| Read host | Authorize LIST/GET, resolve keys and continuations, coordinate publication | [LIST/GET](../listget-001.md) |
| Storage ports | `ReadCatalog`, `RecordReader`, `ReadAttempt` and logical read plans | [Storage-neutral refactoring](../sql-refactor-java-001.md) (Spanish) |
| Optional JDBC layer | Common parameterized read execution and provider-specific observation and protection | [SQL provider report](../sql-providers-java-002.md) (Spanish) |

The ordinary Maven artifact does not depend on JDBC. Optional profiles add source sets to the existing artifact, not independently published modules. The `sql-reader` profile adds the common JDBC implementation; engine profiles add their respective specializations. Drivers are test-scoped, so consumers supply their own connection infrastructure. MySQL and MariaDB share provider sources.

## Read execution and consistency

The host captures authorization and catalog state, prepares a logical read and delegates storage access through the neutral ports. SQL readers bind values as parameters and quote trusted registered identifiers. The common reader controls the transaction lifecycle; engine-specific hooks supply physical observation and protection. A separate guard protects the publication interval after the data transaction completes. Authorization and generation fences prevent stale or revoked work from being published.

These boundaries do not imply a distributed snapshot, stable pagination over changing data, automatic DDL monitoring or general write support. Applications must invalidate affected catalogs. Provider-specific limitations and the demonstrated concurrency behavior are recorded in the [SQL provider report](../sql-providers-java-002.md) (Spanish).

## Contract authority

The independent ARP contract repository defines the expected behavior. [contract.ref](../../contract.ref) and [listget-contract.ref](../../listget-contract.ref) identify distinct revisions; neither is replaced by another engine's implementation. See [quality evidence](../qa/README.md) for the scope of recorded verification and [contract feedback](../contract-feedback.md) for implementation observations.
