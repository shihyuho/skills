# Step preferences

Read this before saving steps, before migrating preference data, or when the config directory has no `steps.json` and a legacy file exists. The config directory, step precedence and host invocation rules stay in the main workflow.

## Read legacy files

Earlier versions kept role choices at `~/.config/softleader/agent-skills/scope-it/sources.json`, and before that at `~/.config/softleader/agent-skills/scope-it-remake/sources.json`. While the canonical file is absent, read the first of these that exists, read-only, and tell the user the canonical path each time you use it.

- **v3** (`{"schema_version":3,"scope":"<skill identity>","tickets":"<skill identity>"}`) records the user's selection and consent: use it as the steps `[scope, tickets]`, leaving out a role it lacks.
- **v2, v1 or an unknown version** carries no consent this workflow can rely on: offer its choices as the recommended steps at alignment, and treat them as chosen only when the user picks them.

## Migrate

Copy legacy choices to the canonical file only when the user asks for the migration. First confirm, without writing, the source file, the steps it yields and any canonical file already present. Create the canonical directory without overwriting or merging existing canonical data, write the v4 file, and read it back. Leave the legacy file in place unless the user approves removing it. Report the old path, the new path and the readback.

## Save the approved steps

Propose the exact steps to save, with the consent they record, and save only after the user approves. Reread the canonical file first and keep its unrelated fields; when its steps changed since the proposal, propose again. Read the file back after writing. A failed save leaves only the save unresolved; what the steps produced stands.
