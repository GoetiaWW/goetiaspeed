---
name: goetiaspeed
description: Diagnose and improve slow data-backed screens, searches, profiles, leaderboards and dashboards. Use for slow first clicks, blank lists, sluggish repeat visits or costly API fan-out. Measure cold and warm loads, prioritize visible content, and preserve privacy, freshness and provider limits.
---

# GoetiaSpeed

Find the first thing the user wants to read or do after clicking. Measure when it becomes usable. A spinner, empty shell or skeleton does not count as a result.

## Trace the wait

Follow one click through the UI handler, local state, disk, server, upstream requests and rendering. Record the critical path and the slowest dependency. Count calls per visible row. Look for serial requests, batches blocked by one slow response, repeated identity checks, full-list re-renders and queues competing for the same quota.

Capture a baseline on the same input, account scope, machine and network used for the comparison. Separate the first visit from repeat visits. Use isolated fixtures for cold starts so existing user data stays intact. Keep identifiers, response bodies and credentials out of traces.

## Choose the smallest useful change

| Bottleneck | First change to try |
| --- | --- |
| Blank page during refresh | Return the last permitted snapshot immediately with its timestamp. Validate in the background. |
| Slow first page | Load the visible slice first. Start optional details after the primary fields. |
| One slow row stalls others | Use a small bounded pool. Publish completed rows independently in their original positions. |
| Duplicate requests | Share in-flight work for identical authorized reads. Detach canceled callers without canceling other subscribers. |
| Repeated large queries | Inspect the query plan. Fetch the required columns and use a measured index or precomputed summary. |
| Flicker or lost focus | Patch only changed rows by stable identity. Preserve scroll, selection, focus and the last valid view. |

Reuse the existing client, cache, store and deployment model when they fit. Add a shared service only when measurements and project permissions justify it. A local cache improves revisits. A service can also serve first-time visitors from data it already holds.

## Keep results correct

- Scope entries by tenant or viewer, permissions, stable entity ID, provider, region and relevant filters. Display names, row positions and changing aliases are unsafe identity keys.
- Set freshness by field. Standings, identity visibility, portraits and historical results can change at different rates. Recheck access before revealing a name when visibility is uncertain. Evict restricted data on denial or account change.
- Bind results to the original request generation. Drop late updates after navigation, region switches, renamed identities or new searches. Preserve valid data on transient errors only while the viewer remains authorized.
- Distinguish missing, loading, partial, stale, unavailable and confirmed zero. Keep observation time and source. A last observation is not a verified final result.
- Coordinate concurrency across workers sharing a provider quota. Honor retry deadlines, cap retries, pause rejected credentials and cancel irrelevant work. Never rotate credentials to evade limits.

## Verify before claiming a speedup

Exercise an empty cache, a warm cache, a slow first row, an out-of-order response, rapid navigation, a private or changed identity, a timeout and a rate-limit response. Use relevant cases and existing test tools. Avoid load-testing a live third party.

Compare time to first useful content, time to usable visible rows, request count and errors. Separate optional details from completion of the visible page. Report sample count and conditions. Use percentiles only with enough measurements. If a fixture proves ordering alone, describe exactly that and leave live latency unclaimed.

Report the cause, change, measured outcome and remaining constraint. In review-only mode, give the highest-impact recommendation and its verification plan without changing the project.

## Assets and interaction

For page weight or slow interaction, record the route, viewport, device, network profile and cache state. Compare the same journey before and after. Inspect the largest image, font delays, blocking scripts, unused bundle weight and layout shifts. Check input responsiveness during loading. Prefer responsive image sizing and deferred noncritical work. Keep the primary visible image discoverable immediately. Report repeated measurements, variability and visual regressions separately from field data.
