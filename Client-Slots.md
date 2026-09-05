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
`packages/client/ui-edge/src/client/index.ts` registers 3 entries via the standard API:

  - `ctx.slots.inject('settings.section', ...)` → `EdgeSettingsSection` with id `'dsh-edge'`, order 90.
  - `ctx.slots.inject('conversation.hero.workspace.directoryFlow', ...)` → `EdgeDirectoryFlow` popover.
  - `ctx.slots.inject('sidebar.workspaces.directoryFlow', ...)` → same `EdgeDirectoryFlow` component.

Edge also contributes `SlotMap` declaration merges for the two `directoryFlow` keys.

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
| `conversation.hero.workspace.directoryFlow` | EdgeDirectoryFlow | Workspace directory creation in hero area |
| `sidebar.workspaces.directoryFlow` | EdgeDirectoryFlow | Workspace directory creation in sidebar |

## Performance Characteristics

**Registration overhead**: Edge registers 3 slot entries via `ctx.slots.inject()`. The callback only executes when the target slot's owner mounts, so no unused component instantiation.

**Rendering cost**: Edge components (settings panel, directory popover) render only when the user actively opens them. They are not in the session conversation hot path.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| dsh-client-ui-slots engine | Reuse | Pre-built plugin |
| dsh-client-ui-renderer | Reuse | Pre-built plugin |
| 40+ upstream slot declarations | Reuse | Each upstream plugin declares its own |
| Edge settings section | New | `ctx.slots.register('settings.section', ...)` |
| Edge directory flow | New | `ctx.slots.register()` × 2 slot keys |

> **Key observation**: Edge is a pure consumer of the Slot system, contributing 3 components through the standard `inject`+`register` API. Zero custom Slot engine code. The value of this page for Edge developers is understanding available slot keys and injection patterns for future Edge-specific UI additions.
