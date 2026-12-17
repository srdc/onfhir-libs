# Changelog

User-visible changes to the onFHIR reusable libraries. The library family is
versioned independently of the Repofyr server.

All coordinates release together at one version. Patches are fixes only,
minors are additive and backward binary-compatible, and binary-incompatible
changes occur only in a major release - where they additionally get a row in
the migration guide ([4.x to 5.0.0](docs/migration/4.x-to-5.0.0.md),
[3.x to 4.0.0](docs/migration/3.x-to-4.0.0.md)) and a reconciled MiMa baseline
under `docs/compatibility/`.

## 5.0.0 (unreleased)

Moves the libraries to the dependency line of Apache Spark 4.3 and to Java 21.
The `io.onfhir` API is unchanged in source, but every consumer must recompile;
see the [migration guide](docs/migration/4.x-to-5.0.0.md). Applications on
Spark 3.5, or on Java below 21, stay on 4.x.

### Changed

- **Breaking:** the artifacts require Java 21 or newer (class file version 65;
  4.x targeted Java 11). Building the reactor requires JDK 21, enforced at the
  start of the build.
- **Breaking:** json4s moves from 3.7.0-M11 to 4.0.7, the version Spark 4.3.x
  bundles. json4s types are part of the public API and json4s 4.0 relocated
  them (`org.json4s.JsonAST$JObject` became `org.json4s.JObject`), which
  changes the binary signature of most methods that take or return FHIR
  content. Sources that import `org.json4s.JsonAST.*` still compile.
- **Breaking:** `onfhir-path_2.13` needs the ANTLR 4.13 runtime
  (`antlr4-runtime` 4.7 to 4.13.1, the version Spark 4.3.x bundles). The
  FHIRPath parser is regenerated with the matching tool from an unchanged
  grammar; a runtime older than 4.10 cannot load it.
- Scala 2.13.16 to 2.13.18, the patch release Spark 4.3.x is built with.
- Jackson moves to 2.21.9. Every Scala module now declares `jackson-databind`
  and `jackson-core` directly, so applications resolve that version without
  managing it themselves. It stays on the 2.21 line because Spark 4.3's
  `jackson-module-scala` rejects 2.22 and newer.
- `onfhir-client_2.13` moves to `nimbus-jose-jwt` 10.11 (from 9.37.3) and
  `oauth2-oidc-sdk` 11.39.1 (from 11.9.1).
- commons-lang3 3.17.0 to 3.20.0, commons-text 1.13.0 to 1.15.0, slf4j-api
  2.0.18 to 2.0.20, and Typesafe config 1.4.9 to 1.4.10.

### Fixed

- Applications get the Jackson version the libraries are built and tested with.
  4.x managed Jackson to 2.15.2 only inside its own build, so applications that
  did not manage Jackson themselves resolved the 2.12.2 that json4s brings,
  with or without `onfhir-libs-bom`.
- Applications that depend only on `onfhir-validation_2.13` get the Scala
  library it is built with. Before, they resolved the older one json4s brings
  (2.13.5 with 4.0.1).

### Security

- The upgrades close published advisories in dependencies these libraries
  bring in: those against the Jackson versions 4.x was built with (2.15.2) and
  handed to applications (2.12.2), CVE-2025-48924 in commons-lang3,
  CVE-2025-53864 in `nimbus-jose-jwt`, and CVE-2024-57699 in `json-smart`
  (under `oauth2-oidc-sdk`). Another dependency, or Spark's own Jackson on a
  cluster, can still take precedence; see section 3.2 of the migration guide.
- Applications that stay on 4.x should manage Jackson themselves, to 2.15.2 or
  a newer release that their Spark version accepts. The 4.0.0 entry below says
  CVE-2020-36518 is closed, but that holds only where the application does so.

## 4.0.1 - 2026-09-09

### Fixed

- `onfhir-path_2.13` no longer narrows integral values through an IEEE-754
  `Double` on their way into `FhirPathNumber`. `FhirPathValueTransformer`
  converted `JLong` and `JDecimal` with `.toDouble`, and the literal parser
  read the grammar's `NUMBER` token with `String.toDouble`, so above 2^53 - the
  `Double` mantissa limit - adjacent values became one. Distinct `integer64`
  keys rendered as the same string, compared equal to each other, and reached
  the output JSON as a neighbouring value, all without an evaluation error.
  Where such an expression fed a resource id, many source records collapsed
  onto one id. `FhirPathNumber` is `BigDecimal` backed, so the whole
  `integer64` range is now exact.

### Changed

- A number carrying no fractional digits now reports zero decimal places
  instead of one. Reading it through a `Double` used to give it a spurious
  scale, because `Double.toString` always appends `.0`: the quantity literal
  `1 'U'` rendered as `1.0 'U'`, and `2.lowBoundary()` answered `1.95` rather
  than `1.5`. Values written with a decimal point are unaffected - `0.0` and
  `2.386` keep the precision they were written with. Precision-sensitive
  callers of `~`, `toString()`, `lowBoundary()` and `highBoundary()` on
  integral values should re-check their expectations.
- `com.typesafe:config` managed up from 1.4.3 to 1.4.9 and
  `commons-io:commons-io` from 2.18.0 to 2.22.0. Both are compatible-line
  upgrades with no signature impact; consumers resolve the new versions
  transitively through `onfhir-common_2.13` (and `onfhir-client_2.13` for
  `config`).

### Removed

- `onfhir-common_2.13` no longer declares `org.json4s:json4s-xml_2.13` or
  `org.scala-lang.modules:scala-xml_2.13`, so neither reaches consumers
  transitively any more. No module has imported either since the JSON/XML
  formatter (`io.onfhir.util.XmlFormatter`) was deleted in 2020: these
  libraries carry FHIR resources as json4s `JObject`, name the XML media
  types only for content negotiation, and `onfhir-client` rejects
  `application/fhir+xml` outright. The two leave together because the
  explicit `scala-xml` declaration existed to manage `json4s-xml`'s own
  `scala-xml` 1.3.0 up to the 2.x line; dropping only `scala-xml` would have
  brought 1.3.0 back. A consumer that relied on either arriving through
  `onfhir-common` must declare it directly.

## 4.0.0 - 2026-08-17

First independent release of the reusable library family from
`srdc/onfhir-libs`, split out of the onFHIR monorepo and relicensed to
Apache-2.0. The server continues separately as Repofyr (`io.repofyr`
coordinates, GPL-3.0). This is an intentional major release; the complete
upgrade path from 3.x is in the
[migration guide](docs/migration/3.x-to-4.0.0.md).

### Added

- `onfhir-query_2.13`: query/x-fhir-query parsing and in-memory matching as
  a standalone artifact, with the new `FhirQueryEvaluator` /
  `CompiledFhirQuery` parse-once-match-many facade.
- `onfhir-validation`: `FhirValidator` SDK facade with profile selection,
  terminology composition, recursive validation, and contained/Bundle
  reference resolution.
- `onfhir-path`: FHIRPath Normative 1 functions `convertsToBoolean`,
  `convertsToInteger`, `convertsToDate`, `convertsToDateTime`,
  `convertsToQuantity`, `convertsToString`, `convertsToTime`, `toTime`,
  `toChars`, `union`, `timeOfDay`; time-offset literals; one shared clock
  sample per expression evaluation.
- `onfhir-r5_2.13` (`R5Parser` and R5 defaults) and `onfhir-stu3_2.13`
  (STU3 foundation parsers layered on R4).
- Resources-only artifacts `onfhir-definitions-r4`, `onfhir-definitions-r5`,
  and `onfhir-definitions-stu3` packaging the HL7 FHIR standard definitions
  (CC0 1.0) with release-qualified file names.
- `onfhir-libs-bom` for version-aligned multi-module consumption.
- Config-driven construction for the typed runtime settings:
  `FhirCapabilityDefaults`, `FhirResultDefaults`, `FhirRequestDefaults`, and
  `FhirSubscriptionSettings` gain `Standard` presets and `fromConfig`
  companions. Each takes an already-scoped `com.typesafe.config.Config`
  subtree (`fhir.default`, `fhir.subscription`) and reads relative keys; every
  key is optional and falls back to `Standard`. No `reference.conf` is
  shipped, so the artifacts reserve no key paths in a consumer's
  configuration. In configuration, `search-handling` and `return-preference`
  accept the bare token (`strict`, `representation`) as well as the full
  header code; `fromCode` remains strict for the header form.
- `onfhir-common_2.13` declares `com.typesafe:config` (Apache-2.0), the
  configuration model in the `fromConfig` signatures.

### Changed

- All Akka HTTP types in public signatures replaced by the transport-neutral
  model (`java.net.URI`, `java.time.Instant`, `HttpStatus`, `HttpMethod`,
  `FhirMediaType`/`FhirContentType`, `EntityTag`, `AuthenticateChallenge`,
  `OrderedQuery`); contract specified in ADR 0001.
- `onfhir-client` rewritten on the JDK HTTP client: implicit
  `ExecutionContext` instead of `ActorSystem`, neutral interceptor API,
  `onfhir.client.http` configuration, asynchronous bearer-token refresh,
  and `FhirClientException`/`BundleRequestParsingException` error model;
  `executeAndReturnOperationOutcome` fails the returned `Future` on error
  responses.
- Every `onfhir-client` configuration entry point takes an already-scoped
  subtree and reads relative keys, so the library hardcodes no key path.
  `BearerTokenInterceptorFromTokenEndpoint.getFromConfig` no longer reads the
  absolute path `onfhir.client.authz` off a root config; pass
  `config.getConfig("onfhir.client.authz")` instead. The signature is
  unchanged, and a root config now fails at construction with a
  `ConfigException.Missing`.
- Library classes take explicit configuration parameters
  (`FhirSearchHandling`, `FhirEndpointSettings`, `FhirResultDefaults`,
  `FhirCapabilityDefaults`, ...) instead of reading the server's global
  `OnfhirConfig`.
- `FHIRSearchParameter.components` is an ordered `Seq[String]` (composite
  values bind positionally).
- `FhirExpressionEvaluator.evaluateExpression`/`satisfies` report an unknown
  expression language through the returned `Future` instead of throwing.
- `BaseFhirProfileHandler` moved to `onfhir-config` and accepts any
  `BaseFhirConfig`.
- Modules declare only `slf4j-api`; consumers choose the logging provider
  (Logback is no longer exported).
- `io.onfhir:onfhir-template-engine` corrected to
  `io.onfhir:onfhir-template-engine_2.13`.
- Jackson (transitive, under json4s) managed up from 2.12.2 to 2.15.2 via
  the imported `jackson-bom` - the version Apache Spark 3.5.x bundles -
  closing CVE-2020-36518 (stack exhaustion on deeply nested untrusted
  JSON). The json4s line itself stays at the Spark-3.5-compatible
  3.7.0-M11 because json4s types are part of the public API.
- `onfhir-path` no longer packages its ANTLR grammar, generated `.tokens`
  files, or the ANTLR tool JAR (artifact size 2314 KB to 473 KB).

### Removed

- Akka and Pekko from all sources, resources, and resolved dependency
  graphs.
- `org.antlr:stringtemplate` from `onfhir-path`: a leftover of build-time
  grammar generation that no source referenced, which also transitively
  removes `org.antlr:antlr-runtime:3.3` from every consumer's dependency
  graph. Only `antlr4-runtime`, which the generated parser uses, remains.
- The packaged `application.conf` from `onfhir-client`. A library must not
  ship one: `ConfigFactory.load()` merges every `application.conf` on the
  classpath in classloader order, so the jar's values could silently override
  a consumer's own. Its only live keys restated `ClientHttpSettings`'
  hardcoded defaults, which `fromConfig` already falls back to on an empty
  config, and the rest was commented-out sample text kept in the module
  README. No `reference.conf` replaces it, consistent with the rest of the
  family reserving no key paths.
- Server runtime concerns (routing directives, persistence, auditing,
  authorization runtime, events/Kafka, HTTP response exceptions,
  `OnfhirConfig`): continued in the Repofyr server under `io.repofyr`
  coordinates, GPL-3.0.

### Fixed

- `FhirPathEnvironment` no longer resolves unsupplied `%name` variables from
  the OS process environment (see Security below).
- `FHIRUtil.extractValueOptionByPath` returns values for paths containing
  array indexes (previously silently `None`).
- Template engine: FHIRPath results containing `$` or `\` no longer corrupt
  regex replacement (`Regex.quoteReplacement`); `validateExpression` no
  longer rejects every valid template (inverted check); missing template
  content raises `FhirExpressionException` instead of
  `NoSuchElementException`; section objects are field-order independent.
- `AbstractFhirPathFunctionLibrary.getFunctionDocumentation()` resolves
  `returnType`/`inputType` entries written as `FHIR_DATA_TYPES` or
  `FHIR_PARAMETER_TYPES` references to their plain values. They previously
  leaked the wrapping `Option` into the `Seq[String]` (for example
  `Some(number)` for `agg:sum`), which surfaced in anything serializing the
  documentation. A reference that cannot be resolved is now logged and
  dropped instead of being reported as `None`.
- `TerminologyParser` ValueSet filter-operator handling; unversioned
  ValueSet references resolve to the latest version.
- Client defects found by the new contract suite, including shared
  `OperationOutcome` parsing.

### Security

- FHIRPath expressions (profile invariants, search parameter definitions,
  subscription criteria, mapping templates) could read process secrets via
  the `%name` fallthrough to `sys.env` and surface them in validation
  diagnostics or mapped resources. The fallthrough is removed; unsupplied
  variables resolve to empty and deployments must pass values explicitly
  with `withEnvironmentVariable`.
