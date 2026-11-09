# Harness 0.2.2 upgrade (Edge 0.35 alpha)

Edge 0.35.0-alpha.1 uses the exact published Harness 0.2.2-rc.1 packages. This is a prerelease for staging evaluation, not a production-readiness declaration. The existing wiki's historical implementation notes describe earlier Edge versions; this page records the alpha changes.

- **Schedule:** the new Host API supports RRULE, revisions, paging, edit, pause/resume, manual run and delivery history. Only the original Session target is enabled. Create tasks through conversation; unsupported manual creation and automatic new-Session targets are unavailable. Paused-task edits do not resume delivery. Manual run does not consume the next scheduled occurrence. SQL tasks/history and Durable Object alarms remain the backend.
- **Session export:** [Copy as Markdown](Session-Export) is bounded; large histories use the existing streaming ZIP download.
- **Trajectory:** [raw results](Trajectory) are live-only, byte-bounded, and explicitly unavailable after eviction or a cold start.
- **Filesystem:** patchText, deleteFile and moveFile provider methods and deletion tracking are implemented. Patch/move text is limited to 2 MiB. The apply_patch tool remains disabled; read-before-write observation stays enabled.
- **Tools:** [native and PTC executors](Tool-Executors) use published upstream plugins. Direct and Dynamic modes retain their provider capability boundaries.
- **Attachments and models:** image upload receipt metadata is persisted, model/preset services use the new public contracts, and complete Session projections remain available through the dedicated API.
- **Resource cost:** task listing pages before keyed execution-state lookups; alarms admit bounded batches and reuse recovery deadlines; completed request timers are released. These changes have local runtime evidence, not an unconditional account-cost guarantee.

## Upgrade and rollback

Upgrade the package, Worker and Container image as one version. Preserve pre-upgrade state: the shared V4 label does not promise binary-only rollback of new RRULE tasks or inherited delivery acknowledgments in ordinary forks. Do not restore state merely to benchmark cost.

The designated staging environment is validated before stable rollout. Existing long-history memory pressure must be distinguished from a candidate-only regression; a general Agent retention redesign is not an alpha prerequisite. Normal-use failures remain release risks even if the older version also fails.

See the [full bilingual upgrade record](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0-alpha.1/docs/upgrades/0.2.2-rc.1.md) and [release notes](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0-alpha.1/docs/releases/0.35.0-alpha.1.md) for the 47 package dispositions, exact limits and reproducible validation.
