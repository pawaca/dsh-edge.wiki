# Trajectory (0.35 alpha)

Edge retains the published trajectory view and supplies bounded raw tool-result JSON for live Sessions. Budgets are 256 KiB per result, 1 MiB per Session, 4 MiB globally, 128 results per Session and 16 followers, with bounded depth and node traversal.

Oversized, evicted, cold or disposed results are explicitly unavailable. This cache is not a durable raw-result archive and does not reconstruct arbitrary old results by scanning event history.

See [the alpha upgrade](Harness-0.2.2-Upgrade).
