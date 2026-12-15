# VAID / AMEP interoperability

An interop record for a VAID profile within **AMEP** (Agent Mandate and
Effect Protocol), Staford Titus's open standard for independently
recomputing whether an agent's executed effect stayed inside authority
that was still live. AMEP: [github.com/stafordtituss/amep](https://github.com/stafordtituss/amep).

The profile registers [VAID](https://github.com/solara-associates/vaid) as
an AMEP token format: a VAID delegation chain carried as AMEP Mandate and
Delegation objects, with VAID's revocation check expressed as AMEP
Revocation and Status objects.

## What this is, and isn't

- **Is**: a proposal (`AMEP-Proposal-4-vaid-profile.md`, authored on the
  VAID side) plus a working adapter and 12 conformance vectors, with a
  **cold runner** that recomputes every vector's verdict importing only
  `amep_protocol` and the profile module — no VAID code (`vaid_mint`,
  `vaid_pop`) is imported at verification time. That is the independent
  part: AMEP's own protocol machinery, not VAID's, is what decides
  pass/fail once a vector is on disk.
- **Isn't yet merged**: this is an open proposal under discussion
  ([stafordtituss/amep#163](https://github.com/stafordtituss/amep/issues/163)),
  not a shipped AMEP profile. Status in the proposal's own header: "Draft
  for discussion."
- **Isn't yet two-sided**: the adapter, vectors and cold runner were
  written on the VAID side, against AMEP's published protocol. AMEP's own
  maintainer has not yet published a counter-run.

## Result

**12/12 vectors pass cold** (`run_cold.py`, importing only `amep_protocol`
and `vaid_amep_profile`, no VAID library code):

| Vector | Case | Outcome |
|---|---|---|
| P1 | valid chain with a fresh revocation status | preserved |
| P2 | delegation revoked before the invocation | violated |
| P3 | revocation after the invocation, with a fresh status | preserved |
| N1 | delegation that widens its parent's scope | rejected |
| N2 | status whose `revoked_at` precedes the invocation | violated |
| N3 | required status that is absent | unresolved |
| N4 | status self-asserted by a non-issuer key | unresolved |
| N5 | stale status whose `as_of` precedes the call | unresolved |
| N6 | effect outside the delegated scope prefix | violated |
| N7 | VAID capability with no AMEP mapping | not dropped in translation (unresolved) |
| N8 | unknown `scope_boundary` kind | fails closed to unresolved |
| N9 | signed status with lookup unavailable | unresolved |

## Contents

- [`AMEP-Proposal-4-vaid-profile.md`](AMEP-Proposal-4-vaid-profile.md) — the
  joint proposal: the two guarantees the profile makes (revocation as
  recomputable evidence, not a presenter claim; a total, fail-closed
  capability/scope mapping), the motivation, and the discussion link.
- [`interop-vaid/`](interop-vaid/) — the adapter and test harness:
  - `vaid_amep_profile.py` — the VAID-to-AMEP mapping, the `vaid` token
    format, and the packet-level verdict.
  - `generate_vectors.py` — deterministic vector generator (mints a real
    VAID chain via `vaid-mint`).
  - `run_cold.py` — the cold entry point: recomputes every vector from the
    published `out/` directory with no VAID code imported.
  - `test_profile.py` — reference checks, including a mutant test that a
    verifier trusting presenter-supplied status must fail.
  - `out/` — the 12 generated AMEP-packet vectors (`positive/`,
    `must-reject/`) plus the key set and index.

## Links

- AMEP: [github.com/stafordtituss/amep](https://github.com/stafordtituss/amep)
- Proposal discussion: [stafordtituss/amep#163](https://github.com/stafordtituss/amep/issues/163)
- The VAID standard: [github.com/solara-associates/vaid](https://github.com/solara-associates/vaid)

## License

Apache-2.0 (matching VAID and AMEP's code license). See [`LICENSE`](LICENSE).
