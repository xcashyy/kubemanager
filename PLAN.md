# kubeloom — Plan

> **kubeloom** *(noun)*: a terminal UI that weaves kubeconfigs together and cleanly unpicks them again.
> Binary name: `kubeloom`. Short alias: `kl`. The name is free on npm.

## 1. Problem

The usual workflow is to merge every new cluster into `~/.kube/config`. Merging is easy enough
(`KUBECONFIG=a:b kubectl config view --flatten`). Removing a cluster cleanly is not:
`kubectl config delete-context` leaves the matching `clusters[]` and `users[]` entries behind,
and nothing manages the separate kubeconfig files across the system. kubeloom does both jobs,
and switching contexts, from one TUI.

## 2. Goals and scope

| # | Feature | Notes |
|---|---------|-------|
| F1 | Every cluster is visible as soon as the app starts | Reads the main config plus all known dedicated configs |
| F2 | Delete a cluster fully | Removes the context, its cluster and its user (reference-counted), and fixes `current-context` |
| F3 | Paste a new config | Choose **merge into main** or **save as a new dedicated file** |
| F4 | Activate a cluster (switch context) | Sets `current-context` in the file that owns the context |
| F5 | "Make this the global default" checkbox | Shown when the target lives in a dedicated file. Points the global `KUBECONFIG` at that file |

**Not in v1:** editing cluster fields, cloud-provider imports (`aws eks update-kubeconfig` and similar),
namespace switching, and connectivity checks (listed as stretch goals in section 11).

## 3. Tech stack

| Concern | Choice | Why |
|---|---|---|
| Language | TypeScript (strict) | Requirement |
| TUI | **OpenTUI**: `@opentui/core` + `@opentui/solid` | The library opencode's TUI is built on. It is a TypeScript API over a native Zig core, with a SolidJS reconciler |
| UI reactivity | `solid-js` | Required by the `@opentui/solid` renderer; this is the same pairing opencode uses |
| Runtime | **Bun** (≥ 1.3.14) | OpenTUI needs Bun ≥ 1.3.14 or Node ≥ 26.4. Bun also gives `bun test` and `bun build --compile` |
| YAML | `yaml` (eemeli) | Its `Document` API keeps comments, key order and formatting when a file is round-tripped |
| Validation | `zod` | Schema for pasted and loaded kubeconfigs, with clear error messages |
| CLI args | `citty` or a hand-rolled parser | A thin non-interactive layer (section 8) |
| Tests | `bun test` | Unit, golden-file and TUI snapshot tests |

Project setup that OpenTUI + Solid needs:

```toml
# bunfig.toml
preload = ["@opentui/solid/preload"]
```
```jsonc
// tsconfig.json (excerpt)
{ "compilerOptions": { "jsx": "preserve", "jsxImportSource": "@opentui/solid", "strict": true } }
```

## 4. Core concepts and data model

### 4.1 Where kubeconfigs come from

- **Main config**: `~/.kube/config`. The path can be overridden in kubeloom's settings.
- **Dedicated configs**: every file in the managed directory `~/.kube/configs/*.yaml`, plus any
  extra paths found in `$KUBECONFIG` or in configured scan globs.
- **Global default**: the file that `KUBECONFIG` currently points to through kubeloom's shell
  integration (section 6). If nothing is set, the global default is the main config.

### 4.2 Types (`src/core/model.ts`)

```ts
type NamedCluster = { name: string; cluster: { server: string; "certificate-authority-data"?: string; /* … */ } }
type NamedUser    = { name: string; user: Record<string, unknown> }   // token, client certs, exec, auth-provider…
type NamedContext = { name: string; context: { cluster: string; user: string; namespace?: string } }

interface KubeconfigFile {
  path: string
  kind: "main" | "dedicated"
  doc: YAML.Document          // source of truth, so comments survive a rewrite
  mtimeMs: number             // used to detect outside edits before writing
}

interface ClusterEntry {      // one row in the UI = one context
  contextName: string
  clusterName: string
  userName: string
  namespace?: string
  server: string
  file: KubeconfigFile
  isCurrentInFile: boolean    // current-context of its own file
  isGloballyActive: boolean   // current-context of the global default file
  sharedCluster: boolean      // another context also uses this cluster
  sharedUser: boolean         // another context also uses this user
}
```

The UI lists **contexts**, because a context is what a user thinks of as "a cluster". The cluster
and user objects behind each one are shown in the detail pane.

## 5. Feature design

### F1 — Cluster list on startup
1. Load every source in parallel. Parse with `yaml.parseDocument`, then validate with zod.
2. Files that fail to parse are not fatal. They appear in a "⚠ problems" section with the error.
3. Flatten all files into `ClusterEntry[]` and sort: global active first, then main config, then
   dedicated files alphabetically.
4. Watch the source files (`fs.watch`) so the list stays current while the app is open.

### F2 — Full delete
Inside the file that owns the context:
1. Remove `contexts[name]`.
2. Remove `clusters[ctx.cluster]` **only if** no other context *in the same file* still uses it.
   The same rule applies to `users[ctx.user]`.
3. If `current-context` was the deleted context, set it to `""` and offer to pick a new one.
4. If a dedicated file now has no contexts left, offer to delete the file. If that file was the
   global default, reset the global default to the main config.
5. The confirmation modal shows exactly what goes:
   ```
   Delete context "prod-eu"?
     ✗ context  prod-eu
     ✗ cluster  prod-eu-cluster
     • user     admin@corp     (kept: also used by "staging-eu")
   [ ] Also delete file ~/.kube/configs/prod-eu.yaml (now empty)
                                    [Cancel]  [Delete]
   ```
6. The backup taken before the write (section 7) makes the delete undoable with `u` (single-level undo).

### F3 — Paste a new config
**Paste:** the Add view has an OpenTUI `<textarea>` that receives bracketed paste. `Ctrl+V`
can also read the system clipboard (`pbpaste`, `wl-paste`, `xclip`) as a fallback.

**Parse and preview:** the pasted text is validated live. The view lists the contexts, clusters
and users that were found, with a ✓ or ✗ status.

**Name conflict check** against the merge target:
- A name that exists with an *identical* body is skipped silently (a no-op).
- A name that exists with a *different* body needs a decision per item: **Rename** (auto-suggests
  `name-2`, editable), **Overwrite**, or **Skip**. A renamed cluster or user also gets its
  references rewritten inside the pasted contexts.
- Context names are the most common clash, because so many tools emit `default` or `kubernetes-admin@kubernetes`.
  The user can rename any context before the import, even when nothing clashes.

**Destination**, chosen with a radio group:
- `( ) Merge into main config (~/.kube/config)`
- `( ) Save as new file  ~/.kube/configs/[ <name>.yaml ]`. The name is prefilled from the first context.

**Options:**
- `[x] Embed referenced cert/key files (flatten)`. Relative `certificate-authority` paths in a
  pasted config would break, so they are made inline or absolute.
- `[ ] Switch to this cluster after import`.

**Write:** follows the safe-write pipeline (section 7). The merge appends to the arrays of the
target `Document` so existing comments and ordering stay as they are.

### F4 + F5 — Switch context, with the global-default checkbox
- **The context is in the main config:** set `current-context` in the main config. If the global
  default is a dedicated file, the modal offers `[x] Reset global default to main config` (on by default).
- **The context is in a dedicated file:** a modal opens:
  ```
  Switch to "lab-k3s"  (~/.kube/configs/lab.yaml)
  [x] Make this file the global default KUBECONFIG
      (otherwise only `kubeloom exec`/this shell sees it)
                                    [Cancel]  [Switch]
  ```
  - `current-context` is set inside `lab.yaml`.
  - If the box is ticked, `KUBECONFIG` is persisted to that file (section 6).
  - If the box is not ticked and the shell integration is installed, only the *current shell*
    switches. The wrapper `eval`s the output. Otherwise kubeloom prints the `export` line to copy.
- The header always shows: `global: ~/.kube/configs/lab.yaml ▸ lab-k3s`.

## 6. Changing the global KUBECONFIG

A child process cannot change its parent shell's environment, so "globally" means two layers:

1. **Persistent state:** `~/.config/kubeloom/env` (sh/bash/zsh) and `env.fish` hold a single
   managed line, `export KUBECONFIG="…"`. An empty file means "use kubectl's default".
2. **Shell integration**, installed once with `kubeloom init <bash|zsh|fish>`. It adds one line
   to the user's rc file, inside a marked block:
   ```sh
   # >>> kubeloom >>>
   eval "$(kubeloom shell-init zsh)"
   # <<< kubeloom <<<
   ```
   `shell-init` outputs:
   - a source of the env file, so new shells pick up the default;
   - a `precmd` / `PROMPT_COMMAND` / fish `fish_prompt` hook that re-sources the file when its
     mtime changes. **Shells that are already open follow the switch at their next prompt;**
   - a `kl` wrapper function that runs the TUI and then `eval`s the temp file of one-shell exports.

Without the integration, kubeloom still writes the env file and tells the user to add the line.
It never edits rc files silently.

## 7. Safety: no kubeconfig is ever lost

- **Atomic writes:** write to `<file>.kubeloom.tmp` (mode `0600`), `fsync`, then `rename`.
- **Backups:** before any change, copy the file to
  `~/.local/state/kubeloom/backups/<basename>.<timestamp>.yaml` and keep the last 20 per file.
  `kubeloom restore` lists the backups and restores one.
- **Concurrency:** compare `mtimeMs` before writing. If another tool changed the file, reload it,
  re-apply the operation, and show a toast. An advisory lock file guards against two kubeloom instances.
- **Permissions:** existing file modes are kept. New files are created with `0600`.
- **Format fidelity:** edits go through the `yaml` `Document` API (no full re-dump), so comments,
  key order and any unknown fields such as `extensions` or `preferences` survive.

## 8. UI layout and keybindings

```
┌ kubeloom ─────────────────────────────── global: ~/.kube/config ▸ prod-eu ┐
│ / filter…                                                                │
├──────────────────────────────────────────────┬───────────────────────────┤
│ ● prod-eu        prod-eu-cluster   main      │ Context  prod-eu          │
│   staging-eu     staging-cluster   main      │ Cluster  prod-eu-cluster  │
│   lab-k3s        lab               lab.yaml  │ Server   https://1.2.3.4  │
│   kind-dev       kind-dev          kind.yaml │ User     admin@corp       │
│ ⚠ broken.yaml    parse error line 12         │ NS       default          │
│                                              │ File     ~/.kube/config   │
├──────────────────────────────────────────────┴───────────────────────────┤
│ ↵ switch  a add/paste  d delete  / filter  u undo  ? help  q quit        │
└──────────────────────────────────────────────────────────────────────────┘
```

| Key | Action |
|---|---|
| `↑/↓`, `j/k` | Move the selection |
| `Enter` | Switch context (F4/F5) |
| `a` or `p` | Add / paste a config (F3) |
| `d`, `Del` | Delete (F2) |
| `/` | Fuzzy filter by context, cluster, server or file |
| `u` | Undo the last write (restores from its backup) |
| `?` | Help overlay |
| `q`, `Ctrl+C` | Quit |

The components are built from OpenTUI primitives (`<box>`, `<text>`, `<input>`, `<textarea>`,
`<select>`, `<scrollbox>`) in Solid JSX. Modals sit in a top-level `<box position="absolute">`
layer. Application state lives in a Solid store. The views do not touch the filesystem directly:
they call core services.

### Non-interactive CLI, for scripting and tests
```
kubeloom                       # TUI
kubeloom ls [--json]
kubeloom use <ctx> [--global]
kubeloom rm <ctx> [--yes] [--delete-empty-file]
kubeloom import [-f file|-] [--into main|new:<name>] [--on-conflict rename|overwrite|skip]
kubeloom init <shell> | shell-init <shell> | restore
```

## 9. Project structure

```
kubeloom/
├─ package.json  bunfig.toml  tsconfig.json
├─ src/
│  ├─ index.ts                # entry: parse argv → CLI command or render TUI
│  ├─ core/                   # pure logic, no UI, fully unit-tested
│  │  ├─ model.ts  schema.ts  # types + zod schemas
│  │  ├─ discover.ts          # find main/dedicated/env files
│  │  ├─ load.ts              # parse → KubeconfigFile, problems
│  │  ├─ merge.ts             # conflict detection, rename/rewire, append
│  │  ├─ remove.ts            # ref-counted delete
│  │  ├─ switch.ts            # current-context + global default
│  │  ├─ flatten.ts           # embed cert/key files
│  │  └─ io.ts                # atomic write, backups, lock, mtime check
│  ├─ shell/                  # env file, init snippets per shell
│  ├─ cli/                    # non-interactive commands
│  └─ tui/
│     ├─ app.tsx  store.ts  keymap.ts  theme.ts
│     ├─ views/ClusterList.tsx  DetailPane.tsx  Header.tsx  Footer.tsx
│     └─ modals/DeleteModal.tsx  ImportModal.tsx  SwitchModal.tsx  Help.tsx
└─ test/
   ├─ fixtures/*.yaml         # kind, k3s, EKS(exec), GKE, shared users, comments…
   └─ core/*.test.ts  tui/*.test.tsx
```

## 10. Milestones

1. **Core (no UI):** discover, load, schema, the remove/merge/switch logic, and safe I/O.
   Golden tests compare `merge` output with `kubectl config view --flatten` semantics.
2. **CLI:** `ls`, `use`, `rm` and `import`. This makes the core usable and testable end to end.
3. **TUI shell:** layout, list, detail pane, filter and keymap (F1).
4. **TUI flows:** delete modal (F2), import flow with conflict resolution (F3), switch modal (F4).
5. **Global default:** env file, `init` / `shell-init` for bash, zsh and fish, the `kl` wrapper (F5).
6. **Polish and release:** undo/restore, file watching, theming, `bun build --compile` binaries for
   linux/darwin × x64/arm64, the npm package, and a Homebrew tap.

## 11. Stretch goals
- Show reachability and server version per cluster (`GET /version` with a short timeout).
- Rename context, set the default namespace, and move a context between files (main ⇄ dedicated).
- "Split main config": explode `~/.kube/config` into one file per cluster.
- Import directly from a file path or a `scp`/`ssh` source, such as `/etc/rancher/k3s/k3s.yaml`.

## 12. Risks and open questions
- **OpenTUI maturity:** it is pre-1.0 (0.9.x) and the API may change. Pin exact versions and keep
  all UI code inside `src/tui` so the core stays independent of it.
- **Runtime requirement:** the npm package needs Bun (or Node ≥ 26.4). The compiled binaries
  remove that requirement for end users.
- **Multi-file `KUBECONFIG` chains:** if a user already has `KUBECONFIG=a:b:c`, kubectl takes
  `current-context` from the first file that sets it. v1 shows these files as dedicated sources
  and warns when the chain shadows a switch. Should kubeloom ever *write* chains, or always point
  at one file?
- **Secrets on screen:** tokens and keys are never rendered. The detail pane shows `••••` and only the auth type (token, cert, exec).
