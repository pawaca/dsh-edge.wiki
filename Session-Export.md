# Session export (0.35 alpha)

Copy as Markdown allows at most 2,048 events and 4 MiB of stored input, decoded JSON and final UTF-8 output. It preflights before loading full payloads and returns HTTP 413 when a limit is exceeded. Use **Download session logs**, the existing streaming ZIP path, for larger histories.

One copy per Durable Object is admitted through response completion. Overlap returns HTTP 429 with Retry-After before SQL reads and formatting; cancelled or stalled responses release admission, with a 30-second deadline. These byte and concurrency limits do not measure the whole isolate's memory peak.

See [the alpha upgrade](Harness-0.2.2-Upgrade) for scope and validation.
