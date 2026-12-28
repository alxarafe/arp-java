# Scalar dictionary

The dictionary is an in-process library for portable validation and normalization.

## Public API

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

The public package is `org.alxarafe.arp.dictionary`:

- `Source`: defensive byte snapshot with opaque provider/source identities and an
  explicit encoding. `Source.utf8(...)` is a convenience for valid Java text;
  malformed input bytes can be supplied to its byte-array constructor.
- `CatalogBuilder.buildCatalog(Iterable<Source>)`: returns a typed `BuildResult`.
  A failed build contains issues and **no partial catalog**. The builder is
  reusable concurrently and maintains no active registry.
- `Catalog.resolve(String)`: typed `Resolution` with a descriptor or not-found
  issue. IDs are exact, case-sensitive and have no fallback namespace.
- `Catalog.validate(String, Object)`: accepts the neutral portable codec: Boolean
  for BOOLEAN and String for other types, including numeric values. No coercion,
  float conversion, rounding, trimming or implicit Unicode normalization.
- `ValidationResult`: Optional normalized value on success, or ordered immutable
  issues on failure. `projection()` omits `normalizedValue` on failure.
- `Descriptor`: immutable constraints, ordered ENUM literals, optional texts and
  `projection()` / `toJson()` for the complete contractual descriptor. Integer
  metadata uses `BigInteger`; integral decimal number spellings may remain
  `BigDecimal`. JSON export preserves exact numeric values and number kinds.
- `Catalog.ids()` returns an immutable sorted list; `provenance(id)` exposes
  diagnostics separately. `Issue` exposes contract `Code` and optional nullable
  element/constraint/provenance fields, with a portable `projection()`.

Applications own catalog contexts and publication. Build the replacement first,
then replace their own reference (for example an `AtomicReference<Catalog>`)
only after success. Existing catalog instances remain valid and immutable after
any later build. The library has no tenant-global caches or hidden discovery.

## Parsing, arithmetic and limits

Runtime dependencies are **Jackson Databind 2.18.2** (with Jackson Core and
Annotations transitively) and **SnakeYAML Engine 2.9**. JUnit Jupiter 5.11.4 is
used only in tests. Dependency and Maven plugin versions are explicit in `pom.xml`.
Neither runtime parser brings an application framework.

JSON uses duplicate detection and arbitrary-precision numeric decoding. UTF-8 is
decoded strictly, and all parsed strings/keys are checked for unpaired surrogates.
Trailing roots are rejected. YAML uses an explicit ARP scalar resolver;
`yes/no/on/off` and plain dates remain strings. Block/flow collections and quoted,
plain single-line scalars and literal/folded block text are supported. Double-quoted
strings use JSON escapes only; multiline continuations and explicit block indent
indicators are rejected. Both token and event passes
reject directives (including unknown ones), tags, anchors, aliases and multiple
documents. Node conversion rejects duplicate keys, merge keys and non-string
mapping keys. No YAML object construction, environment expansion, custom tag
handler or external reference resolution is used.

Scalar numeric grammar is checked before exact `BigDecimal` arithmetic; no
`float` or `double` is involved. Portable patterns have a dedicated formal parser
and bounded position-set matcher rather than host regex backtracking semantics.
Temporal values use strict Gregorian parsing and explicit offset arithmetic,
with all seven fractional digits preserved and no default timezone dependency.
Base64 must decode and re-encode identically.

Default per-source budgets are 1 MiB UTF-8 bytes, 2048 elements and 128 collection
nesting levels, configurable through `Limits`. Depth is checked before recursive
YAML node conversion. The fixed contractual limits remain 4096 numeric digits,
512 pattern characters and 4096 code points for pattern inputs. All unquoted source numbers are checked before numeric conversion: at most 256
ASCII characters, absolute exponent at most 128 and absolute magnitude below
`10^128`. Numeric constraint strings retain their separate scalar rules.
Customized byte/element/depth limits describe a nonportable resource profile;
the default profile matches the common contract.

See [getting started](../getting-started/getting-started.md) and [architecture](../../../architecture.md).
