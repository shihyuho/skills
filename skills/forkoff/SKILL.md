---
name: forkoff
description: "Hand you one command that forks this conversation, whole transcript included, into a session you resume in another terminal while this one carries on."
license: MIT
disable-model-invocation: true
---

# forkoff

Fork this conversation for the user: hand them one command that, run in another terminal, opens a new session holding this whole transcript, while this session carries on unchanged. The fork is the transcript itself, not a summary, and the user's own terminal makes it, so this session's whole job is the command.

The fork copies the transcript as it stands when the user runs the command, and starts in the directory the command runs from, so the command first changes into this session's working directory, quoted for the shell.

## Claude Code

The current session ID is `${CLAUDE_SESSION_ID}`.

```sh
cd '<working directory>' && claude --resume <session-id> --fork-session
```

The fork keeps this session's model; add `--model <model>` only when `ARGUMENTS` names one.

## Codex

Read the current thread ID from the `CODEX_THREAD_ID` environment variable with one shell command.

```sh
cd '<working directory>' && codex fork <thread-id>
```

Add `-m <model>` only when `ARGUMENTS` names a model.

## Reply

Reply with the command alone, in one copyable code block. When the ID is missing or is not a UUID, say so in place of a command: a guessed ID forks the wrong conversation or none.

ARGUMENTS: $ARGUMENTS
