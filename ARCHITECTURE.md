# Architecture

Clean architecture, adapted to Blood: a workspace of six packages under
`pkg/`, sharing one `namespace phi`. Boundaries are package boundaries,
enforced by each package's `deps` and capability (`caps`) declarations in
`package.blood`, and by `blood check`.

## Dependency rule (one-way)

```
core <- prompt <- engine <- tui-app, repl
  \           (tools also depend only on core)
```

- `phi.core` depends on nothing.
- `phi.tools` depends only on `phi.core`.
- `phi.prompt` depends only on `phi.core`; it assembles the seeded system prompt from loaded context.
- `phi.engine` depends only on `phi.core`, `phi.tools`, and `phi.prompt`.
- `phi.tui` depends on `phi.engine` and on `phi.repl` for the non-TTY
  front end, and directly on `phi.core` only for shared contract types
  and dispatch. It must not depend on `phi.tools`.
- `phi.repl` depends on `phi.engine` and `phi.core` only, and holds the
  plain-text front end (line REPL and single-shot); `phi.tui` holds only
  the TUI UI.

Nothing depends upward: a layer never imports from a layer above it.

## Layers

| Layer | Package | Responsibility |
|---|---|---|
| Core | `phi.core` | Pure domain logic: messages, agent decisions, config values, dispatch, errors. No host effects. |
| Prompt | `phi.prompt` | System-prompt construction: static identity plus loaded dynamic context, in fixed order. |
| Tools | `phi.tools` | Executing tools and the tool catalog the model sees. Host effects only through the capabilities it is granted. |
| Engine | `phi.engine` | Driving a conversation: transport, request encoding, config resolution, and presentation of engine results. Owns the session and tool-execution sessions; exposes one public API to front ends. |
| Front end | `phi.tui` | Composition root and the TUI UI. Consumes only the engine's public API plus the shared core contract; rendering, input, and threading live here. |
| Front end | `phi.repl` | Plain-text front end: line REPL and single-shot prompts. Consumes only the engine's public API plus the shared core contract. |

There is no repository layer: there is no persisted aggregate. State is
in-memory only; add a repository only when persistence arrives.

## Boundaries

- `core` stays pure: no host effects, no I/O, no presentation. Anything
  needing host effects belongs in a higher layer and takes `core` types
  as values.
- Front ends never construct engine-internal sessions or call engine
  internals; they submit prompts through the engine and render the
  events it emits. The shared event type from `core` is the only
  engine-to-UI contract.
- Tool mechanics (what tools exist, when and how to use them) belong to
  the tool catalog in `phi.tools`, not to prompts or front ends.
