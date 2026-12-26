# Repository Agent Guidelines (`AGENTS.md`)

## 1. Mission & Scope
- Deliver minimal, clean, reversible changes that directly solve the requested task.
- Prefer zero-dependency, local-first solutions when working in static web or single-file repositories.
- Do not refactor unrelated files, reformat untouched blocks, or invent unrequested features.

## 2. Security & Privacy (Hard Rules)
- Never commit API keys, tokens, passwords, personal emails, phone numbers, or `.env` files.
- Keep user data local (`localStorage` / client-side) unless a backend is explicitly requested and documented.
- Verify `git status` and staged diffs before finishing to ensure no sensitive or temporary files are included.

## 3. Architecture & Compatibility
- For single-file web apps (such as `index.html`):
  - Preserve existing `localStorage` keys and schema migrations (`gh_habits_pro_v2`, `gh_habits_theme`) unless a deliberate versioned migration is requested.
  - Keep CSS variables (`:root` and `[data-theme="dark"]`) consistent so both light and dark modes remain readable.
  - Maintain mobile responsiveness and keyboard usability (e.g., `Enter` to submit).

## 4. Verification & Testing
- Run static/syntax checks and manual browser verification (desktop + narrow mobile width, light + dark mode, reload persistence) before reporting completion.
- If a CLI or build step exists, report the exact commands executed and their outcomes.
- Never claim tests passed if they were not run.

## 5. Documentation & Repo Hygiene
- Update `README.md` whenever features, setup steps, GitHub Pages paths, or CLI flags change.
- Keep `LICENSE` (MIT) intact and ensure `Topics` stay accurate.
- Ask for confirmation before deleting files, renaming public entrypoints, or changing repository visibility.

## 6. Definition of Done
- [ ] Changes match the prompt with minimal diff.
- [ ] No secrets, debug leftovers, or broken links remain.
- [ ] `README.md` and `AGENTS.md` reflect the current repository state.
- [ ] Clear summary provided with remaining risks or follow-ups.
