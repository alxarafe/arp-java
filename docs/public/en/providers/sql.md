# Optional SQL providers

The ordinary artifact has no JDBC driver dependency. Applications supply fresh open JDBC connections in autocommit
and register the matching reader and physical observer. Drivers in the Maven profiles are test-scoped.
Pool session reuse is not certified.

| Profile | Historical tested engine |
| --- | --- |
| `sql-reader` | Common SQL layer only |
| `postgresql-provider` | PostgreSQL 18.6 |
| `mysql-provider` | MySQL 8.4 |
| `mariadb-provider` | MariaDB 12.3 |
| `sqlserver-provider` | SQL Server 2022 Developer |

The integration runners require Docker and Python 3, independent clean contract checkouts at both pinned revisions,
and an output directory under `~/Desarrollo/tmp`. The multiprovider runner requires a destination that does not
already exist. Run from the repository root:

```bash
set -e
mkdir -p "$HOME/Desarrollo/tmp"
OUTPUT=$(mktemp -d "$HOME/Desarrollo/tmp/arp-java-audit.XXXXXX")
CONTRACT=$(mktemp -d /tmp/arp-java-contract.XXXXXX)
LISTGET=$(mktemp -d /tmp/arp-java-listget.XXXXXX)
git clone https://github.com/alxarafe/arp-contract.git "$CONTRACT"
git clone https://github.com/alxarafe/arp-contract.git "$LISTGET"
git -C "$CONTRACT" checkout --detach "$(cat contract.ref)"
git -C "$LISTGET" checkout --detach "$(cat listget-contract.ref)"
python3 providers/integration-docker.py --contract "$CONTRACT" \
    --listget-contract "$LISTGET" --output "$OUTPUT/postgresql"
python3 providers/integration-sql-engines.py --engine all --contract "$CONTRACT" \
    --listget-contract "$LISTGET" --output "$OUTPUT/multi-engine"
```

The runners retain reports under `$OUTPUT` and remove their owned Docker resources. Contract checkouts and
reports remain available for inspection. Run without concurrent changes to other Docker containers, because
the isolation checks compare the preexisting container inventory before and after execution.

These are opt-in database integrations, not ordinary Maven tests. Review the runner prerequisites and engine
restrictions in the [provider report](../../../sql-providers-java-002.md) before execution. In particular,
SQL Server shared table locks may block writes; MySQL/MariaDB require ordinary nonpartitioned InnoDB tables.
Historical results are not a certification of a new checkout.
