# MiMa 5.0.0 Compatibility Reconciliation

The accepted machine baseline (`mima-5.0.0-accepted.txt`) compares the current
reusable JARs with the published `5.0.0` artifacts on Maven Central. The
baseline was retargeted from `4.0.1` to `5.0.0` immediately after the 5.0.0
release (RELEASING.md section 5), so each development cycle in the 5.x line is
measured against the newest published API.

## What belongs in this baseline

Within the 5.x line the baseline should contain nothing but `COMPATIBLE`:

- A **patch** (`5.0.x`) fixes behaviour without changing the API.
- A **minor** (`5.x.0`) only adds, and additions are binary compatible, so they
  produce no findings.
- A **break** belongs in the next major. Deprecate in a minor, remove in the
  following major.

Any non-`COMPATIBLE` entry that appears here is therefore one of two things: a
regression to fix in the code, or work parked for 6.0.0 that must not be
accepted into this baseline. Neither is something to wave through with
`-UpdateBaseline`; that switch requires a reconciliation row here and a
migration-guide entry in the same change (see the `mima-update` skill).

| MiMa report group | Intended change / migration-guide section |
|---|---|
| _(none yet)_ | The 5.0.0 baseline starts clean - all fourteen compared artifacts are `COMPATIBLE` with the published release. |

## Historical record

The 4.x-to-5.0.0 breaks (the json4s 4.0 type relocation) are not restated
here. They remain in [`mima-4.0.1-reconciliation.md`](mima-4.0.1-reconciliation.md)
alongside the machine baseline `mima-4.0.1-accepted.txt`, and the 3.x-to-4.0.0
breaks in [`mima-3.3-reconciliation.md`](mima-3.3-reconciliation.md). None of
them is regenerated again.

`$newArtifacts` in `scripts/check-binary-compatibility.ps1` is empty and must
stay empty unless a genuinely new coordinate ships: an artifact named in that
list is skipped rather than compared, so a stale entry silently stops checking
it.
