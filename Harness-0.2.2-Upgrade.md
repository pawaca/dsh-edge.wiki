# Harness 0.2.2 upgrade (Edge 0.35.0)

Edge 0.35.0 is published with matching npm latest, git tag, GitHub Release and Container image versions, using exact Harness 0.2.2-rc.1 packages. The stable package promotes the accepted alpha runtime; publication itself did not change staging or production deployments. The upstream dependency remains rc.1.

- **Schedule:** the new Host API supports RRULE, revisions, paging, edit, pause/resume, manual run and delivery history. Only the original Session target is enabled. Create tasks through conversation; unsupported manual creation and automatic new-Session targets are unavailable. Paused-task edits do not resume delivery. Manual run does not consume the next scheduled occurrence. SQL tasks/history and Durable Object alarms remain the backend.
- **Session export:** [Copy as Markdown](Session-Export) is bounded; large histories use the existing streaming ZIP download.
- **Trajectory:** [raw results](Trajectory) are live-only, byte-bounded, and explicitly unavailable after eviction or a cold start.
- **Filesystem:** patchText, deleteFile and moveFile provider methods and deletion tracking are implemented. Patch/move text is limited to 2 MiB. The apply_patch tool remains disabled; read-before-write observation stays enabled.
- **Tools:** [native and PTC executors](Tool-Executors) use published upstream plugins. Direct and Dynamic modes retain their provider capability boundaries.
- **Attachments and models:** image upload receipt metadata is persisted, model/preset services use the new public contracts, and complete Session projections remain available through the dedicated API.
- **Resource cost:** task listing pages before keyed execution-state lookups; alarms admit bounded batches and reuse recovery deadlines; completed request timers are released. These changes have local runtime evidence, not an unconditional account-cost guarantee.

## Upgrade and rollback

Upgrade the package, Worker and Container image as one version. Preserve pre-upgrade state: the shared V4 label does not promise binary-only rollback of new RRULE tasks or inherited delivery acknowledgments in ordinary forks. Do not restore state merely to benchmark cost.

Bounded acceptance on the designated staging environment is complete, including real UI operations, attachment cold reconstruction, and a single alarm delivery with a completed reply. Local upgrade from the real previous release passed 11 checks; ordinary-turn SQL writes were 441 versus 443 and KV/alarm writes were 36 on both builds.

Long-history memory remains a known capacity risk: local candidate/previous-release sampled peaks were 170.1 / 172.9 MiB; the deployed acceptance maximum of 83.7 MiB does not prove worst-case peak safety. Each deployment upgrade still needs a recovery point and remaining-account-budget check. A general recovery tool and Agent retention redesign are outside this delivery.

See the [full bilingual upgrade record](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/docs/upgrades/0.2.2-rc.1.md) and [release notes](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/docs/releases/0.35.0.md) for the 47 package dispositions, exact limits and reproducible validation.
