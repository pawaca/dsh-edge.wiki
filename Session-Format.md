# Session Format

> **0.35.0:** Harness 0.2.2-rc.1 is the published baseline. See [the upgrade record](Harness-0.2.2-Upgrade) for current contracts and bounded acceptance. Version-specific implementation history below remains historical.

0.35.0 retains V4, but the label does not guarantee binary-only downgrade. New RRULE tasks and delivery acknowledgments inherited by ordinary forks may not be understood by the previous baseline; preserve pre-upgrade state for recovery.

Edge integration of the upstream session format migration system.

Upstream reference: [Session Format](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session)

## What Upstream Provides

Sessions are versioned append-only event logs. The format system handles reading historical versions and restoring them to the current format through a chain of adjacent migrations:

- **dsh-session-format** — migration machinery: catalog construction, header classification, single-pass row restoration, and physical codec dispatch. No Cordis mount; pure library.
- **dsh-session-format-catalog** — static first-party assembly of all supported codecs and adjacent edges (V0→V1→V2→V3→V4). Imported directly by persistence; no runtime plugin registration. Since 0.2.0 it also exports `createSessionFormatCatalogWithChildren(childFacts)`, the catalog a parent's V3→V4 restore requires, and `historicalSessionFormatCatalog`, which reads released V0–V3 logs.
- **dsh-session-format-v0-to-v1** — frozen identity conversion for legacy sessions.
- **dsh-session-format-v1-to-v2** — assistant stream embedding and reference remapping.
- **dsh-session-format-v2-to-v3** — system head promotion, PTC renaming, canonical envelopes, reference remapping, and content audit.
- **dsh-session-format-v3-to-v4** — the current migration edge (upstream 0.2.0): tool-role results, producer-owned sources, and the parent subagent catalog completed from child evidence. It also exports `historicalChildCatalogSource`, which turns one restored child log into that evidence.

The catalog provides three entry points:

```text
sessionFormatCatalog.readHeader(header)           // classify: current | migration-required | unsupported | malformed
sessionFormatCatalog.createRestore(header, opts)   // start streaming restore
sessionFormatCatalog.encodeCurrentHeader(header)   // write current-format header
```

Restoration reads are streaming: one `decodeRow()` per physical row, then `finish()`. The catalog composes adjacent transformers, retains only bounded intermediate state, and validates the target artifact at finish.

### V3-to-V4 changes (upstream 0.2.0, Edge 0.19.0)

V4 is the finalized writer format. Upstream records the transition in its [session format V4 persistence change](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.1/docs/persistence-changes/2026-09-16-session-format-v4.md).

| Change | Detail |
|---|---|
| Tool-role results | Released user-role tool results become `role: 'tool'` messages with a required `toolCallId` and optional `isError`; tool-result wrappers leave the content-block union |
| Producer-owned sources | Released plugin source wrappers are renamed through a frozen table; the PTC producer writes `source.kind: 'ptc-mode'` |
| Subagent catalog | Missing parent `subagent/catalog` records are appended from the direct children's logs. Restoring a historical parent requires an explicit child-evidence set (empty when there are no children); missing or unknown child descriptors skip that child, conflicting ones refuse the migration |
| `turn/end.reason` | Adds the `forked` variant |
| `developer/message` | New developer-role event for tool additions and removals bound to an earlier `request/header` |

### V2-to-V3 changes

The V2→V3 edge is not an identity conversion. Key transformations:

| Change | Detail |
|---|---|
| System head promotion | The recorded `request/header.data.header.system` prompt becomes a `system/message` surface event |
| PTC vocabulary | `tool/code-dispatch-start` → `tool/ptc-dispatch-start`; `tools-code-mode` → `tools-ptc` |
| Preset name | The exact preset id `code` → `ptc` in headers and selection events |
| Canonical envelopes | Surface `{ op: 'replace', start, end }` → `{ op: 'replace', startSeq, endSeq }` |
| Reference remapping | All same-artifact sequence references updated for inserted synthetic events |
| Content audit | Every content block in every message position is validated against the released V2 kind set |

Source events that cannot be audited — unknown types even if ignorable, unaudited payload members, contradictory tool results, generated-id collisions — are refused with `SessionFormatUnsupportedMigrationError`.

## What Edge Changed

### **Direct reuse** Catalog-driven migration at startup
`DurableObjectSessionPersistence` restores every stored session in an older format through the upstream catalog. Since 0.15.0 ([#173](https://github.com/pawaca/dsh-edge/pull/173), [#179](https://github.com/pawaca/dsh-edge/pull/179)) this runs eagerly when the Durable Object starts, not on first open:

```typescript
import { createSessionFormatCatalogWithChildren } from '@deepseek-ai/dsh-session-format-catalog'

// For each outdated session, with its children's evidence:
const catalog = createSessionFormatCatalogWithChildren(childFacts)
const classification = catalog.readHeader(headerJson)   // status: current | migration-required | unsupported | malformed
const restore = catalog.createRestore(headerJson, { recovery: 'recoverable', validation: 'transformed' })
// Feed stored rows → finish() → current-format events → diff against stored rows
```

1. **Child evidence.** Before any write, Edge reads each subagent child's stored log once (V0–V3 children through `historicalSessionFormatCatalog`) and turns it into catalog evidence with `historicalChildCatalogSource`. A child that cannot be read is recorded with unknown mode instead of blocking its parent, as upstream JSONL persistence does.
2. **Preflight.** Every outdated session is decoded and restored without writing, so a log that cannot migrate fails startup before the first write.
3. **One transaction.** The migration, blank-session header versions, and summary repair commit together; a failure rolls everything back and a retry starts clean.
4. **Fewest writes.** Edge compares each restored session with its stored rows and writes only the changed, added, and removed rows (0.19.0, [#244](https://github.com/pawaca/dsh-edge/pull/244)). It rebuilds the event table instead only when the next format drops many legacy rows, as packing V0 token deltas does.
5. **Header columns.** The stored header is reconstructed in the released shape of its version: `seedLength` for V0/V1, `isSeeded` for V2 and later.

Measured in workerd on the state the published 0.18.0 creates (10 sessions, 609 event rows): 55 rows written, about 2,900 read, 38–40 ms warm. A second start writes nothing. `open()` still migrates a session found in an older format, as a fallback.

V3 readers refuse V4 logs, so an instance cannot roll back to 0.18 after 0.19 starts. The installer tags each Worker version it deploys (`v<release>`) and warns before updating a Worker whose active versions predate 0.19.

### **Edge-owned** chunk-rows codec
Upstream removed the `decodeStorageRecord` / `packChunkRuns` exports from the public API in 0.1.5. Edge maintains its own copy in `chunk-rows.ts` (261 LOC) for compressing consecutive assistant/chunk delta runs into single SQL rows. This codec is independent of the format migration — it operates on current-format events only.

## What Edge Did NOT Change

- Format version chain (V0→V1→V2→V3→V4) — all upstream edges run unmodified
- Catalog assembly — static first-party inventory, no plugin registration
- V2→V3 and V3→V4 transformation rules — including system head insertion, tool-role results, source renaming, and the subagent catalog rule
- Recovery policy — `recoverable` mode drops malformed tails; committed turns refuse later
- Validation policy — `transformed` runs the current format's checks after migration

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| `sessionFormatCatalog` | **Direct reuse** | One import |
| V0→V1→V2→V3→V4 migration chain | **Direct reuse** | Zero Edge code |
| Child evidence for V3→V4 | **Edge adapter** | Reads children from DO SQL before migrating parents |
| `chunk-rows.ts` (codec) | **Edge-owned** | 261 LOC (upstream removed public export) |
| Startup migration (preflight, diff, one transaction) | **Edge adapter** | `migrateStoredSessions()` in `DurableObjectSessionPersistence`; `open()` keeps a fallback |

> **Key observation**: Format migration is pure upstream code — Edge only provides the trigger point (startup), the child evidence from DO SQL, and the row-level rewrite into DO SQL. The 261-LOC `chunk-rows.ts` is unrelated to format migration; it exists because upstream stopped exporting the delta-packing codec Edge needs for SQL row compression.
