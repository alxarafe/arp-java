# ARP Java

[Español](README_es.md)

ARP Java is a standalone Java implementation of selected Alxarafe Resource Platform contracts.
It provides reusable dictionary validation, CDS read metadata and storage-neutral LIST/GET operations.
Applications can add SQL providers explicitly without coupling the core to a database or application framework.

## Capabilities

- Scalar dictionary: 17 types, exact normalization, JSON/YAML sources and immutable catalogs.
- CDS read metadata: pure resolution and generation publication.
- LIST/GET: storage-neutral host and physical catalog.
- Optional JDBC providers: PostgreSQL, MySQL, MariaDB and SQL Server.
- Separate dictionary HTTP demonstration, not a normative transport contract.

This is a development library (`0.1.0-SNAPSHOT`), not a complete ERP or a claim of parity with other ARP engines.
The contract revisions are pinned independently in [contract.ref](contract.ref) and
[listget-contract.ref](listget-contract.ref). Historical conformance results do not certify the current revision.

## Quick start

Requires Git and Docker Engine. For native builds use Java 25 and Maven 3.9.
The ordinary build needs no database; the first Docker run downloads the image and Maven dependencies.
The following example builds and tests a fresh checkout against its pinned dictionary contract.

```bash
git clone https://github.com/alxarafe/arp-java.git
cd arp-java
CONTRACT=$(mktemp -d /tmp/arp-java-contract.XXXXXX)
git clone https://github.com/alxarafe/arp-contract.git "$CONTRACT"
git -C "$CONTRACT" checkout --detach "$(cat contract.ref)"
mkdir -p /tmp/arp-java-m2
docker run --rm --user "$(id -u):$(id -g)" -e MAVEN_CONFIG=/tmp \
    -v "$PWD:/work" -v /tmp/arp-java-m2:/m2 \
    -v "$CONTRACT:/contract:ro" -w /work \
    maven:3.9-eclipse-temurin-25 \
    mvn -B -Dmaven.repo.local=/m2 -Darp.contract.path=/contract clean verify
```

The temporary contract checkout and Maven cache are retained for reuse. The container is removed automatically.

## Basic usage

In application code using the library:

```java
import org.alxarafe.arp.dictionary.*;
import java.util.List;

Source source = Source.utf8("application", "dictionary:finance", Source.Encoding.JSON, """
    {"apiVersion":"arp.dictionary/v1","elements":[
      {"id":"finance.amount","type":"DECIMAL","constraints":{"precision":18,"scale":2}}
    ]}
    """);

BuildResult build = new CatalogBuilder().buildCatalog(List.of(source));
if (!build.valid()) {
    List<Issue> issues = build.issues(); // includes trusted provenance
    return;
}
Catalog catalog = build.catalog().orElseThrow();
Resolution resolved = catalog.resolve("finance.amount");
Descriptor descriptor = resolved.descriptor().orElseThrow();
ValidationResult result = catalog.validate("finance.amount", "1.2300");
// result.valid() == true
// result.normalizedValue().orElseThrow().equals("1.23")
```

## Documentation

- [Architecture overview](docs/architecture/README.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)

- [Getting started](docs/public/en/getting-started/getting-started.md)
- [Public documentation](docs/public/README.md)
- [Engineering documentation](docs/README.md)
- [Architecture](docs/architecture.md)
- [SQL providers](docs/sql-providers-java-002.md)
- [Historical conformance evidence](docs/conformance.md)
- [Dictionary HTTP demonstration](demo/README.md)

License: [Apache 2.0](LICENSE).
