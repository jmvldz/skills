---
name: parity
description: Compare a replacement, port or migration with an existing product and verify behavior and component reuse across affected paths.
---

Start from the user's reference version and latest corrections. Identify what should stay different. Inspect the reference implementation and its skills, components, data flows and release process before choosing what to build.

For each important journey record the entry point, action, visible effect, persisted state and evidence on both sides. Match data and permissions. Include failure and recovery where state could be lost. Check alternate routes such as local and hosted execution for accidental forks.

When reuse matters, trace imports to the packaged artifact and exercise it. Similar screenshots alone cannot establish reuse. Prefer supported exports and small adapters. Respect licensing and private distribution boundaries.

Separate deliberate differences, verified matches, gaps and unknowns. Fix gaps within implementation scope, retest and report remaining differences. An audit-only request ends with findings.
