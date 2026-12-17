# MiMa 4.0.1 Compatibility Reconciliation

> **Historical record.** This pair (`mima-4.0.1-accepted.txt` and this document)
> is the permanent record of what 5.0.0 changed relative to 4.0.1. It is no
> longer regenerated: after the 5.0.0 release the gate was retargeted at the
> published 5.0.0 API, so the live pair is
> [`mima-5.0.0-reconciliation.md`](mima-5.0.0-reconciliation.md) with
> `mima-5.0.0-accepted.txt`.

The accepted machine baseline (`mima-4.0.1-accepted.txt`) compares the current
reusable JARs with the published `4.0.1` artifacts on Maven Central. Version
`5.0.0` is intentionally a major release. This table groups every reported
issue family and connects it to the consumer-facing
[4.x to 5.0.0 migration guide](../migration/4.x-to-5.0.0.md) rather than
restating individual findings.

| MiMa report group | Intended change / migration-guide section |
|---|---|
| `IncompatibleMethType` and `IncompatibleResultType` in Common, Client, Path, Query, Config, Expression, Validation, Template Engine, R4, and STU3 | json4s 4.0 moved the AST types from `org.json4s.JsonAST$*` to `org.json4s.*`; every signature that mentions FHIR content changes with them (guide 3.1) |
| `ReversedMissingMethod` on traits and abstract classes (`IFhirFoundationResourceParser`, `IOnFhirClient`, the terminology services, the validators, `IFhirExpressionLanguageHandler`, `FhirPathResult`, ...) | the same relocation seen from an implementor: the abstract method carries the new json4s type, so an implementation compiled against 4.x does not implement it (guide 3.1) |
| `DirectMissingMethod` (`IFhirFoundationResourceParser.parseStructureDefinition`, `FhirRestriction.matches`, and the `evaluateExpression$default$3` / `satisfies$default$3` default arguments of `IFhirExpressionLanguageHandler`) | the same relocation: the method exists with the new json4s type, and MiMa reports the old signature as missing (guide 3.1) |
| Definitions R4, R5, and STU3; R5 | `COMPATIBLE` |

The report holds 401 findings in ten artifacts. They were checked against the
class files as well as by reading the report: listing every public and
protected member of the 4.0.1 and 5.0.0 JARs with `javap` and rewriting
`org/json4s/JsonAST$` to `org/json4s/` makes the two lists identical in all
eleven Scala artifacts. Nothing was removed, added, or changed for any other
reason, including the regenerated ANTLR classes in Path.

## What else may enter this baseline

Until 5.0.0 ships, another intentional break may be added, with its own row
here and its own migration-guide entry in the same change (see the
`mima-update` skill). Anything else the gate reports is a regression to fix in
the code.

After 5.0.0 ships, the gate is retargeted at it (RELEASING.md section 5) and
this pair becomes the permanent record of what 5.0.0 changed. It is then never
regenerated. Within the 5.x line the new baseline holds nothing but
`COMPATIBLE`: patches fix behavior, minors only add, and breaks wait for the
next major.

## Historical record

The 3.x-to-4.0.0 breaks remain in
[`mima-3.3-reconciliation.md`](mima-3.3-reconciliation.md) alongside the machine
baseline `mima-3.3-accepted.txt`.

`$newArtifacts` in `scripts/check-binary-compatibility.ps1` is empty and must
stay empty unless a genuinely new coordinate ships: an artifact named in that
list is skipped rather than compared, so a stale entry silently stops checking
it.
