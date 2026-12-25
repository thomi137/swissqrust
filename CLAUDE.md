# swiss_qrust

Rust library that generates Swiss QR-bills as PDF or SVG, following the SIX
Implementation Guidelines (IG) v2.4. Published on crates.io.

## Commands

- Build: `cargo build`
- Test: `cargo nextest run --workspace`, then `cargo test --doc -p swiss_qrust`
- Lint and format: `cargo clippy`, `cargo fmt`
- Regenerate the SIX test vectors: `python3 scripts/gen_six_vectors.py`
- CLI: `cargo run -p swiss-qrust-cli -- --input crates/cli/data/robert_schneider.json --output crates/cli/output/bill.pdf --lang fr`
- GUI: `cargo run -p swiss-qrust-gui`
- Web demo: `cd crates/web && trunk serve --open`
- Check a release: `cargo publish -p swiss_qrust --dry-run`

## Architecture

- `src/` is the published library. `crates/cli`, `crates/gui` and `crates/web`
  use it and are never published (`publish = false`). Shared behaviour belongs in
  the library.
- Flow: TOML/JSON -> `InputBill` -> `BillData` (validated) -> SVG or PDF.
- Validation lives in `BillData::new`, `Address::new` and the `TryFrom`
  conversions, not in the renderers or the apps.
- `build.rs` writes the country list and shapes to `OUT_DIR`.
- `tests/data/six/COMPLIANCE.md` records how the library compares with the IG.

## Conventions

- Library errors use `thiserror`; the CLI and GUI use `anyhow`. Never panic on
  user input.
- Changes to library logic ship with a test. Public API gets a doctest.
- Spec limits count characters, not bytes: use `chars().count()`.
- Cite the IG chapter where code implements a spec rule. Other comments explain
  why, not what.
- No em dashes in docs, comments or commit messages.
- Keep changes minimal. Do not refactor unrelated code.

## Workflow

Larger changes follow the AI-native SDLC playbook, with one folder per change:

1. `intent/<change>/intent.md`: the problem, the outcome and the constraints
2. `intent/<change>/spec.md`: numbered requirements and concerns
3. `intent/<change>/plan.md`: files, order of work, risks and proof
4. Code and tests, checked against the plan

Stop for approval after each file. Small fixes can skip the files.

Never commit, push, tag or publish without being asked. Commit messages use
conventional prefixes (`feat:`, `fix:`, `docs:`, `chore:`) and carry no AI
attribution.
