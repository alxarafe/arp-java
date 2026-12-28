# Quality and conformance evidence

This index distinguishes historical implementation evidence from a new verification run. The reports retain their original locations, revisions and scope; this index does not certify the current checkout.

| Evidence | Recorded scope |
| --- | --- |
| [Dictionary RC1 acceptance](../conformance.md) and [machine summary](../conformance-summary.json) | 355 JUnit tests, including 327 shared assertions, against the historical RC1 pin |
| [CDS resolution](../cds-read-002.md) | Pure metadata compilation |
| [Physical observation](../cds-read-003.md) and [audit](../cds-read-003-audit.md) | Physical metadata, invalidation and persistence evidence |
| [LIST/GET](../listget-001.md) and [review](../listget-001-review.md) | Read invocation and coverage boundaries |
| [SQL refactoring](../sql-refactor-java-001.md) (Spanish) | PostgreSQL integration and publication lifecycle regressions |
| [SQL providers](../sql-providers-java-002.md) (Spanish) | Historical 455 ordinary tests and real database integration |
| [HTTP demo validation](../../demo/VALIDATION.md) | Non-normative dictionary demonstration |

## Recorded database integration

The SQL provider report records the following results, not a fresh run:

| Engine | Integration tests | Validated envelopes |
| --- | ---: | ---: |
| PostgreSQL 18.6 | 30 LIST/GET + 2 observation + 1 persistence | 193 |
| MySQL 8.4 | 29 | 184 |
| MariaDB 12.3 | 29 | 184 |
| SQL Server 2022 Developer | 29 | 185 |

The PostgreSQL matrix retains 24 direct, 58 equivalent and 6 pending vectors. The three newer engines have representative integration regressions, not automatic inheritance of the complete PostgreSQL matrix. Persistence recovery was demonstrated for PostgreSQL only. Consult the reports for the six pending cases and unsupported storage/session configurations.

## Verification entry points

- [CI workflow](../../.github/workflows/ci.yml): Spotless and Maven verify against the pinned contract.
- [Physical artifact workflow](../../.github/workflows/physical-artifacts.yml): generated physical artifact policy and regression tests.
- [Public SQL integration guide](../public/en/providers/sql.md): opt-in database runners with both pinned contract checkouts.

A fresh audit must record the candidate identity, contract revisions, environment, commands, results and exclusions. Structural validation, native runtime tests and database integration are distinct evidence; do not aggregate overlapping test counts into a conformance claim.
