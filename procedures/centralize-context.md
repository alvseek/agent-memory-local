# Centralize Context

Move a localized project's memory out of its repository and back into the central store (Munnin and Hermod). This is the reverse of `/localize-context`. When it finishes, the project uses the normal `/awaken-coder` and `/project-wrap-up`, with no local override.

## Arguments

`$ARGUMENTS`

- `/centralize-context` — list the current project's local memory and where each item would go. Changes nothing.
- `/centralize-context --apply` — list, wait for approval, then move.

## What Moves

| In the repository | Central destination |
|---|---|
| `.agents/session/<theme>.md` | One Munnin episode per theme **and per agent** |
| `.agents/knowledge/<file>.md` | One Hermod shared context entry |
| `docs/orientation-map.md` | The project's Hermod map |
| `.agents/session/index.md`, `.agents/knowledge/index.md` | Not moved. Their lines become the records' summaries |
| `.agents/README.md` | Not moved. It only explains the folder |
| Everything else in `docs/` | Stays in the repository as ordinary documentation |

**Episodes need an owner.** `.agents/session/` belongs to the project, but a Munnin episode belongs to one agent, and `/awaken-coder` shows an agent only its own episodes. The owner is the `(agent: <domain>)` tag in each entry heading:

- One agent wrote every entry in the file: create one episode under that agent.
- Several agents wrote entries: create one episode per agent with the same title, each holding only that agent's entries, newest first.
- An entry has no tag: ask who owns it. Never guess.

**Knowledge stays shared.** Any agent could read `.agents/knowledge/`, so its files become shared entries. Use an agent entry only when [USER-NAME] asks for one.

## Step 1: Check the Repository

1. Take the project name from the remote repository name.
2. Confirm that `.agents/session/`, `.agents/knowledge/` or a localized map exists. An `.agents/` folder holding only other things, such as `skills/`, is not localized memory. Report that and stop.
3. Check `git status`, `git worktree list` and the unmerged branches for local memory that differs from the current checkout. Report any difference and settle which version is right before moving anything.
4. Confirm that the local memory is committed and pushed. Git history is the backup.

## Step 2: List and Wait

Read the central side: Munnin's `list_memories(project=<project>, include_archived=true)`, and Hermod's `list_shared_context(project)`, `list_agent_context(project, agent)` for each owner, and `read_map(project)`.

Give every file one row: its size, entry count, owner, newest entry date, destination and action. The actions are:

- **Create**: nothing central covers it.
- **Replace pointer**: the central record only points at the local file. Reuse its UUID.
- **Merge**: a central record has the same title and owner, and content of its own. Combine the entries newest first and drop exact duplicates.
- **Ask**: the owner or the correct version is unclear.

Also list:

- Central records with no local file. They stay as they are.
- Files holding possible secrets. Never move one without a decision.
- Live files that link to `.agents/` or to the map, since they need an edit in Step 5.

Without `--apply`, stop here. With it, wait for [USER-NAME] to approve the list. Nothing is written before that.

## Step 3: Write to the Central Store

**Copy the text; never retype it.** When an agent calls a write tool itself, it reproduces the whole body and can change it. Use a script that reads each file and calls the Munnin and Hermod MCP tools directly:

- The script signs in through the browser with a public native OAuth client that has a loopback redirect, once per server. [USER-NAME] approves each sign-in. Keep the tokens in memory only, and never take them from another program's saved credentials.
- Run it once offline first, to build every payload and check entry counts, owners and summary lengths.
- Before the first write, confirm that the login sees the project's existing records. A different account would look empty and accept the writes.
- Normalize line endings to LF.

1. **Episodes**, in order of their newest entry, **oldest first**. Munnin stamps every insert with the current time, and awakening picks the most recently modified episode, so the newest theme must be written last.
   - Use Munnin's `insert_memory` with `record_type: episode`, `scope: agent`, `agent_id`, `project`, `title` (the filename without `.md`), `tags`, `content`, `content_summary` and the current `template_version` from `episodic-entry-template`.
   - Send the whole file for a single-owner theme. The original dates stay in the entry headings.
   - Take the summary from the session index. The limit is 1000 characters; shorten a longer one.
   - Do not use `create_episode`. It adds a heading with today's date.
   - To replace a pointer, send its `uuid`. That overwrites the record. Never reuse the UUID of an archived record, because the insert makes it live again.
2. **Knowledge** with Hermod's `create_shared_context_entry`: the theme is the filename, and the summary comes from the knowledge index. Move the file header's description and tags into the record fields and leave the header out of the body.
3. **Map** with `update_map` when a map or stub exists, otherwise `create_map`. Drop `source_of_truth: project`, and remove or repoint entries that link into `.agents/`. If `docs/context-index.md` exists, make sure the map has an entry for it.

Stop at the first failed write and report what was already written. Before retrying, list the central records again and skip those that already match, because a repeated insert without a UUID creates a duplicate.

## Step 4: Verify

1. Compare every record with what was sent. Munnin's `get_memory(uuid, include_edit_context=true)` returns the SHA-256 of the whole stored body in `edit_body.sha256`, for episodes and context entries alike. Compare the map with the text `read_map` returns.
2. Count: every local entry must appear in exactly one central episode.
3. Call `awaken_coder` for each owner. The newest local theme must be the newest episode, and the context index and map must show the moved entries.

If anything differs, fix it and verify again. Do not continue to Step 5 with a mismatch.

## Step 5: Clean Up the Repository

Show the results of Step 4 and wait for [USER-NAME] to confirm the deletion. Then:

1. Delete `.agents/session/`, `.agents/knowledge/`, `.agents/README.md` and `docs/orientation-map.md`. Keep anything else in `.agents/`.
2. Remove the local-memory and orientation-map sections from `AGENTS.md`.
3. Fix the live links listed in Step 2, and correct moved knowledge entries that mention the deleted files. Leave completed plans and session entries unchanged; relative links inside session entries stop working.
4. Remove the old `home: project` stub from the markdown store (`[AGENT-MEMORY-PATH]/shared-memory/<project>/context/`) if that store still has one.
5. Commit only these files. Push when [USER-NAME] approves.

## Step 6: Report

State what moved and where, what stayed, the verification result, the commit, and anything still open.
