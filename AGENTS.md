# Rules for coding agents working in this repository

This repository is a **railgrid add-on with a database**: an API of its own
(Kubernetes-style kinds) that workspaces of a railgrid organization bind,
served by this one Go binary, which keeps what does not fit an object in
Postgres. It was generated from the guestbook add-on of
`github.com/railgrid/railgrid` (v0.5.0, the scaffold's
`database` flavour) and is built on its SDK:
`github.com/railgrid/railgrid/pkg/addons/sdk/addon` and `.../sdk/database`.
Your job is usually to turn the example (the kind `Guestbook`, and its
entries, rows of the database) into the add-on the user wants, its pages in
the console (`portal/`) included.

## Working contract

1. **Finish the whole job in one turn.** Do not stop to ask "shall I
   continue?" or "do you want me to...?" between steps. Ask only when the
   user must decide something you cannot (the API group they own, what a kind
   means). Report once, at the end: what changed, the result of the checks.
2. **A rename is done when nothing of the old name is left and it builds.**
   After a rename, search for every old name (`grep` for `guestbook`,
   `Guestbook`, `entries`, `Entry`, `sign`, the old group) and fix each hit,
   then run the checks below. Never report a rename as done before that.
3. **Generated files are made by the generator, never by hand.** Never edit,
   write from memory, or delete `apis/*/zz_generated.deepcopy.go` or
   `crds/*.yaml` yourself. Change the Go types, then regenerate (see
   "Generate"). Do not delete a generated file to "fix" a build: a missing
   one breaks the build and the embedded CRDs. Migrations are not generated,
   and an applied one is frozen: see "The database".
4. **Checks.** After every change: generate, then `go build ./...`,
   `go vet ./...`, `go test ./...`, and for a change under `portal/`
   `make portal` (typecheck and build) and `make portal-test`. All must pass
   before you say you are done. If one fails, fix the cause and run them
   again. `go test` includes `TestTheAddonInstalls` (`main_test.go`): it
   fails when the Go API group, the CRDs' group, the verbs' resources and
   the plurals in `UI.ResourceRoutes` disagree, or a migration is misnamed,
   which `go build` does not see and which stops the running add-on. The
   tests of the database's statements run only where
   `RAILGRID_TEST_POSTGRES_URL` is set (CI, `make test-database`); elsewhere
   they are skipped, which is not a pass: try the change in the
   development add-on.
5. **Every failed edit is redone.** A file edit that was rejected (stale,
   text not found) changed nothing: read the file again and redo it, with
   `apps__write_file` when much of the file changes. Before reporting, check
   each file you meant to change really changed.
6. **Sandbox not ready?** If a command cannot run because the development
   sandbox is not ready (no runtime, not synced), say so once, wait, and try
   again. Do not work around it by writing generated files by hand or by
   skipping the checks.

## Layout

| Path | What it is |
|------|------------|
| `main.go` | The add-on as one `addon.Addon` value: name, API group and version, embedded CRDs, verbs, MCP tools, reconcilers, the database (`Dependencies`), catalog text. `addon.Main` turns it into the binary. |
| `apis/v1alpha1/doc.go` | Package doc and the `+groupName=` marker: the API group. |
| `apis/v1alpha1/groupversion_info.go` | `GroupName`, `Version`, and `addKnownTypes`, which registers every kind and its list. |
| `apis/v1alpha1/types_<kind>.go` | One file per kind: Go types with kubebuilder markers. |
| `apis/v1alpha1/zz_generated.deepcopy.go`, `crds/*.yaml` | Generated. The CRDs are embedded into the binary. |
| `migrations/NNNN_<name>.sql` | The database's schema, embedded and applied in order when the add-on starts. |
| `entries/` | Every SQL statement the add-on makes, as Go functions, with their tests. |
| `controllers/<kind>.go` | The reconcilers. `guestbook.go` deletes a book's rows before the book goes. |
| `tools.go` | The add-on's MCP tools. |
| `portal/src/addon.ts` | The pages' view of the API: `GROUP`, `VERSION`, the resource refs (plurals), the TypeScript types of the kind and of the rows, `BUILD_NAME`, `elementTag`. |
| `portal/src/api.ts` | Every request the pages make (the kind through the kube client, the rows through the verbs), through `ctx.fetch`. |
| `portal/src/routes.ts` | Which page a path below the add-on's page is. |
| `portal/src/App.vue`, `portal/src/views/*.vue` | The pages. |
| `portal/src/main.ts`, `element.ts`, `context.ts` | The custom element and the console's context. Rarely changed. |
| `portal/src/portalkit/`, `portal/src/addons/`, `portal/src/lib/` | **Vendored** from railgrid's console. Never edit (see "Pages"). |
| `portal/dist/` | Build output, embedded into the binary. Only `.gitkeep` is source. |

Never write kcp `APIResourceSchema`s, `APIExport`s or other manifests: the
binary installs the API from `crds/` every time it starts, and the pages'
`ui` resource with it.

## What goes where: kinds or the database

- **A kind** (kcp is its system of record) for the desired state and the
  status of whatever users manage: watched, authorized by RBAC, listed in
  the console and visible to the assistant. A guestbook is a kind.
- **The database** for what does not fit an object: history and events,
  collections too large or too queried to be objects (one object per
  signature would not do), data derived from objects. A signature is a row.
- Never desired state in the database alone, never a copy of a kind's spec
  or status in a table that another part reads instead of the object, never
  state in process memory or local files.

## Generate

- **On a workstation or in CI** (the files may be written): `make generate`.
- **In a project sandbox** (`apps__exec_development`): commands there must never
  write project files. The sandbox's files are the project's working copy;
  a command that writes or deletes one makes the sandbox refuse every further
  command. So never run `make generate`, `go mod tidy`, `gofmt -w` or any
  other writing command there. Instead:
  1. `apps__exec_development` with `argv: ["make", "generated"]`. It writes nothing and prints each
     generated file that must change as `=== FILE <path>` followed by its
     whole content, `=== DELETE <path>` for one that must go, and `=== END`.
  2. Write each `=== FILE` with the file tools, content exactly as printed,
     byte for byte (create the file, or replace it whole); delete each
     `=== DELETE`. Do not rewrap, reformat or shorten anything.
  3. Run `make generated` again: it must print only `=== END`. If it prints
     a file again, your copy differs: write it again.
  The first run installs `controller-gen` into `bin/` (not source) and can
  take a few minutes; pass `timeoutSeconds` up to 600.
- Dependencies: never `go mod tidy` in the sandbox. `go mod tidy -diff`
  prints the change to `go.mod`/`go.sum` without writing it; apply it with
  the file tools.
- Formatting: `gofmt -l .` lists badly formatted files; fix them by hand.
- The pages: `make portal` and `make portal-test` may run in the sandbox.
  They write only `portal/node_modules` and `portal/dist/main.js`, which are
  build output, never synced: never create, write or delete anything under
  `portal/dist` or `portal/node_modules` with the file tools.

## Turn Guestbook into your kind (in this order)

Example: kind `Notebook` (plural `notebooks`) whose rows are `notes`, in
group `notebooks.example.com`, add-on name `notebooks`. Use the user's
names.

1. **API group.** `apis/v1alpha1/groupversion_info.go`: `GroupName =
   "notebooks.example.com"`. `apis/v1alpha1/doc.go`: the comment and
   `+groupName=notebooks.example.com`. Both, the same value. Never ship
   `guestbook.railgrid.ai`, and never any `*.railgrid.ai` group.
2. **Types.** Move `apis/v1alpha1/types_guestbook.go` to
   `types_notebook.go` (`move_file`), rename `Guestbook`, `GuestbookList`,
   `GuestbookSpec`, `GuestbookStatus`, write the fields. Keep the markers
   (`object:root`, `subresource:status`), `ObservedGeneration` and
   `Conditions`, and name the plural yourself:
   `+kubebuilder:resource:path=notebooks,scope=Cluster`.
3. **Registration.** `addKnownTypes`: `&Notebook{}, &NotebookList{}`.
4. **Generate.** `crds/guestbook.railgrid.ai_guestbooks.yaml` becomes a
   `=== DELETE`, the new CRD a `=== FILE`.
5. **Schema.** The project has not run anywhere that matters yet, so
   rewrite `migrations/0001_create_entries.sql` as
   `0001_create_notes.sql` (once it has run in production, add a migration
   instead: "The database"). Keep the `workspace` column first and in the
   primary key, and the owning object's uid column.
6. **Statements.** Move `entries/` to `notes/` (package `notes`): one Go
   function per statement, every one through a `database.Workspace`, and its
   test in `notes_test.go`.
7. **Reconciler.** `controllers/guestbook.go` to `controllers/notebook.go`:
   rename, keep the finalizer pattern (rename `Finalizer` to
   `notebooks.example.com/notes`), and its delete of the object's rows.
8. **main.go.** `Name`, `Spec.Description`, `Spec.Logo` (`addon.SVGLogo(...)`), the resource variable, the verbs
   (`sign`, `entries` and their handlers), `Controllers`, the package
   comment, the import alias `guestbookv1alpha1`.
9. **tools.go.** The tools, their descriptions and schemas,
   `guestbookSummary`, and `may`'s resource.
10. **Pages** (see "Pages"): `addon.ts` (`GROUP`, `VERSION`, `guestbooks`,
    the `Guestbook` and `Entry` types and helpers, `BUILD_NAME`), the views
    `Guestbook*.vue`, `App.vue`, `api.ts` (`guestbooksAPI`, `sign`,
    `entries`), `routes.ts`, `UI.Pages` and `UI.ResourceRoutes` in
    `main.go`, `package.json`'s `name`, and `package-lock.json`'s `name`
    (both top-level and `packages[""].name`).
11. **Search** for `guestbook`, `Guestbook`, `entries`, `entry`, `sign`,
    `quickstart`: no hit may remain outside `AGENTS.md` and the vendored
    `portal/src/portalkit`, `portal/src/addons`, `portal/src/lib`.
12. **Checks** (contract 4). Then report.

## Add a kind

1. `apis/v1alpha1/types_<kind>.go`, as in step 2 above. Avoid `float64` /
   `float32` fields: `controller-gen` rejects floats in CRD schemas by
   default. Prefer scaled integers (e.g. cents or basis points as `int64`) or
   `resource.Quantity`; if a float is genuinely required, pass
   `crd:allowDangerousTypes=true` to `controller-gen crd` in the `Makefile`.
2. Write its list, `WidgetList`, shaped like the list already in `apis/`,
   and register both in `addKnownTypes`.
3. Generate. Every file in `crds/` is installed; nothing else is needed.

## The database

The add-on's database is Postgres, at `RAILGRID_ADDON_DATABASE_URL`. `main`
makes it with `database.New(database.Options{Migrations: migrations.Files()})`
and hands it to `definition`, which lists it in `Dependencies`: the add-on
starts it when it serves, applies the migrations, and is not ready, saying
why, until it has (also when the variable is unset). Statements made before
that fail with `database.ErrNotReady`.

**Every row belongs to a workspace.** One add-on serves every workspace that
bound it from one database. Every table has a `workspace text NOT NULL`
column, first in its primary key and its indexes, and is reached through
the workspace the call or reconcile is for:

```go
ws := db.Workspace(call.Cluster)            // a verb, an endpoint, a tool
ws := db.Workspace(string(req.ClusterName)) // a reconciler
rows, err := ws.Query(ctx, `SELECT id, body FROM notes WHERE workspace = $1 AND notebook_uid = $2`, uid)
```

`$1` is always the workspace, filled in for you; your arguments are `$2` on.
A statement without `$1` is refused before it is sent. Below that, the SDK
gives every table with a `workspace` column a row-level security policy, so
a statement sees its workspace's rows only (Postgres does not apply it to a
superuser: the add-on logs that, and then the queries alone keep workspaces
apart). Never take a workspace from a request body, a query string or a
header: only from `call.Cluster` or `req.ClusterName`.

- `ws.Exec`, `ws.Query` (close the rows), `ws.QueryRow(...).Scan`: one
  transaction each. `ws.Tx(ctx, func(tx *database.Tx) error {...})` runs
  several in one; an error rolls it back.
- **Add a migration:** a new file `migrations/<next number>_<what>.sql`,
  such as `0002_add_notes_pinned.sql`. They run in number order, once each,
  in one transaction, under a lock (replicas and restarts are safe). **Never
  edit, rename or delete a migration that may have run** (the development
  add-on runs them on every restart): the add-on refuses to start when an
  applied one changed. Undo a mistake with a new migration. A migration
  that moves data sees every workspace's rows. No `CREATE INDEX
  CONCURRENTLY` (it cannot run in a transaction).
- **Rows go with their object.** Key rows by the owning object's uid, and
  have the reconciler hold a finalizer on it and delete its rows before it
  lets go (see `controllers/guestbook.go`). kcp deletes every object of a
  workspace that unbinds the add-on or is deleted, and waits for
  finalizers, so rows owned by an object never outlive it. Rows owned by no
  object are never cleaned up: do not make any.
- Errors of the database are the add-on's to log, not the caller's to
  read: answer 503 `DatabaseUnavailable` (see `databaseFailed` in
  `main.go`), and never put SQL or a URL in a message.
- **Tests:** `entries/entries_test.go` opens a fresh schema with
  `databasetest.Open(t, migrations.Files())`. They need
  `RAILGRID_TEST_POSTGRES_URL`: on a workstation `make postgres` then
  `make test-database`; CI has a Postgres service. In a project sandbox
  commands do not see the database, so these tests are skipped there.
- **Run it against a database yourself:** `make postgres` prints a
  `RAILGRID_ADDON_DATABASE_URL` to export before `make run`.

## Add a verb

A verb is an action on one object:
`POST /clusters/<workspace>/apis/<group>/<version>/<resource>/<name>/<verb>`
(GET works too, with its input in the query string, like `entries`).

1. **Verbs are served only on cluster-scoped kinds**
   (`+kubebuilder:resource:scope=Cluster`).
2. Add `addon.Verb{Resource: "<plural>", Name: "<verb>", Handle: fn}` to
   `Verbs` in `main.go`. See `sign` and `readEntries` in `main.go`.
3. In the handler: `addon.Input(r, &in)` decodes the body `{"input": ...}`;
   answer with `addon.Result(w, v)` or `addon.Fail(w, status, code, message)`.
   `call.Name` is the object, `call.Caller` who called, `call.Cluster` the
   workspace (for `db.Workspace`), and `call.Workspace` a client of the
   caller's workspace **acting as the add-on**. kcp has already checked that
   the caller may use the verb and read the object.

## Add an MCP tool

`Tools` in `main.go` (`addon.Tool`, see `tools.go`) are the add-on's MCP
endpoint in every workspace that binds it; the hub folds them into the
workspace's MCP endpoint as `<binding>__<tool>`. A tool runs as the add-on,
and kcp only checked that the caller may reach the endpoint: **ask kcp first**
whether the caller may do what the tool is about to do (`call.Allowed`, as
`may` in `tools.go` does: what the verb it stands for would need).

## Using another add-on

An add-on can build on another one, a core add-on (`edges`, `code`,
`infrastructure`, ...) or another add-on of the organization (`addon-...`):
read its kinds and call its verbs, as itself, in the workspaces that bind both.

1. **Declare it once**, in `Uses` in `main.go`. A `Use` names the add-on, its
   API group and what is used of it; init turns it into `spec.requires` and
   the claims, and refuses a claim on a group no required add-on serves:

   ```go
   Uses: []addon.Use{{
       Addon: "edges", Group: "edges.railgrid.ai",
       Resources: []addon.UsedResource{
           {Resource: "kubernetesclusters", Verbs: []string{"get", "list", "watch"}},
           {Resource: "kubernetesclusters/k8s", Verbs: []string{"get"}}, // a verb: <plural>/<verb>
       },
   }},
   ```

   A verb's Kubernetes verb is the one kcp names its HTTP method with: `get`
   for a GET, `create` for a POST, `update`, `patch`, `delete`. A verb needs
   its kind with `get` beside it: the other add-on asks whether you may get
   the object. Do not put that group in `Claims` too.
2. **What binding grants.** A workspace binds this add-on only where the
   other one is bound. Binding it there accepts what it claims and lets its
   server use exactly that in that workspace: nothing more, nowhere else. A
   claim added later applies on the next init, with no re-bind. The add-on
   runs with the identity the hub minted (`railgrid-addon-server`); one made
   with `--write-kubeconfig` reads the kinds but is refused the verbs.
3. **Read its kinds** with the workspace's client: in a reconciler
   `cl, _ := mgr.GetCluster(ctx, req.ClusterName)` and `cl.GetClient()` with
   `unstructured.Unstructured`, or `dynamic.NewForConfig(cl.GetConfig())`; in
   a verb `call.Workspace`. Both are the add-on's own export, so they serve
   the claimed kinds of bound workspaces only.
4. **Call its verb** with `verbcall.Call(ctx, config, gvr, name, verb, in,
   &out)`, `verbcall.CallWithOptions` (`WithTimeout`, `WithMaxResponseBytes`,
   `WithHeader`), or `verbcall.Do` (for one that answers with a stream or a
   page), where `config` is `cl.GetConfig()` or `call.Config`.

### Edges: CPU and memory of a workspace's clusters

`github.com/railgrid/railgrid/pkg/addons/sdk/edges` has it ready:
`Uses: []addon.Use{edges.UseKubernetesClusters()}`. A reconciler of a kind of
yours (one object per tracked cluster, say) then:

- lists the workspace's `edges.KubernetesClusters` (dynamic client on
  `cl.GetConfig()`), and skips one whose `status.connected` is false;
- builds a client of the edge cluster with
  `cfg, _ := edges.KubernetesConfig(cl.GetConfig(), name)` and
  `kubernetes.NewForConfig(cfg)`: capacity and allocatable from
  `CoreV1().Nodes().List`, usage from the metrics API
  (`/apis/metrics.k8s.io/v1beta1/nodes`, a dynamic client on the same
  `cfg`) when the cluster serves it; a cluster without metrics-server answers
  404 there, which is "no usage", not an error;
- keeps the latest sample in the object's `status` and, with a database,
  appends every sample to a table keyed by workspace and cluster;
- returns `ctrl.Result{RequeueAfter: time.Minute}`: an edge cluster cannot be
  watched from here, so this is the one place a reconciler paces a poll. An
  edge with no agent answers 502: record it in a condition and requeue.

### Typed SDKs (`pkg/addons/sdk/`)

Combine one `addon.Use` per group (see GoDoc for methods):

- `infrastructure`: `UseTemplatesRead`, `UseInstancesExec`, `UseSandboxInstances`
- `code`: `UseRepositoriesRead`, `UseCloneTokens`, `UsePullRequests`, `UseReviews`, `UseSnapshotPublish`
- `agents`: `UseAgentsRead`, `UseAgentsRun`, `UseRunTraces`, `UseWebhookDeliveries`
- `sandbox`: `Uses`, `UseFull`

## Pages (the UI)

Pages run in the railgrid console document using shared console components.
`portal/` (Vite + Vue + TS) builds one classic script, `portal/dist/main.js`,
embedded via `//go:embed all:portal/dist` (`main.go`) and served as the `ui`
resource. `UI` in `main.go` lists sidebar sections (`Pages`) and object citation
routes (`ResourceRoutes`).

Rules:

1. **Use `ctx.fetch` (`api.ts`) for all requests.** It reaches only
   `/clusters/<ctx.cluster>/...` (`kubeVerbPath` for verbs) and bundle files.
   Never call global `fetch`, `XMLHttpRequest`, or other URLs, or handle
   tokens. Use `createKubeClient` for kinds and POST `{"input": ...}` to
   `kube.verbPath(...)` for verbs.
2. **Reuse console components and tokens.** Import from `@portal/portalkit/...`:
   `ResourcePage`, `Tabs`, `ResourceTable`, `StatusBadge`, `ConditionsPanel`,
   `ResourceSectionCard`, `ResourceBackLink`, `InlineNotification`,
   `WorkbenchHeader`, `ToolbarButton`, `PanelToggle`, `SaveStatus`,
   `provideWorkbenchChrome` (`@portal/portalkit/workbenchChrome`),
   `ConfirmDialog`/`confirmDialog` (no `window.confirm`),
   `<ToastHost owner="fallback" />`/`toast`, `provideAgentThreadReturn`
   (`@portal/portalkit/agentThreadReturn`, `() => props.ctx?.agentThreadReturn`
   in `App.vue`), `FormSelect` (no native `<select>`), and
   `useWatchedCollection`/`useWatchRefresh` (no timers). Use `k-card`,
   `k-table`, `k-input`, `k-create-*` (`.k-create-body` > `.k-create-fields`),
   `k-badge`, `k-eyebrow`, `k-kpi`; always pair `.k-btn` with `--primary`,
   `--ghost`, `--text`, or `--danger` (bare `.k-btn` is borderless). Keep
   `style.css` formatted and scoped under `.qs-app` (or your root class). Light
   theme is default; never use `--color-border` or `#171827`/`#2c2d43`
   fallbacks:
   - Surfaces: `--color-surface`, `--color-surface-raised`,
     `--color-surface-overlay`, `--color-surface-hover`
   - Borders: `--color-border-subtle` (cards/dividers),
     `--color-border-default` (inputs/ghost buttons)
   - Text/accents: `--color-text-primary`, `--color-text-secondary`,
     `--color-text-muted`, `--color-accent`, `--color-accent-subtle`,
     `--color-on-accent`, `--color-success`, `--color-warning`, `--color-danger`
   - Radii: cards `6px`, controls `4px`, badges `3px`. Keep `padding-bottom: 72px`
     to clear the floating assistant button. Icons: `lucide-vue-next`.
   For `Uses: agents` chat UI, use `useAgentThread` (`@portal/agentkit/thread`)
   + `<AgentThread>` (`@portal/agentkit/AgentThread.vue`, slots `#composer`,
   `#tool-call`, `#message-actions`, `#request`, `#empty`: snapshots, SSE
   reconnects, GFM, `[name](#resource=o_...)` citations, approvals,
   `render_ui`). `<AgentMarkdown>`, `<AgentRequestCard>`,
   `<AgentGenerativeUIView>`, `@portal/agentkit/markdown`, and
   `@portal/agentkit/agentClient` are also vendored.
3. **Console element name.** `main.ts` defines
   `elementTag(document.currentScript)` (`data-railgrid-element`). Never
   hardcode a tag or call `customElements.define` elsewhere; `BUILD_NAME` is
   only the fallback.
4. **Never edit vendored code:** `portal/src/portalkit`, `portal/src/agentkit`,
   `portal/src/addons`, `portal/src/lib` (`@portal/...`). Build gaps in `views/`.
5. **Source vs build.** Edit `portal/src/**`, `package.json`,
   `package-lock.json`, `vite.config.ts`, `tsconfig.json`, `env.d.ts`,
   `portal/dist/.gitkeep`. Never write `portal/dist/main.js` or `node_modules`.
6. **Avoid new deps.** If unavoidable, run in a temp copy via
   `apps__exec_development`:
   `argv: ["sh","-c","rm -rf /tmp/p && cp -r portal /tmp/p && cd /tmp/p && npm install --package-lock-only <pkg> >/dev/null && cat package.json && echo === && cat package-lock.json"]`.

Add a page: add a view in `portal/src/views/`, update `routes.ts`, `App.vue`,
and `UI.Pages` in `main.go`. Add a kind: update `addon.ts`, `api.ts`, and
`UI.ResourceRoutes` (`<plural>/{name}`).

- **Section tabs (`<Tabs>`):** `UI.Pages` only populates the left sidebar; the
  console renders no in-page tab bar. Add-ons with 2+ top-level sections must
  render `<Tabs>` (`@portal/portalkit/Tabs.vue`, primary variant,
  `lucide-vue-next` icons, `href`) in `App.vue` on top-level routes matching
  `UI.Pages`, hidden on detail/create views (`build-addon/ui-guide.md`). Never
  put section switchers in `ResourcePage` `#actions`.
- **Full-bleed workbenches (`<WorkbenchHeader>`):** For editors, canvases, or
  studios calling `ctx.setFullBleed?.(true)`, use `<WorkbenchHeader>` (48px,
  `provideWorkbenchChrome(() => props.ctx)`) with `<ToolbarButton>`,
  `<PanelToggle>`, `<SaveStatus>`, and set `FullBleed: true` on the matching
  `UI.Pages` or `UI.ResourceRoutes` entry in `main.go`. `<WorkbenchHeader>`
  emits `back: []` with no event payload; on `<ResourceBackLink>`, write
  `@back="go('items')"` instead of forwarding `$event` into `isPlainClick()`.
- **Header icon (`Spec.Logo`):** Set `Spec.Logo: addon.SVGLogo(...)` in
  `main.go` with a 24×24 stroke-only SVG so the header and sidebar show an
  accent icon instead of muted fallback blocks.

Dock (`UI.Dock: true` in `main.go`): console mounts the element over every page
with `ctx.dock` set (`@portal/addons/dockContext.ts`). Render `position: fixed`
with `pointer-events: auto`, inside `ctx.dock.insets`; call
`ctx.dock.reserve?.({ left, right })` for edge panels. Use `ctx.navigateTo`
(`ctx.subPath` is empty, `ctx.navigate` is a no-op). `ctx.dock.pageContext()`
describes the page; `ctx.dock.pendingOpen` carries `ctx.openDock('<add-on>',
payload)` (empty means current page) — handle once, then
`ctx.dock.consumeOpen(id)`. `ctx.members?.()` and `ctx.docks?.()` exist on
every context (all optional on older consoles).

The assistant (`context.ts`): publish bounded passive context via
`ctx.publishViewState?.(...)` (see `views/GuestbookDetail.vue`) so the
floating Workspace Assistant overlay knows what the person is viewing — do
not add generic `"Ask the assistant"` buttons to headers or toolbars.
`canAskAssistant(ctx)` / `ctx.askAssistant?.(draft)` are reserved for
explicit, contextual domain actions. `subscribeAssistant(ctx, handler)` in
`App.vue` hears when the person opens one of your objects from the
assistant's reply: return `true` when the page shows it itself, `false` to
let the console navigate to its route. All are absent on an older console:
use optional chaining or these helpers.

Rows are not objects: there is no watch on them. A page reads them when it
opens and again after it changed them (see `loadEntries` in
`GuestbookDetail.vue`), and watches the owning object with
`useWatchRefresh` for the rest.

## Add a reconciler

Add `func(mcmanager.Manager) error` to `Controllers` in `main.go`; copy
`controllers/guestbook.go` (the database reaches it as an argument). The
manager engages every workspace that bound the add-on (multicluster-runtime):
take the workspace from `req.ClusterName` with `mgr.GetCluster`, never from
configuration. Reconcilers run on one replica at a time.

## Rules

1. **Reconcilers, not loops.** No tickers or `for { sleep }` over objects, no
   goroutines or in-memory queues that own state. A change in one object that
   affects another is a watch (`Watches` with a mapping function), not a
   requeue. `RequeueAfter` only paces polling of an external system that
   cannot be watched, or backs off a failed call.
2. **State lives in `status`.** Every durable fact (progress, external IDs,
   last error) is a field on the object. Never process memory, local files or
   a ConfigMap of the add-on's own. Reconcile idempotently: compare first,
   write `status` only on change, set `observedGeneration` and a `Ready`
   condition.
3. **The add-on acts as itself in bound workspaces.** It never holds a
   caller's credential. It can reach its own kinds there and what it claims,
   nothing else. Anything more (e.g. `Secrets` with a label, another add-on's
   kinds) is declared: `Claims` (`install.Claim`; a claim on core `secrets` must
   set `MatchLabels`) or `Uses` for another add-on (see "Using another
   add-on"). Ask for the least that works.
4. **Serve verbs, nothing else.** The SDK serves only the declared verbs; do
   not add HTTP routes, a REST API or a listener of your own. Lists, creates
   and updates of what users manage are the kinds themselves, through kcp;
   rows are read and written through verbs on the object they belong to.
5. **The database is not a second source of truth.** A row never decides
   what a kind's status says without the reconciler reading it; write rows
   before the status that says they exist, idempotently, so a reconcile run
   again writes the same.
6. Keep `make verify-generate vet test build` passing; CI runs the Go checks
   (`verify-generate`, `vet`, `go test ./...`, with Postgres) and portal
   checks (`portal-test`, `portal`) in parallel before building the image.

## Trying it in Railgrid

A project made from the "Add-on with a database" Template (`addon-database`)
has a **development add-on** (`<project>-dev`, "<project> (dev)" in the
catalog), served by the sandbox with `go run . run` and bound in the
project's workspace, and a **development database** of its own, which the
development add-on reaches as `RAILGRID_ADDON_DATABASE_URL`. Every synced Go,
CRD or migration change restarts it: it re-installs its API and applies new
migrations. Try the change there: create an object, call a verb, read its
rows back, use the MCP tools (`<binding>__<tool>`). A change that does not
compile, or a migration that fails, stops the add-on until it is fixed:
`apps__development_logs` shows why. Commands run through `apps__exec_development` do not see
the database: test SQL through the development add-on, not with `psql`.

The pages rebuild without a restart: the sandbox runs `vite build --watch`
on `portal/` and the add-on serves `portal/dist` from disk
(`RAILGRID_ADDON_UI_DIR`), so a synced page change is in the console within
seconds. `apps__exec_development` (`["make", "portal"]`) also runs the typecheck, which the
watcher skips. The console shows a development add-on's pages to its authors
only.

## Shipping it from Railgrid

Shipping is promoting the project in its Publishing tab, like any Railgrid
project: there is no other way to production. Commit; the workflow builds
`ghcr.io/<owner>/<repo>/addon:sha-<commit>`, and once that build succeeded a
workspace admin deploys the commit. The first promotion asks the hub, as
that admin, for the **production add-on** (`<project>-prod`, under the
project's name in the catalog), and Railgrid runs the image, pinned by its
digest, as the Instance `<project>-prod` with the add-on server's
kubeconfig. The server installs its API (and applies its migrations) and
publishes the add-on to the organization's workspaces when it starts; a
later promotion rolls the same Instance to the new commit. Promoting an older
release than the one in production rolls back the code, not the API or the
data: the older server re-installs its older API and serves on over a
database whose newer migrations it does not know. Make every migration one
the previous release can run against.

The project's workspace keeps the development add-on bound; other workspaces
bind the production one. Members of a workspace see a new build of the
pages once an admin of that workspace approved it.

## Environment

| Variable | Meaning |
|----------|---------|
| `RAILGRID_ADDON_KUBECONFIG` | Kubeconfig of the add-on's identity in its add-on workspace (`KUBECONFIG` if unset). |
| `RAILGRID_ADDON_URL` | Address kcp reaches this server at; same as `--url`. Required when kcp forwards calls to the server (verbs, endpoints, MCP tools including generated read tools, or pages). |
| `RAILGRID_ADDON_TLS_CERT_FILE`, `RAILGRID_ADDON_TLS_KEY_FILE` | The server's certificate, one kcp trusts. |
| `RAILGRID_ADDON_KCP_CLIENT_CA_FILE` | CA of the client certificate kcp presents. Without it and the certificate, no forwarded call is served. |
| `PORT` | Port the server listens on; 8080 if unset. |
| `RAILGRID_METRICS_LISTEN` | Metrics address; `:9090` if unset, empty disables. |
| `RAILGRID_ADDON_UI_DIR` | Development: serve the pages from this directory (`portal/dist`), read on every request, instead of the copy in the binary. |
| `RAILGRID_ADDON_DATABASE_URL` | The add-on's Postgres, `postgres://user:password@host:5432/database`. Without it the add-on is not ready. |

The platform sets all of them in its sandbox and in production.
`RAILGRID_TEST_POSTGRES_URL` is only for the tests (see "The database").

## Run it yourself

`bin/addon` has three subcommands:

- `init --url URL [--write-kubeconfig FILE]`: installs the API into the add-on
  workspace (schemas and APIExport generated from `crds/`, the address kcp
  forwards verbs to, and the `Addon` object that offers it to the
  organization's workspaces). Run once with the author's own kubeconfig;
  `--write-kubeconfig` writes the kubeconfig of the identity the server runs as.
- `serve`: serves the verbs, the tools and the pages, and runs the reconcilers.
- `run --url URL`: `init`, then `serve`. This is what the container runs, with
  the server's kubeconfig, every time it starts: a new image is a new version
  of the API.

```sh
make build   # the pages first (needs node and npm), then the binary
RAILGRID_ADDON_KUBECONFIG=author.kubeconfig bin/addon init --url "$URL" --write-kubeconfig server.kubeconfig
RAILGRID_ADDON_KUBECONFIG=server.kubeconfig RAILGRID_ADDON_URL="$URL" \
  RAILGRID_ADDON_TLS_CERT_FILE=tls.crt RAILGRID_ADDON_TLS_KEY_FILE=tls.key \
  RAILGRID_ADDON_KCP_CLIENT_CA_FILE=kcp-client-ca.crt bin/addon run
```
