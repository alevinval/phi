# Agent instructions

## Documentation discipline

Docs must not duplicate what the code already says. When a detail can be
inferred by reading the code, do not restate it in prose — that is how
docs drift.

- `README.md`: user-facing only — what phi is, how to run it, its
  configuration surface, and its security model. No internals.
- `ARCHITECTURE.md`: high-level concepts only — package organisation
  and clean-architecture boundaries. No file/function inventories,
  signatures, defaults, or behaviour lists.
- This file: working rules for agents. Nothing else.

If a fact belongs in exactly one place, put it there: behaviour and
defaults in the code (and its tests), user-facing surface in `README.md`,
structural principles in `ARCHITECTURE.md`. Do not copy a fact between
documents, and do not add a new document for facts another already owns.

## Verification

Before finishing any work that touches Blood code, run `blood lint`
from the repo root and fix any warnings it reports — including
pre-existing ones in files you touched. Do not finish with new lint
warnings, and do not silence a finding by disabling its rule unless
that is the actual change requested. If `blood lint` reports a
warning you judge out of scope, say so explicitly in your summary
rather than leaving it unmentioned.

## Code

Follow the boundaries in `ARCHITECTURE.md`: dependencies flow one way
(`core <- tools <- engine <- tui-app`), `core` stays pure, and front
ends consume only the engine's public API.
