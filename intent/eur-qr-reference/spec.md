# Spec: reject QR references on EUR bills

From [intent.md](intent.md). Status: accepted 2026-12-25.

## Requirements

**R1. Reject by default.** `BillData::new` and `BillData::try_from(InputBill)`
return an error for a EUR bill with a QR reference. The new variant is
`BillError::QrReferenceRequiresChf`, with this message:

> QR reference (QRR) can only be used for CHF; for EUR use an IBAN with a
> Creditor Reference (SCOR) or without a reference

**R2. Opt in from an input file.** `InputBill` gets a new optional field,
`allow_eur_qr_reference`, which defaults to `false`. With `true`, the bill is
accepted as in `0.3.0`. The CLI and GUI support it without code changes, because
they read `InputBill`.

```toml
currency = "EUR"
allow_eur_qr_reference = true
```

**R3. Opt in from Rust.** A new constructor,
`BillData::new_allowing_eur_qr_reference`, takes the same arguments as
`BillData::new`. It is marked `#[deprecated]` from the start, so the compiler
tells its users that it will go away. The signature of `BillData::new` does not
change.

**R4. The opt-in relaxes only this rule.** Every other check still applies,
including the QR-IBAN and QR reference pairing. On any other bill the opt-in has
no effect.

**R5. Nothing else changes.** CHF bills and EUR bills with SCOR or no reference
give the same result and the same QR data as in `0.3.0`.

**R6. The compliance record is up to date.** `QRR-EUR` loses its `known_gap`
marker, the vectors are regenerated, and `COMPLIANCE.md` marks G7 as fixed and
describes the opt-in.

**R7. The opt-in has a removal date.** The code comment, the deprecation note and
`COMPLIANCE.md` all say it goes on 1 November 2027 and link issue #3, which
tracks the removal. Issue #2 is closed by this change.

## Out of scope

- The web demo gets no switch for the opt-in. It shows the error from R1.
- No check of today's date, in the library or in the tests.
- Converting QR references to Creditor References.

## Concerns

1. **Breaking change.** The new `BillError` variant and the new `InputBill` field
   can break code that matches exhaustively or builds `InputBill` by hand.
   `0.4.0` covers this.
2. **The opt-in outlives a bank's switchover.** The library cannot tell when a
   bank has switched, so the documentation must tell users to ask their bank.
3. **After removal, the input field is silently ignored.** `InputBill` accepts
   unknown fields, so old files still load and then fail with the error from R1.
   That error is clear enough on its own.
