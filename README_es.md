# ARP Java

[English](README.md)

ARP Java es una implementación Java independiente de determinados contratos de Alxarafe Resource Platform.
Proporciona validación reutilizable de diccionarios, metadatos CDS de lectura y operaciones LIST/GET independientes
del almacenamiento. Las aplicaciones pueden incorporar proveedores SQL explícitamente sin acoplar el núcleo a una
base de datos ni a un framework de aplicaciones.

## Capacidades

- Diccionario escalar: 17 tipos, normalización exacta, fuentes JSON/YAML y catálogos inmutables.
- Metadatos CDS de lectura: resolución pura y publicación de generaciones.
- LIST/GET: host independiente del almacenamiento y catálogo físico.
- Proveedores JDBC opcionales: PostgreSQL, MySQL, MariaDB y SQL Server.
- Demostración HTTP independiente del diccionario, no un contrato normativo de transporte.

Es una biblioteca en desarrollo (`0.1.0-SNAPSHOT`), no un ERP completo ni una afirmación de paridad con otros motores ARP.
Las revisiones contractuales se fijan independientemente en [contract.ref](contract.ref) y
[listget-contract.ref](listget-contract.ref). Los resultados históricos de conformidad no certifican la revisión actual.

## Inicio rápido

Requiere Git y Docker Engine. Para compilación nativa utiliza Java 25 y Maven 3.9.
La compilación ordinaria no necesita base de datos; la primera ejecución Docker descarga la imagen y las dependencias Maven.
El ejemplo compila y prueba una copia nueva contra su contrato de diccionario fijado.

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

La copia temporal del contrato y la caché Maven se conservan para reutilizarlas. El contenedor se elimina automáticamente.

## Ejemplo básico

En código de aplicación que utiliza la biblioteca:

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
    List<Issue> issues = build.issues(); // incluye procedencia fiable
    return;
}
Catalog catalog = build.catalog().orElseThrow();
Resolution resolved = catalog.resolve("finance.amount");
Descriptor descriptor = resolved.descriptor().orElseThrow();
ValidationResult result = catalog.validate("finance.amount", "1.2300");
// result.valid() == true
// result.normalizedValue().orElseThrow().equals("1.23")
```

## Documentación

- [Visión arquitectónica (English)](docs/architecture/README.md)
- [Contribución (English)](CONTRIBUTING.md)
- [Registro de cambios (English)](CHANGELOG.md)

- [Guía de inicio](docs/public/es/getting-started/getting-started.md)
- [Documentación pública (English)](docs/public/README.md)
- [Documentación técnica (English)](docs/README.md)
- [Arquitectura (English)](docs/architecture.md)
- [Proveedores SQL (English)](docs/sql-providers-java-002.md)
- [Evidencia histórica de conformidad (English)](docs/conformance.md)
- [Demostración HTTP del diccionario (English)](demo/README.md)

Licencia: [Apache 2.0 (English)](LICENSE).
