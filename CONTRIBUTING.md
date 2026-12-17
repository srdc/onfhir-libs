# Contributing

Thank you for contributing to the onFHIR reusable libraries. Read `AGENTS.md`
and the [4.x to 5.0.0 migration guide](docs/migration/4.x-to-5.0.0.md) before
changing a public contract. Building requires JDK 21.

## Licensing

Contributions are accepted under the Apache License 2.0, as its section 5
describes. The contributor approval for the Apache-2.0 relicensing is recorded
in `docs/release/library-relicensing-audit.md`.

## Before submitting

- Keep reusable-library code independent of Akka, Pekko, and server runtime
  concerns.
- Record user-visible changes in `CHANGELOG.md`. A binary-incompatible
  change or class relocation additionally needs, in the same change, a row
  in the migration guide under `docs/migration/` and a reconciled MiMa
  baseline under `docs/compatibility/`. Binary breaks are only accepted
  for the next major release.
- Run the relevant module tests and the full library reactor.
- Run `powershell -File scripts/check-forbidden-imports.ps1`.
- Ensure release JARs retain `META-INF/LICENSE` and `META-INF/NOTICE`.
