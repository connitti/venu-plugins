---
name: land-with-venu
description: Use when changing code in a repo whose main is managed by Venu (AGENTS.md or CLAUDE.md has a "Landing code with Venu" section, or the person asks to land through Venu). Covers getting a copy of main, saving a change and landing it with the venu MCP tools instead of git push.
---

# Landing code with Venu

Main in a Venu repo changes only through Venu: a change lands after its tests pass, so main stays green.
Never `git push` to main.

1. **Get your copy.** Call `venu_checkout` with the repo (from `venu_repos`) and a short `name` for
   yourself. Keep the `change_id` it returns: every later call needs it.
2. **Start from what's on main.** If your local files may differ from main, read the ones you will edit
   with `venu_read_file` (pass the `change_id`) and work from that content.
3. **Edit and test locally** as usual.
4. **Save.** Call `venu_save` with the `change_id`, a `message` saying what changed and why, and every
   file you changed: `{ "path", "content" }` for text, `content_base64` for binary, `{ "path", "delete": true }`
   to delete. Paths are relative to the repo root. Pass an `idempotency_key` (any unique string) so a
   retry after a timeout can't save twice. Venu starts the repo's tests.
5. **Land.** Call `venu_land` with the `change_id`. Act on `outcome`:
   - `landed`: done; report the `seq`.
   - `pending`: tests are still running. Call `venu_land` again; it is safe to repeat.
   - `rejected`: follow the `fix-a-rejected-land` skill.
   - `blocked`: stop and ask a person (for example, the change edits `.venu/targets.json` and needs a review).

If a tool says Venu is unreachable or had an internal error, retry once after a minute, then stop and
ask a person. Don't work around Venu with git.
