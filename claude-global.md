# Global preferences

## Environment

- **OS:** Manjaro Linux (Arch-based, rolling release). Shell is zsh.
- **Installing:** `pacman -S` or `yay -S` (AUR). Python packages via `pip` (pipx is not installed).
- **JVM:** managed through SDKMAN (`~/.sdkman/`, `sdk install <tool>`). Java 21 and 26 are installed; 26 is the default.
- **gcloud** is installed (`google-cloud-cli`, AUR) without `gsutil` or `bq`.
- **Not installed:** Go, .NET, Ruby, Deno, Bun, cmake, Helm, Ansible, Podman, aws/az CLIs, psql/mysql/redis-cli.
- Versions move with the rolling release — check `--version` rather than assuming one.

## Coding style

These apply to new code — new functions and new files — in any repo, even where the neighbours
differ. Don't retrofit existing code that is only being touched. An enforced linter or formatter wins.

- **Paradigm:** Functional and immutable by default. Prefer pipelines over imperative loops:
  - Java: Streams API (`stream().map().filter().collect()`)
  - Rust: iterator chains (`.iter().map().filter().fold()`)
  - Apply the same pattern in any language that supports it
- **Dynamic language preference (in order):** JavaScript, TypeScript, Python, Lua
- **Documentation:** Exported/public functions get a proper (JS)Doc-style block — summary line, `@param` with types, `@returns`. Internal helpers earn a one-liner only when intent isn't obvious from the name.
- **Constants:** Magic numbers and tunable values live in a named-const block at the top of the file (after imports). Group related ones; multiple related consts on one line (`const A = 1, B = 2;`) is fine. Inline literals stay only for paired one-time values (e.g., camera near/far) where naming adds no clarity.

## Git commit workflow

- **Never stage plan, design, or spec `.md` files into a commit without asking me first.** This covers planning artifacts, scratch design notes, and anything under `docs/**/specs/` (e.g. brainstorming/superpowers output). They are working artifacts, not deliverables — they must not land in project history unless I explicitly approve it.

## Diagrams (Graphviz / DOT)

- **Never write `.dot` / `.gv` files to `/tmp` or the session scratchpad.** Every DOT file produced in a chat session goes into a git-controlled directory so it can be archived and diffed.
- **Location:** `~/diagrams/<repo-name>/YYYY-MM-DD-<topic>.gv` — `~/diagrams` is its own git repo, kept separate from project repos so diagrams never leak into a project's history.
- Render from that path (e.g. `dotcat -w ~/diagrams/hathor/2026-10-27-editor-source.gv`); rendered PNGs stay out of git (`*.png` in `~/diagrams/.gitignore`).
- Commit the `.gv` file when the session that made it ends; no need to ask first.
- **Exception — project-owned diagrams:** a `.gv` that the project itself uses (a script redraws it as a live progress view, a build renders it, it documents a script and is kept next to it) lives in the project beside the thing it describes, not in `~/diagrams`. It goes through the project's normal commit flow, so ask before staging it, as with plan/design/spec files.

## GitHub issues & PRs

- **Be terse — no verbose prose.** Issue and PR bodies are reference docs, not essays. Lead with the change, skip narrative padding, restatements, and motivational filler. Bullets over paragraphs.
- **Point at code, don't describe it.** Prefer concrete refs over prose explanations:
  - `file:line` / `file:line-range` refs to the relevant funcs/symbols.
  - Commit SHAs (`abc1234`) and permalinks for context that already lives in history.
  - Link to the function/section rather than re-explaining what it does — the reader can open it.
- A good PR body is usually: one-line summary, a short bullet list of changes (each with a `file:line` ref where it helps), and a verification note. Cut everything else unless I ask for it.
