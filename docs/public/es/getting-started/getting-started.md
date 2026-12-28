# Inicio rápido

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

[Volver al README](../../../../README_es.md)
