# forkoff

Hand you one command that forks this conversation, whole transcript included, into a session you resume in another terminal while this one carries on. Unlike Claude Code's `/branch`, which moves you into the copy, or `splitoff`, which hands a summary to a background agent, it leaves this session where it is and gives the fork, with every message so far, to you.

## When to use

- You want to try another direction from here without leaving this conversation.
- You want a second session that knows everything this one does, side by side with it.

This skill must be invoked explicitly. When the other session should work on its own while you stay here, use `splitoff`, because it hands the work to a background agent instead of to you.

## Getting started

```text
/forkoff
```

In Codex, use `$forkoff`. The reply is one command; paste it into another terminal.

### Options

| You type | The fork runs on |
| --- | --- |
| `/forkoff` | the model this session uses |
| `/forkoff <model>` | the model you name |

## The fork

The command resumes this session's ID with a fork flag (`claude --resume <id> --fork-session`, or `codex fork <id>` in Codex), so the new session gets its own ID and this one stays as it is. It changes into this session's working directory first, because the fork starts wherever the command runs. The copy is taken when you run the command, not when the skill replies.

## It's working if

- The reply is a single command carrying this session's ID.
- Running it opens a session that remembers this conversation under a new ID, while this terminal keeps going.

## Limitations

- The fork holds the conversation up to the moment you run the command; whatever this session does afterwards stays here.
- Both sessions start in the same working directory, so files one edits change under the other. When both will edit, change the `cd` in the command to another worktree of the repository.
- In Claude Code, the fork is a separate process: approvals granted for this session only, and flags this session was launched with (such as `--add-dir`), stay here. Approve again in the fork, or add the flags to the command.
