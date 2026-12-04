# AGENTS.md — plugin-builder-pixi

Standalone out-of-tree plugin repo serving the `pixi` builder word
(`builder:pixi`). The plugin is a Go module at `candy/plugin-builder-pixi/`
(module path `github.com/opencharly/plugin-builder-pixi/candy/plugin-builder-pixi`);
the root `charly.yml` only declares `discover: candy` so the repo is a project
and its candy is scanned.

Canonical files:

- `candy/plugin-builder-pixi/charly.yml` — the `plugin-builder-pixi:` candy
  entity (`plugin:` block, `plan:` check).
- `candy/plugin-builder-pixi/plugin.go` — the builder provider
  (`Invoke(OpResolve)` → `kit.BuilderResolve`, `OpCollectContext`, `OpReverse`)
  and `NewProvider()`/`NewMeta()`.
- `candy/plugin-builder-pixi/schema/pixi.cue` — the self-contained
  `#PixiBuilderInput`.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-image:image` — box/builder configuration and the builder vocabulary.
- `/charly-internals:plugin` — the plugin authoring reference: the `plugin:`
  block, the `builder` provider class, the per-plugin CUE-schema contract.
- `/charly-internals:git-workflow` — before any git/PR action.

## Build / validate / test

- `go build ./...` in `candy/plugin-builder-pixi/` — compile the plugin module.
- `go test ./...` in `candy/plugin-builder-pixi/` — the plugin's Go tests.
- `charly box validate` at the repo root — the structural check (the candy +
  `plugin:` block, CUE schema).
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no**
  per-repo candy gate.
- The changed path is exercised by any box build composing a candy with a
  `pixi.toml`.

## Modify this repo

- Edit the `plugin-builder-pixi:` candy entity, the Go source, and
  `schema/pixi.cue` **together** — the schema is the single source for the
  builder's served declaration surface.
- The builder is selected by DETECTION (a candy's `pixi.toml`), never by an
  authored `external_builder:`.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge on
  PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
