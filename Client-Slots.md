# Web Client Slots
Edge adaptation of the upstream typed React composition system for Web Client.

Upstream reference: [Web Client Slots](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/slots)

## What Upstream Provides

Slots is a typed React composition system comprising two packages:

  - **`dsh-client-ui-slots`** — type-safe `SlotMap` registry declaring keys, cardinality, scope, owner props, and injection interfaces. Independent of React.
  - **`dsh-client-ui-renderer`** — binds observable sources to hooks via `useSyncExternalStore`, manages the React component tree, and is the sole package that owns a React context.

**Cardinality**: `single` (priority winner), `list` (addressed by `id`, sorted by `order`), `keyed` (owner passes `entryKey`), `chain` (first non-null `select` wins).

**Scope**: `root` (one instance), `session-maybe` (follows selection, renderable without Session), `session` (requires resolvable Session binding).

Registered components receive assembled inputs: `PropsRuntime<K>`, `PropsRenderSlots<S>`, `PropsStore<H>`, `InjectFace<I>`. **Components never receive `ctx`**. Parent-known values enter via `renderSlot` owner parameter; shared view state uses declared stores; services and model objects remain in `apply` closure.

The current hierarchy has 40+ named slots, branching from `root` into `sidebar`, `conversation`, `details`, and `shell.overlay`. Child slots only exist when their named parent entry mounts.

Extension pattern: use `ctx.slots.inject(key, callback)` to wait for a slot's owner to mount, then `ctx.slots.register()` to contribute.

## What Edge Changed

### Reuse: Slot engine
Both `dsh-client-ui-slots` and `dsh-client-ui-renderer` loaded as pre-built plugins. The Slot engine runs entirely upstream.

### Reuse: 40+ upstream slot declarations
All upstream plugins declare their own slots. Edge does not modify any existing declarations.

### New: Edge slot registrations
`packages/client/ui-edge/src/client/index.ts` registers one entry via the standard API:

  - `ctx.slots.inject('settings.section', ...)` → `EdgeSettingsSection` with id `'dsh-edge'`, order 90.

Before 0.11.0 it also claimed the two `single` `directoryFlow` slots (`conversation.hero.workspace.directoryFlow`, `sidebar.workspaces.directoryFlow`) with an `EdgeDirectoryFlow` popover. Those claims and their `SlotMap` merges were removed in [#141](https://github.com/pawaca/dsh-edge/pull/141): the upstream `dsh-client-ui-directory-picker-browse` plugin now owns both slots, and a second claimant would fail composition.

## What Edge Did NOT Change

  - `SlotMap` type registry and compile-time checks
  - Cardinality system (`single`/`list`/`keyed`/`chain`)
  - Scope system (`root`/`session`/`session-maybe`)
  - Component input assembly (`PropsRuntime`, `PropsRenderSlots`, `PropsStore`, `InjectFace`)
  - Slot lifecycle (declaration → child key enable → destruction recursive collapse)
  - Framework-provided hooks (`useSessions`, `useSession`, `useProjection`, `useConversation`, etc.)
  - Store declaration and `useStore` derivation
  - Extension rules (`import type` only cross-package, `ctx.slots.inject()` wait pattern)

## Current Edge Slot Usage

| Slot Key | Edge Component | Purpose |
|---|---|---|
| `settings.section` | EdgeSettingsSection | Deployment info, version check, sign-out |
| `conversation.hero.workspace.directoryFlow` | (upstream `dsh-client-ui-directory-picker-browse`) | Workspace directory browser in hero area |
| `sidebar.workspaces.directoryFlow` | (upstream `dsh-client-ui-directory-picker-browse`) | Workspace directory browser in sidebar |

## Performance Characteristics

**Registration overhead**: Edge registers 1 slot entry via `ctx.slots.inject()`. The callback only executes when the target slot's owner mounts, so no unused component instantiation.

**Rendering cost**: the Edge settings panel renders only when the user actively opens it. They are not in the session conversation hot path.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| dsh-client-ui-slots engine | Reuse | Pre-built plugin |
| dsh-client-ui-renderer | Reuse | Pre-built plugin |
| 40+ upstream slot declarations | Reuse | Each upstream plugin declares its own |
| Edge settings section | New | `ctx.slots.register('settings.section', ...)` |
| Directory browser slots | Reuse | Owned by `dsh-client-ui-directory-picker-browse` since 0.11.0 |

> **Key observation**: Edge is a pure consumer of the Slot system, contributing one component through the standard `inject`+`register` API. Zero custom Slot engine code. The value of this page for Edge developers is understanding available slot keys and injection patterns for future Edge-specific UI additions.
