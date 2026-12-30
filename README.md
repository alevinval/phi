# phi

Minimal coding harness in Blood language. Talks to a local
OpenAI-compatible chat server, streams reasoning and tool calls, and
exposes `$` (bash), `ipython` (interactive Python), and `read` (parallel file reads) tools to the model.

## Usage

From the repo root:

    blood run                # TUI if stdin/stdout are a TTY, else line REPL
    blood run -- "prompt"    # single-shot prompt

Only command: `/new` (Ctrl-C / EOF quits). TUI: `alt+t`/`alt+o` toggle thinking/tool-call blocks.

## Security model


`$` runs arbitrary `bash -c` and `ipython` runs arbitrary Python, by
design: this is a local harness, not a sandbox. Tools run with your user
permissions in the current directory.
