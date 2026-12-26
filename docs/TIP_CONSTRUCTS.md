# Tip-of-spec Atto source: construct traceability

Status: **TARGET SOURCE, NOT_EXECUTED.** Written on 2026-12-26 against
[atto-spec](https://github.com/atto-lang/atto-spec) `main` @ `a4902dfb`.

## Two lanes

| Lane | Files | Status |
| --- | --- | --- |
| **Executed** | `src/main.atto` | Behaviour unchanged. `.github/workflows/qualification.yml` compiles and runs it on the pinned Java compiler (`4736062`) and diffs stdout against `PASS event-sourcing`. The only edit is `pub` on `next_state` and `CartLog`, so the parity test can import them. Checked locally: `--check` exits 0 and the guest prints exactly `PASS event-sourcing`. |
| **Tip** | `tip/*.atto` | Typed aggregate, stream, actor and projection. Outside `source.roots = ["src"]`, so `--check` does not see it. |

`tip/parity_test.atto` drives the executed `CartLog` and the tip stream side
by side through all 4^4 = 256 histories. At every step it compares
acceptance, revision, state, stale-retry rejection, full replay and snapshot
replay at every cut, including an inconsistent snapshot. A Python
transcription of both already agrees on all 256. That is a host check, not
guest evidence.

| File | Role |
| --- | --- |
| `tip/cart.atto` | Commands, events (`@EventSchema(stream: #cart, version: 2)`), pure `decide`/`apply`, v1-to-v2 upcaster |
| `tip/stream.atto` | Bounded stream with optimistic appends, verified snapshots and replay; `serial durable actor CartAggregate`; idempotent projection |
| `tip/main.atto` | Demo: appends, a stale-writer conflict, atomic rejection, checkout, projection redelivery |
| `tip/parity_test.atto` | Executed-lane parity, upcaster and projection tests |

## Annotations: both styles

| Spelling | Where |
| --- | --- |
| `@retention(#binary)` / `@target(#enum)` on `define annotation EventSchema { Symbol stream; int version; }` | `tip/cart.atto` |
| `@EventSchema(stream: #cart, version: 2)` and `#[derive(Debug, Eq)]` on the same enum | `tip/cart.atto` |
| `@pure`, `@ensures(...)` | `tip/cart.atto` |
| `@deprecated("...")` on the v1 encoder | `tip/cart.atto` |
| `@mailbox_capacity(32)` on the aggregate actor | `tip/stream.atto` |
| `#![deny(unsafe)]`, `#[derive(...)]`, `#[test]` | all tip files |

## Owner rules applied (2026-12-26)

Explicit `^` in value blocks (implicit only in `if ... then ... else ... fi`
and `::` bodies), `using ... as mut @span`, ownership sigils only at call
sites, and paren-free `check::do ...;` / `assert.equal::do ...;`.
