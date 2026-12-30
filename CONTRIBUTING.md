# Contributing

Bloodbox is pre-alpha. Contributions should follow `docs/PROYECTO.md`.

## Setup

Requires Linux x86-64 (WSL on Windows), Clang 16+, and Blood `0.0.27`.

```sh
blood toolchain use 0.0.27
blood test
blood check
blood lint
```

## Code standards

- Follow `blood guide style` and `blood guide naming`.
- Export with `pub`; everything else stays private.
- Use typed errors with `fails`; do not hide them with generic `catch`.
- Every input or output appears in `needs`.
- No `std.Unsafe` or FFI without an ADR.
- Small functions; comments explain why.
- Identifiers in English; README documentation in Spanish and English.

## Tests

- Unit: tape format, comparison, redaction.
- Property: encode/decode preserves data; shrinking preserves the failure.
- Integration: record, replay, and generate with the demo.
- Model (`verify`): never two charges for a fixed order.
- Security: fake secrets must not appear in any tape; corrupt or huge tapes.
- Determinism: 100 identical replays.

Rules: every fixed bug gets a failing test first. Tests never use the real network. Never delete or weaken a test to make CI pass.

## Git

- `main` is protected and always green. Use short branches: `feat/t1-2-clock`, `fix/...`, `docs/...`, `spike/...`.
- Use Conventional Commits in English: `type(scope): description`, imperative, at most 72 characters.
- Types: `feat`, `fix`, `test`, `docs`, `refactor`, `perf`, `ci`, `build`, `chore`.
- Scopes: `core`, `redact`, `record`, `replay`, `shrink`, `explore`, `gen`, `cli`, `demo`, `repo`.
- Breaking change: `feat(core)!: change tape format`.
- One commit is one logical change and keeps the project green.
- One PR per task, squash merge; PR title follows the same format.
- SemVer: `v0.x.y`. Update `CHANGELOG.md` in every release.
- Never force-push to `main`, skip hooks (`--no-verify`), or commit secrets or real tapes.

## Quality gate

Run `blood test`, `blood check`, and `blood lint` before committing.
