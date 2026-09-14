# Session Format
Edge integration of the upstream session format migration system.

Upstream reference: [Session Format](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session)

## What Upstream Provides

Sessions are versioned append-only event logs. The format system handles reading historical versions and restoring them to the current format through a chain of adjacent migrations:

- **dsh-session-format** — migration machinery: catalog construction, header classification, single-pass row restoration, and physical codec dispatch. No Cordis mount; pure library.
- **dsh-session-format-catalog** — static first-party assembly of all supported codecs and adjacent edges (V0→V1→V2→V3). Imported directly by persistence; no runtime plugin registration.
- **dsh-session-format-v0-to-v1** — frozen identity conversion for legacy sessions.
- **dsh-session-format-v1-to-v2** — assistant stream embedding and reference remapping.
- **dsh-session-format-v2-to-v3** — the current migration edge: system head promotion, PTC renaming, canonical envelopes, reference remapping, and content audit.

The catalog provides three entry points:

```text
sessionFormatCatalog.readHeader(header)           // classify: current | migration-required | unsupported | malformed
sessionFormatCatalog.createRestore(header, opts)   // start streaming restore
sessionFormatCatalog.encodeCurrentHeader(header)   // write current-format header
```

Restoration reads are streaming: one `decodeRow()` per physical row, then `finish()`. The catalog composes adjacent transformers, retains only bounded intermediate state, and validates the target artifact at finish.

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

### **Direct reuse** Catalog-driven migration on session open
`DurableObjectSessionPersistence` imports `sessionFormatCatalog` and runs format migration when opening sessions stored in older formats:

```typescript
import { sessionFormatCatalog } from '@deepseek-ai/dsh-session-format-catalog'

// On session open:
const classification = sessionFormatCatalog.readHeader(headerJson)
if (classification.kind === 'migration-required') {
  const restore = sessionFormatCatalog.createRestore(headerJson, {
    recovery: 'recoverable',
    validation: 'transformed',
  })
  // Feed stored rows → get current-format events → rewrite storage
}
```

Migration runs once per session, on first open after the upstream upgrade. The migrated events are written back to DO SQL in the current format; subsequent opens skip migration.

### **Edge-owned** chunk-rows codec
Upstream removed the `decodeStorageRecord` / `packChunkRuns` exports from the public API in 0.1.5. Edge maintains its own copy in `chunk-rows.ts` (261 LOC) for compressing consecutive assistant/chunk delta runs into single SQL rows. This codec is independent of the format migration — it operates on current-format events only.

## What Edge Did NOT Change

- Format version chain (V0→V1→V2→V3) — all upstream edges run unmodified
- Catalog assembly — static first-party inventory, no plugin registration
- V2→V3 transformation rules — system head insertion, reference remapping, PTC vocabulary, content audit
- Recovery policy — `recoverable` mode drops malformed tails; committed turns refuse later
- Validation policy — `transformed` runs released V3 checks after migration

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| `sessionFormatCatalog` | **Direct reuse** | One import |
| V0→V1→V2→V3 migration chain | **Direct reuse** | Zero Edge code |
| `chunk-rows.ts` (codec) | **Edge-owned** | 261 LOC (upstream removed public export) |
| Migration trigger in `open()` | **Edge adapter** | ~15 LOC in `DurableObjectSessionPersistence` |

> **Key observation**: Format migration is pure upstream code — Edge only provides the trigger point (session open) and rewrites the migrated result into DO SQL. The 261-LOC `chunk-rows.ts` is unrelated to format migration; it exists because upstream stopped exporting the delta-packing codec Edge needs for SQL row compression.
