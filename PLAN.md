# kubeloom — Plan

> **kubeloom** *(noun)*: a terminal UI that weaves kubeconfigs together and cleanly unpicks them again.
> Binary name: `kubeloom`. Short alias: `kl`. The name is free on npm.

## 1. Problem

The usual workflow is to merge every new cluster into `~/.kube/config`. Merging is easy enough
(`KUBECONFIG=a:b kubectl config view --flatten`). Removing a cluster cleanly is not:
`kubectl config delete-context` leaves the matching `clusters[]` and `users[]` entries behind,
and nothing manages the separate kubeconfig files across the system. kubeloom does both jobs,
and switching contexts, from one TUI.

### The core idea: a kubeconfig chain
`KUBECONFIG` can hold a list of files (`:`-separated, `;` on Windows). kubectl, and every tool
built on the standard Kubernetes client, merges that list in memory. kubeloom sets it **once**
to a chain made of the main config plus every dedicated file:

```
KUBECONFIG=~/.kube/config:~/.kube/configs/lab.yaml:~/.kube/configs/kind.yaml
```

The consequences:
- Every cluster is always reachable, whether it was merged into the main config or kept in its own file.
  "Merge or separate file" becomes a pure storage choice.
- `current-context` always lives in `~/.kube/config`, the first file in the chain, because kubectl
  reads it from the first file that sets it. Switching context therefore always means editing that one field.
- The chain changes only when a dedicated file is added or removed, never on a context switch.

## 2. Goals and scope

| # | Feature | Notes |
|---|---------|-------|
| F1 | Every cluster is visible as soon as the app starts | Reads the main config plus all known dedicated configs |
| F2 | Delete a cluster fully | Removes the context, its cluster and its user (reference-counted), and fixes `current-context` |
| F3 | Paste a new config | Choose **merge into main** or **save as a new dedicated file**, which is added to the chain |
| F4 | Activate a cluster (switch context) | Always sets `current-context` in the main config. This works for every cluster in the chain |
| F5 | Global availability | Replaces the earlier "make this the global default" checkbox. The chain makes every cluster available in every shell, so nothing has to be repointed on a switch |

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
- **Dedicated configs**: every file in the managed directory `~/.kube/configs/*.yaml`, plus extra
  paths the user adopts into the chain. On first run, kubeloom offers to adopt paths it finds in an
  existing `$KUBECONFIG`.
- **The chain**: main config first, then the dedicated files in a stable order (alphabetical, then
  adopted paths). It is stored in `~/.config/kubeloom/config.json` and exported through the env
  file (section 6).

### 4.2 Chain invariants
These are checked on every load and enforced on every write:
1. **The main config comes first** and is the only file that sets `current-context`. If a
   dedicated file sets one, kubeloom shows a warning and offers to remove it. This matters
   because kubectl falls back to the next file's `current-context` when the main config's is empty.
2. **Context, cluster and user names are unique across the whole chain.** kubectl silently uses
   the first definition of a duplicated name, so a clash would hide a cluster. Existing clashes
   show as warnings with a "rename" fix.
3. **Every file in the chain exists.** Missing files are reported and can be removed from the chain.

### 4.3 Types (`src/core/model.ts`)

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
  isActive: boolean           // equals current-context of the main config
  sharedCluster: boolean      // another context also uses this cluster
  sharedUser: boolean         // another context also uses this user
}
```

The UI lists **contexts**, because a context is what a user thinks of as "a cluster". The cluster
and user objects behind each one are shown in the detail pane.

## 5. Feature design

### F1 — Cluster list on startup
1. Load every source in parallel. Parse with `yaml.parseDocument`, then validate with zod.
2. Files that fail to parse are not fatal. They appear in a "⚠ problems" section with the error,
   next to any broken chain invariants (section 4.2).
3. Flatten all files into `ClusterEntry[]` and sort: active context first, then main config, then
   dedicated files in chain order.
4. Watch the source files (`fs.watch`) so the list stays current while the app is open.

### F2 — Full delete
Inside the file that owns the context:
1. Remove `contexts[name]`.
2. Remove `clusters[ctx.cluster]` **only if** no other context *in the same file* still uses it.
   The same rule applies to `users[ctx.user]`.
   Names are unique across the chain (section 4.2), so checking within the file is enough.
3. If the main config's `current-context` was the deleted context, set it to `""` and offer to
   pick a new one. This applies even when the context lived in a dedicated file.
4. If a dedicated file now has no contexts left, offer to delete it. Deleting it also removes it
   from the chain and rewrites the env file.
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

**Name conflict check** against **every file in the chain**, whichever destination is chosen,
because a duplicate name anywhere would hide one of the two entries:
- A name that exists with an *identical* body is skipped silently (a no-op).
- A name that exists with a *different* body needs a decision per item: **Rename** (auto-suggests
  `name-2`, editable), **Overwrite**, or **Skip**. A renamed cluster or user also gets its
  references rewritten inside the pasted contexts.
- Context names are the most common clash, because so many tools emit `default` or `kubernetes-admin@kubernetes`.
  The user can rename any context before the import, even when nothing clashes.

**Destination**, chosen with a radio group:
- `( ) Merge into main config (~/.kube/config)`
- `( ) Save as new file  ~/.kube/configs/[ <name>.yaml ]`. The name is prefilled from the first
  context. The pasted `current-context` is removed and the file is appended to the chain.

**Options:**
- `[x] Embed referenced cert/key files (flatten)`. Relative `certificate-authority` paths in a
  pasted config would break, so they are made inline or absolute.
- `[ ] Switch to this cluster after import`.

**Write:** follows the safe-write pipeline (section 7). The merge appends to the arrays of the
target `Document` so existing comments and ordering stay as they are. A new file is written
first, then the chain and env file are updated.

### F4 — Switch context
- `Enter` on any row sets `current-context` in `~/.kube/config`. No modal is needed, and the result
  is the same as `kubectl config use-context <name>`.
- Every shell that uses the chain sees the switch immediately, because kubectl reads the main
  config on every call.
- The header shows the active context and the file it lives in: `active: lab-k3s (lab.yaml)`.

### F5 — Global availability through the chain
- The chain is written to the env file whenever a dedicated file is added, deleted or adopted
  (section 6). A context switch never touches it.
- Shells that are already open pick up a changed chain at their next prompt, through the shell hook.
- **Fallback for tools that read only one file:** `kubeloom exec <ctx> -- <cmd>` runs a command
  with `KUBECONFIG` set to a temporary single-file config, flattened for that context only. The
  TUI shortcut `x` copies that command for the selected row.

## 6. Exporting the chain as KUBECONFIG

kubectl's default is only `~/.kube/config`, so the chain has to be exported. A program cannot
change its parent shell's environment, so this works in two layers:

1. **Persistent state:** `~/.config/kubeloom/env` (sh/bash/zsh) and `env.fish` hold a single
   managed line, `export KUBECONFIG="<main>:<dedicated…>"`. The separator is `;` on Windows.
   If the chain holds only the main config, the line is still written, for consistency.
2. **Shell integration**, installed once with `kubeloom init <bash|zsh|fish>`. It adds one line
   to the user's rc file, inside a marked block:
   ```sh
   # >>> kubeloom >>>
   eval "$(kubeloom shell-init zsh)"
   # <<< kubeloom <<<
   ```
   `shell-init` outputs:
   - a source of the env file, so new shells get the chain;
   - a `precmd` / `PROMPT_COMMAND` / fish `fish_prompt` hook that re-sources the file when its
     mtime changes. **Shells that are already open pick up a new or removed file at their next prompt.**

   Context switches don't need the hook, because they only change `current-context` in the main config.

Without the integration, kubeloom still writes the env file and tells the user to add the line.
It never edits rc files silently. Until the integration is installed, the TUI shows a banner:
clusters in dedicated files exist but kubectl can't see them yet.

**Side effect, a useful one:** tools that add clusters themselves, such as
`aws eks update-kubeconfig`, `gcloud container clusters get-credentials` and `kind`, write to the
first file in `KUBECONFIG`. Those clusters land in the main config, where kubeloom shows them like any other.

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
┌ kubeloom ─────────────────────────── active: prod-eu (config) · chain: 3 ┐
│ / filter…                                                                │
├──────────────────────────────────────────────┬───────────────────────────┤
│ ● prod-eu        prod-eu-cluster   main      │ Context  prod-eu          │
│   staging-eu     staging-cluster   main      │ Cluster  prod-eu-cluster  │
│   lab-k3s        lab               lab.yaml  │ Server   https://1.2.3.4  │
│   kind-dev       kind-dev          kind.yaml │ User     admin@corp       │
│ ⚠ broken.yaml    parse error line 12         │ NS       default          │
│                                              │ File     ~/.kube/config   │
├──────────────────────────────────────────────┴───────────────────────────┤
│ ↵ switch  a add  d delete  x exec  / filter  u undo  ? help  q quit      │
└──────────────────────────────────────────────────────────────────────────┘
```

| Key | Action |
|---|---|
| `↑/↓`, `j/k` | Move the selection |
| `Enter` | Switch context (F4) |
| `a` or `p` | Add / paste a config (F3) |
| `d`, `Del` | Delete (F2) |
| `x` | Copy `kubeloom exec <ctx> --` for tools that read only one file (F5) |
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
kubeloom use <ctx>
kubeloom rm <ctx> [--yes] [--delete-empty-file]
kubeloom import [-f file|-] [--into main|new:<name>] [--on-conflict rename|overwrite|skip]
kubeloom exec <ctx> -- <cmd…>  # single-file KUBECONFIG for tools that read only one file
kubeloom chain [ls|adopt <path>|drop <path>|doctor]   # inspect, edit and check the chain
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
│  │  ├─ discover.ts          # find main/dedicated files, adopt from $KUBECONFIG
│  │  ├─ chain.ts             # chain order, invariants, doctor
│  │  ├─ exec.ts              # temporary single-context config for `exec`
│  │  ├─ load.ts              # parse → KubeconfigFile, problems
│  │  ├─ merge.ts             # conflict detection, rename/rewire, append
│  │  ├─ remove.ts            # ref-counted delete
│  │  ├─ switch.ts            # set current-context in the main config
│  │  ├─ flatten.ts           # embed cert/key files
│  │  └─ io.ts                # atomic write, backups, lock, mtime check
│  ├─ shell/                  # env file, init snippets per shell
│  ├─ cli/                    # non-interactive commands
│  └─ tui/
│     ├─ app.tsx  store.ts  keymap.ts  theme.ts
│     ├─ views/ClusterList.tsx  DetailPane.tsx  Header.tsx  Footer.tsx
│     └─ modals/DeleteModal.tsx  ImportModal.tsx  Help.tsx
└─ test/
   ├─ fixtures/*.yaml         # kind, k3s, EKS(exec), GKE, shared users, comments…
   └─ core/*.test.ts  tui/*.test.tsx
```

## 10. Milestones

1. **Core (no UI):** discover, load, schema, chain invariants, the remove/merge/switch logic, and
   safe I/O. Integration tests run real `kubectl` against a generated chain to confirm what it
   sees (`config get-contexts`, `use-context`, `view --flatten`).
2. **CLI:** `ls`, `use`, `rm`, `import` and `chain`. This makes the core usable and testable end to end.
3. **Chain export:** env file, `init` / `shell-init` for bash, zsh and fish, first-run adoption
   of an existing `$KUBECONFIG` (F5). This comes early because dedicated files are useless without it.
4. **TUI shell:** layout, list, detail pane, filter, keymap and the problems section (F1).
5. **TUI flows:** delete modal (F2), import flow with chain-wide conflict resolution (F3),
   switch on `Enter` (F4), and `exec` (F5).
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
- **Tools that read only one file:** kubectl, helm, k9s, Lens and the official client libraries
  merge `KUBECONFIG` lists. A few tools may read only the first entry, so they see only the main
  config. Mitigation: `kubeloom exec`, or keep clusters for such tools in the main config.
- **Outside tools breaking the invariants:** another tool may write a `current-context` into a
  dedicated file, or add a duplicate name. The file watcher and `kubeloom chain doctor` detect this and offer fixes.
- **Very long chains:** each kubectl call reads every file. That is negligible for dozens of files.
  `doctor` warns past about 100.
- **Secrets on screen:** tokens and keys are never rendered. The detail pane shows `••••` and only the auth type (token, cert, exec).
