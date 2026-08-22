# CLAUDE.md

Guidance for Claude Code (claude.ai/code) and other AI assistants working in this repository.

## What this repository is

`dev` (https://github.com/tsubasakato6-gif/dev) is a **minimal Node.js scaffold** — a
freshly initialized project that has not yet grown an application. As of the current
`main` (single commit `834c647`, "first commit") the entire tree is:

```
.
├── index.js       # entry point — currently just `console.log("Hello Node!")`
├── package.json   # npm manifest, CommonJS, no dependencies
└── test.txt       # scratch file containing the word "test"
```

There is no `src/`, no build step, no framework, no dependency tree, no `node_modules/`,
no lockfile, no CI configuration, and no linter or formatter config.

**Do not describe or reason about this repo as if it had more structure than the above.**
If a task implies architecture that does not exist yet, create it deliberately and say so,
rather than assuming it is already there.

## Toolchain

- **Runtime:** Node.js (verified working with v22.x; no `engines` field is pinned in
  `package.json`, so no version is enforced).
- **Package manager:** npm (v10.x available). No lockfile is committed yet — the first
  `npm install` that adds a real dependency will create `package-lock.json`, which
  **should be committed**.
- **Module system:** CommonJS. `package.json` sets `"type": "commonjs"`, so use
  `require()` / `module.exports` in `.js` files. If ESM is wanted, that is a deliberate
  change to `"type": "module"` (and it will break any existing `require()` calls) — make
  it explicitly, not as a side effect of some other task.

## Common commands

```bash
node index.js     # run the entry point
npm test          # currently a placeholder: prints an error and exits 1
```

`npm test` is the default npm scaffold stub:

```json
"test": "echo \"Error: no test specified\" && exit 1"
```

**A failing `npm test` here means "no tests exist", not "the tests are broken."** Do not
report it as a regression. When real tests are added, replace this script with the actual
runner (e.g. `node --test` for Node's built-in test runner, which needs no dependencies).

## Repository structure conventions

Because the project is still a scaffold, most conventions are yet to be established.
Follow these when adding to it:

- **Entry point** stays `index.js` unless `package.json`'s `"main"` is updated to match.
- **New source files** go in the repository root while the project is this small. Only
  introduce a `src/` layout when there is enough code to justify it, and move `index.js`
  and the `"main"` field together if you do.
- **Style:** match the existing file — double-quoted strings, no semicolon-heavy style
  imposed on top of what is there. There is no ESLint or Prettier config, so there is no
  automated formatter to defer to; keep diffs minimal and consistent with surrounding code.
- **Dependencies:** the project currently has zero. Prefer Node's standard library and
  built-in tooling (`node:test`, `node:assert`, `node --watch`) over adding packages.
  Adding a dependency is a meaningful change to this repo's character — do it only when
  the task calls for it, and commit the resulting `package-lock.json`.
- **`test.txt`** is a leftover scratch file with no role in the build or tests. Nothing
  reads it. Leave it alone unless asked to clean it up.

## Git workflow

- **Default branch:** `main`.
- **Do not commit directly to `main`.** Work on a feature branch and push it:

  ```bash
  git checkout -b <branch-name>
  # ... make changes ...
  git add -A && git commit -m "<clear, descriptive message>"
  git push -u origin <branch-name>
  ```

- When a Claude Code session designates a specific branch (e.g. via the session's task
  configuration), develop and push **only** to that branch.
- **Commit messages:** short imperative subject line describing the change. The existing
  history is a single `first commit`; there is no enforced convention such as Conventional
  Commits, so plain descriptive subjects are fine.
- **Pull requests:** only open one when explicitly asked. There is no PR template in this
  repository, so write the body normally: what changed and why.
- Never include model identifiers or assistant version strings in commit messages, PR
  text, or code comments.

## Verification before you push

There is no CI in this repository, so nothing will catch a mistake after the fact. Before
pushing, at minimum:

1. Run the code you touched — `node index.js` (or the relevant file) must execute cleanly.
2. Run `npm test` **if** a real test script has been added by then; ignore the placeholder
   failure otherwise.
3. Re-read your own diff. `git status` should show no stray scratch files, no
   `node_modules/`, and no editor artifacts.

If you add dependencies, note that there is no `.gitignore` yet — **create one containing
at least `node_modules/` before running `npm install`**, or the install will flood
`git status` with thousands of untracked files.

## Notes for future updates to this file

This document is accurate for the scaffold state described above. When the project gains
real structure — a framework, a test suite, CI, a build step, a `src/` tree — update the
"What this repository is", "Common commands", and "Verification" sections to match, and
delete the scaffold caveats that no longer apply. Keep it descriptive of what exists, not
aspirational.
