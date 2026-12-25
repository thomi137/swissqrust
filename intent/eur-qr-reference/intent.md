# Intent: reject QR references on EUR bills

Author: drafted by Claude for Thomas Prosser, 2026-12-25. Status: accepted 2026-12-25.
Source: [issue #2](https://github.com/thomi137/swissqrust/issues/2), finding G7 in
[COMPLIANCE.md](../../tests/data/six/COMPLIANCE.md).

## Problem

`swiss_qrust` accepts a EUR bill with a QR-IBAN and QR reference (QRR). The
Implementation Guidelines v2.4, in force since November 2026, allow that
combination for CHF only (2.10, 2.12.1, 4.2.2, 4.3.2).

Issue #2 deferred the fix to November 2027, because v2.3 remains valid until
then. SIX's [factsheet for software providers](https://www.six-group.com/dam/download/banking-services/standardization/qr-bill/factsheet-qr-bill-euros-erp-en.pdf)
(14 December 2026) adds two facts the issue does not mention:

- Each financial institution sets its own switchover date. November 2027 is the
  latest date, not a common one.
- SIX recommends that software which generates QR-bills switches early.

A bill generated today can therefore become unpayable before November 2027,
depending on the bank, and the library gives no warning.

## Proposed outcome

- A EUR bill with a QR reference fails validation with an error that says why.
- EUR bills with an IBAN and a Creditor Reference (SCOR), or with an IBAN and no
  reference, keep working. So do all CHF bills.
- The SIX vector `QRR-EUR` conforms, and no known gaps remain.

## Affected users and systems

- Library users who issue EUR bills with a QR-IBAN. They need an IBAN, with
  either a Creditor Reference or no reference.
- The CLI, GUI and web demo, which all validate through the library.
- Nobody who only issues CHF bills.

## Constraints

- This is a breaking change, so it needs a new minor version (`0.4.0`) and a
  release note.
- The library does not know a bank's switchover date and must not guess it.
- Validation must not depend on today's date: the same input always gives the
  same result.

## Decisions

1. **When do we reject?** From `0.4.0`, with an explicit opt-in for the old
   behaviour (Thomas, 2026-12-25). Users whose bank still accepts these bills can
   upgrade without losing them. Rejecting without an opt-in, or waiting until
   November 2027, were the alternatives.
2. **The opt-in is temporary.** It is removed once v2.3 expires, and needs a
   reminder that does not rely on anyone remembering.
