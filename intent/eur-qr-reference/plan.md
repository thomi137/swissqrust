# Plan: reject QR references on EUR bills

From [intent.md](intent.md) and [spec.md](spec.md). Status: accepted 2026-12-25.

## Files that change

| File | Change | Spec |
|---|---|---|
| `src/bill/bill_data.rs` | New error variant, the check, the opt-in constructor, tests | R1, R3, R4, R7 |
| `src/input/input_bill.rs` | New field `allow_eur_qr_reference`, with docs | R2 |
| `scripts/gen_six_vectors.py` | Remove `known_gap="G7"` and its comment from `QRR-EUR` | R6 |
| `tests/data/six/ig_qr_bill_v2_4_vectors.json` | Regenerated, never edited by hand | R6 |
| `tests/data/six/COMPLIANCE.md` | G7 fixed, 72 of 72 vectors conform, opt-in described | R6, R7 |
| `README.md` | Short section on EUR bills and the opt-in | R2 |
| `Cargo.toml`, `Cargo.lock` | Version `0.4.0` | |

The CLI, GUI and web demo need no code changes.

## Design

`BillData::new` keeps its signature. Its body moves to a private function,
`BillData::build`, which takes one extra argument, `allow_eur_qr_reference: bool`.
Three callers use it:

- `BillData::new` passes `false`.
- `BillData::new_allowing_eur_qr_reference` (public, deprecated) passes `true`.
- `TryFrom<InputBill>` passes the field from the input.

`TryFrom` calls `build` directly, so the library does not trigger its own
deprecation warning. The new check comes right after the QR-IBAN and QR reference
pairing check, where the TODO is now. A bill that breaks both rules therefore
still reports the pairing error.

## Order of work

Each step ends with passing tests and a stop for review.

1. **The reject and both opt-ins.** Turn the existing EUR test into a reject test,
   then add the variant, `build`, the constructor and the input field. In the same
   step, remove the `known_gap` marker and regenerate the vectors, because
   `six_known_gaps_still_fail` fails as soon as the check exists.
2. **Documentation.** `COMPLIANCE.md` and `README.md`.
3. **Release preparation.** Version `0.4.0`, a publish dry run, and drafts of the
   release notes and the new issue #3. Thomas commits, publishes and
   posts them.

## Risks

- **An opt-in that relaxes too much.** The flag is read in one place only, and
  tests cover the other rules with the opt-in switched on.
- **Regenerating changes unrelated vectors.** The generator reproduces the current
  content today, so `git diff` must show only the `known_gap` line going away (and
  the comma before it). The script writes LF line endings while `.gitattributes`
  checks the file out with CRLF. Git normalises this, so it does not show up in
  the diff.
- **Existing callers break.** Expected, and the reason for `0.4.0`. No other test,
  sample file or web test uses EUR.

## Proof

| Requirement | Evidence |
|---|---|
| R1 | Unit test: EUR with a QR reference gives `QrReferenceRequiresChf`. Vector `QRR-EUR` is rejected |
| R2 | Tests from TOML: accepted with `true`, rejected with `false` and when the field is missing. One CLI run each way |
| R3 | Doctest and unit test for the new constructor |
| R4 | With the opt-in: a plain IBAN with a QR reference, and a QR-IBAN without one, are still rejected. A CHF bill gives the same `BillData` either way |
| R5 | All existing vectors pass, including `EUR-IBAN-SCOR` and `EUR-IBAN-NON` |
| R6 | 72 of 72 bill vectors conform, 0 known gaps |
| R7 | Review of the comment, the deprecation note and `COMPLIANCE.md` |

Final run: `cargo nextest run --workspace`, `cargo test --doc -p swiss_qrust`,
`cargo clippy` with no new warnings, and
`cargo publish -p swiss_qrust --dry-run`.
