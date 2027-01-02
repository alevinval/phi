# phi

A minimal coding harness in Blood. It talks to a local
OpenAI-compatible chat server and gives the model shell, Python,
and file tools to work in the current directory.

## Usage

From the repo root:

    blood run                # interactive session
    blood run -- "prompt"    # single-shot prompt
    blood run -- --system-prompt  # print the system prompt and exit
