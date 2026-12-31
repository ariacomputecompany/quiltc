# Quilt bare-metal efficiency audit

December 29, 2026 · completed deeper audit using local `gh`, temporary source checkouts, real Linux kernel probes and actual-crate tests.

## Executive assessment

There are substantial opportunities to improve safe container and VM density. The largest immediate gains are likely to come from fixing resource admission and storage ownership/accounting before tuning low-level execution. The code already contains useful sharing mechanisms, but their benefits are undermined by missing reservations, divergent storage paths, and incomplete failure handling.

Quilt Prod should not be assumed fully optimized or fully hardened on the basis of its production label. Its scheduler is resource-aware for GPUs but not for CPU, RAM, or storage; ordinary single-replica workloads concentrate on the first node. Container resource enforcement can fail while startup continues. Those are correctness issues that directly limit how aggressively bare metal can be used.

Quilt VM has a more explicit storage lifecycle, with leases, sparse/reflink copying, disk-pressure checks and cache maintenance. Its shared placement engine nevertheless admits CPU/RAM requests against total rather than remaining capacity. Its device data path is a clear future throughput target: synchronous single-queue block I/O, per-request interrupt work and per-descriptor allocations.

This report contains 44 findings/opportunities: 29 for Prod and 15 for VM, plus a shared capacity model, remediation sequence, and bare-metal measurement plan. The second pass adds 14 findings and materially strengthens several original findings with real Linux evidence. Findings distinguish behavior reproduced from extracted source, confirmed source defects, source-derived risks needing Linux reproduction, and improvements needing benchmarks. No percentage savings or maximum fleet size is claimed without measurements.

## Scope, identity, and limits

| Source | Branch and pinned commit | Role |
|---|---|---|
| `ariacomputecompany/quilt-cloud` | `master`, `7dddc9b7a21455abc0bc464195d34a3243f9903d` | Primary; root AGENTS.md explicitly calls this codebase **Quilt Prod**, and README references `/home/ubuntu/quilt-prod` |
| `ariacomputecompany/quilt-vm` | `master`, `309f33cf999a0f39d1c8f95cf82ec0c61a0b222a` | Secondary; production VM runtime/control plane |

This deeper pass used the authenticated local GitHub CLI (`gh`) for discovery and both temporary clones, as requested; it did not use the GitHub connector. An earlier pass had tried connector discovery before switching to local `gh`. No issues, PRs, messages, commits, infrastructure changes or production mutations were made. Default-branch snapshots are not proof of which revision is deployed: deployment SHAs, actual host configuration, workload traces and hardware inventory were not available in this audit.

The desktop host is macOS. An existing local Colima Linux VM supplied Ubuntu kernel 6.8.0-117-generic/aarch64 with cgroup v2 for disposable test containers. Real OverlayFS, cgroup migration/finalization and veth traffic-direction probes ran there. Both actual Rust workspaces were built/tested on Linux, with additional probes inserted only into disposable checkouts. No x86 KVM guest boot, bare-metal density ramp, NUMA benchmark or production workload was run. Passing tests confirm their scoped observations, not production readiness or a maximum fleet size. Source links are commit-pinned and remain usable after cleanup.

Priority **P1** means address before raising density or relying on the affected safety/accounting contract. **P2** means material efficiency or reliability work after foundational fixes. **P3** means workload-dependent optimization to measure. These are audit priorities, not claims of a live incident.

## Highest-value work in order

| Order | Work | Finding IDs | Why first |
|---|---|---|---|
| 1 | Fail-closed enforcement, atomic reservations, bounded logging and valid guest address maps | P01–P04, P21–P22, V01, V03, V08, V11 | Makes higher density safe and predictable |
| 2 | Fix cache construction, persistence and ownership | P05–P07 | Removes cold-start races and unbounded extracted storage |
| 3 | Fix writable-path, retained-storage and network accounting | P09–P12, P14, P24 | Establishes trustworthy storage economics |
| 4 | Make snapshots/clones bounded, sharing-aware and pin-safe | P13–P16, P20, P29 | Avoids full-tree amplification and untracked leftovers |
| 5 | Normalize resource-aware placement and request-size admission | P01, P02, P04, V02, V03 | Improves usable capacity across heterogeneous hosts |
| 6 | Reduce idle, launch and telemetry overhead | P23, P25–P28, V04–V07, V10, V12–V15 | Improves CPU budget per VM and useful work per NVMe |
| 7 | Tune pools, image streaming and memory locality | P17–P19, V09 | Requires workload measurements and SLO policy |

## Quilt Prod findings

### P01. Cluster placement ignores CPU, RAM, and disk capacity

**Priority:** P1. **Evidence level:** confirmed source defect.

Workload specs expose memory and CPU limits, but node snapshots contain GPU inventory only. Reconcile constructs only a GPU request; no CPU/RAM/disk capacity is loaded or reserved. See [src/sync/workloads.rs:85](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/workloads.rs#L85), [src/sync/workloads.rs:644](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/workloads.rs#L644), and [src/sync/workloads.rs:722](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/workloads.rs#L722).

**Hardware/cost consequence:** A memory-heavy replica can be assigned to a full host. Conversely, the scheduler cannot use a heterogeneous fleet efficiently or distinguish intentional CPU overcommit from accidental overload. Local rejection after placement causes churn rather than useful packing.

**Recommended change:** Introduce per-node allocatable resources after explicit host reserves, per-workload requests distinct from limits, and durable reservations covering queued/starting/running workloads. Enforce capacity transactionally at assignment and again at the worker. Give CPU overcommit an explicit per-class policy; use bounded memory commitments.

**Acceptance check:** Schedule mixed small and large workloads across unequal nodes; assert no over-reservation, pending behavior when no fit exists, release on failure/delete, and safe recovery after control-plane restart.

### P02. Every ordinary single-replica workload starts placement at the first node

**Priority:** P1. **Evidence level:** reproduced using extracted production helper.

[src/sync/workloads.rs:917](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/workloads.rs#L917) starts at `replica_index % nodes.len()`. For non-GPU requests, `reserve` changes nothing and `can_satisfy` returns true. Node order is creation time then ID. The preserved probe schedules 100 separate replica-index-zero placements and every choice is node zero.

**Hardware/cost consequence:** Many independent one-replica workloads concentrate on the oldest node even when other nodes are idle. This is different from replica spreading within one workload and can make fleet utilization poor.

**Recommended change:** Rank eligible nodes using current reservations, normalized residual resources, image locality and policy constraints. Choose a deliberate packing/spreading policy across workloads; use a stable workload-specific tie break rather than replica index alone.

**Acceptance check:** One hundred independent workloads should follow the chosen capacity policy. A resource-full first node must receive no new assignments; mixed-size arrivals must avoid unnecessary stranded capacity.

### P03. Startup succeeds despite failed cgroup enforcement; child attachment happens after launch

**Priority:** P1. **Evidence level:** confirmed source defect; real Linux probe confirmed parent migration leaves existing descendants behind.

[src/daemon/runtime.rs:555](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/runtime.rs#L555) warns and continues on cgroup creation failure. [src/daemon/runtime.rs:932](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/runtime.rs#L932) does the same for attachment and finalization, after the child has already started. Child execution occurs in [src/daemon/namespace.rs:298](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/namespace.rs#L298).

**Hardware/cost consequence:** A container can consume unbounded host resources while being represented as limited. A child can fork before its parent is moved; Linux cgroup migration does not retroactively move existing descendants. Increasing density makes this failure mode more damaging. This inheritance behavior is documented in the [kernel cgroup v2 guide](https://docs.kernel.org/admin-guide/cgroup-v2.html).

**Recommended change:** Build and verify the cgroup before untrusted execution. Use a child release barrier or supported `CLONE_INTO_CGROUP` path. Treat controller/limit/attachment failures as startup failures; terminate and reap the child, then release reservations. Verify membership and effective limits before readiness.

**Acceptance check:** Inject controller denial, missing cgroup directories and write failures. Startup must fail, leave no escaped descendants and no false Running state. A fork-on-entry workload must have every task in the intended group.

### P04. Capacity admission is a request-independent snapshot with a fixed 1,000-row ceiling

**Priority:** P1. **Evidence level:** confirmed source limitation.

[src/daemon/capacity.rs:78](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/capacity.rs#L78) uses count plus host CPU/RAM percentages. [src/daemon/capacity.rs:126](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/capacity.rs#L126) does not consider the incoming allocation. Both engine constructors use defaults ([src/sync/engine.rs:185](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/engine.rs#L185)). The count includes created/starting/running/error rows ([src/sync/engine.rs:1180](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/engine.rs#L1180)).

**Hardware/cost consequence:** A tiny request can be rejected solely by a static row cap, while a very large request can pass just below a pressure threshold. Parallel requests read the same capacity before all are committed. Error/created rows can consume the count even when their real resource footprint differs. The database-wide count and local `/proc` values also mix scopes in multi-node deployments.

**Recommended change:** Keep a configurable emergency count ceiling, but admit against the requested delta and atomically reserve on the execution node. Separate reserved, live, retained-storage and failed-cleanup resources. Sample pressure on a periodic cadence with hysteresis rather than making every request define the CPU measurement interval.

**Acceptance check:** Test concurrent large creates and restarts against small residual headroom. Verify the cap is configurable and placement/node scope agrees with admission. Measure false rejections for small workloads.

### P05. Cold-start cache construction is not serialized per image

**Priority:** P1. **Evidence level:** confirmed source race.

[src/daemon/fast_start.rs:149](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/fast_start.rs#L149) checks the map under a read lock, then extracts without a per-image lock. All builders use the same `<key>.tmp`; a caller removes an existing temporary directory. Publication can remove an existing final cache directory.

**Hardware/cost consequence:** Concurrent cold starts can delete each other’s extraction work, repeat decompression and directory walks, fail startup, or force fallback extraction. This wastes CPU and disk bandwidth exactly when a burst needs them most.

**Recommended change:** Use per-content single-flight construction, unique staging paths, atomic publish-if-absent and a completion manifest. Never delete a valid published lower tree as part of a cache miss. Bound extraction concurrency by memory and device budget.

**Acceptance check:** Start many containers against one cold image with injected delays. Exactly one extraction should publish; other callers should wait or reuse it. Interrupted extraction must not expose a partial lower tree.

### P06. Fast-start cache has an inert cache limit and no restart-safe reference lifecycle

**Priority:** P1. **Evidence level:** confirmed source defect.

[src/daemon/fast_start.rs:36](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/fast_start.rs#L36) is configured but not used for eviction in production code. Constructor starts with an empty map ([src/daemon/fast_start.rs:101](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/fast_start.rs#L101)); reference counts increase on mount but cleanup does not decrement them. Cache misses re-extract even if an on-disk final directory exists.

**Hardware/cost consequence:** Image churn accumulates extracted bases. Daemon restarts lose reuse/ownership metadata and can cause re-extraction or replacement of lower directories still relevant to existing rootfs mounts. The separate OCI blob/layer cleanup does not manage `/var/lib/quilt/cache/base-images`. An operator clean command does remove unreferenced bases by inspecting mounts, but this is not a runtime byte budget. More seriously, fleet image sync unconditionally clears all bases ([scripts/deploy.sh:1386](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/scripts/deploy.sh#L1386)); the preceding command performs `rm -rf` without a lease check.

**Recommended change:** Persist content manifests and runtime leases; rebuild ownership from durable state and mount information at startup. Enforce a byte-based high/low watermark with bounded age/LRU eviction only for unleased entries. Track disk blocks as well as logical bytes.

**Acceptance check:** Restart with active and stopped containers plus many cached images. No referenced lower tree may be removed. Cache usage must settle under its byte budget and reused images must not decompress again. Fleet image update must retain bases used by existing containers while publishing the new immutable version.

### P07. Cache identity uses only the first 64 KiB and file length

**Priority:** P1. **Evidence level:** confirmed content-identity correctness defect.

[src/daemon/fast_start.rs:121](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/fast_start.rs#L121) reads only a prefix and the length and feeds them to `DefaultHasher`, despite the SHA256 documentation. Contents after that prefix are absent from the cache key.

**Hardware/cost consequence:** Two distinct same-length archives sharing that prefix are treated as the same cached base. This can reuse the wrong filesystem; correctness of deduplication is a prerequisite for claiming storage sharing savings. This finding concerns ordinary content identity, not cryptographic analysis.

**Recommended change:** Use the established full artifact content identifier from verified image ingestion, persist its association with immutable source content, and reuse that identifier on launch. Avoid rereading an entire multi-GB archive on every warm start.

**Acceptance check:** Distinct image versions must resolve to distinct immutable bases. A cache hit must be tied to the same verified full artifact, including after restart and source-path reuse.

### P08. Overlay mount failures silently turn shared rootfs into per-container copies

**Priority:** P2. **Evidence level:** confirmed fallback behavior; impact depends on hosts.

[src/daemon/fast_start.rs:338](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/fast_start.rs#L338) falls through to recursive copying; [src/daemon/runtime.rs:1238](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/runtime.rs#L1238) can further fall back to per-container archive extraction. `/proc/filesystems` presence is the initial capability test.

**Hardware/cost consequence:** A host can appear functional while losing the main storage and cold-start benefit. Supporting overlay in the kernel does not prove that the actual backing filesystem/mount permissions support the requested layout. Normal limits would then be calibrated against the wrong disk cost.

**Recommended change:** Probe the actual storage root at startup. Export active rootfs mode and fallback counters. Make production copy fallback an explicit, capacity-checked policy; reject or quarantine incompatible hosts when dense service requires sharing.

**Acceptance check:** Force mount failure on a staging host and ensure mode/cost are observable, capacity reserves include copies, and alerting detects sustained fallback. Compare blocks and cold-start latency in both modes.

### P09. Upper/work directories sit under the path used as the merged mount

**Priority:** P1. **Evidence level:** reproduced on real Linux OverlayFS with the production directory layout and metering-path selection.

[src/daemon/fast_start.rs:276](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/fast_start.rs#L276) makes the container directory the merged mount and creates upper/work beneath it. [src/sync/storage_monitor.rs:724](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/storage_monitor.rs#L724) later looks for `<rootfs>/upper` and `<rootfs>/work`, falling back to the entire rootfs.

**Hardware/cost consequence:** Mounting over the parent can hide the original upper/work paths from subsequent pathname lookup. Measurement can then traverse the merged filesystem, charging shared image data as private data. The isolated Linux reproduction hid both original paths and selected the merged root. For a 1 MiB lower file and an 8 KiB private write, the meter reported 1,056,768 bytes versus 8,192 backing writable bytes. This proves the layout/path-lookup mechanism, not an observed production overcharge. The deployed mount configuration still needs verification.

**Recommended change:** Use sibling paths: `<id>/upper`, `<id>/work`, `<id>/merged`; persist all paths and explicit storage mode. Meter upper/work directly and expose merged to the container. The [kernel OverlayFS guide](https://docs.kernel.org/filesystems/overlayfs.html) describes these distinct roles.

**Acceptance check:** Mount a shared image for two containers on Linux. Compare persisted paths, mountinfo and allocated writable blocks before/after writes. Both meters must exclude lower data; cleanup must find all backing directories after restart.

### P10. Container disk writes have no filesystem quota or block-I/O isolation in the inspected path

**Priority:** P1 for byte/inode protection; P2 for I/O scheduling. **Evidence level:** confirmed source gap; external host policy unknown.

[src/sync/volumes.rs:145](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/volumes.rs#L145) creates a normal host directory; options are serialized, not translated into project quotas here. [src/daemon/cgroup.rs:149](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/cgroup.rs#L149) enables memory/CPU/PIDs but no I/O controller. No project-quota provisioning or per-container `io.max`/`io.weight` implementation was found in these paths.

**Hardware/cost consequence:** A tenant can fill shared bytes/inodes or saturate the device independently of CPU and RAM limits. Periodic billing checks cannot stop an already-running filesystem writer. High container counts are not safe if one writer can exhaust the entire storage pool.

**Recommended change:** Add per-volume/writable-layer byte and inode enforcement using the chosen backing filesystem. Configure I/O weight and optional throughput/IOPS ceilings where supported. Reserve headroom for metadata, logs, cache and reclamation, and reconcile quota state durably.

**Acceptance check:** Run a fill-volume and inode-storm workload beside latency-sensitive tenants. Enforce local bounds before shared ENOSPC; verify neighboring latency and platform control-plane writes stay within SLO.

### P11. Retained exited-container storage and snapshots are missing from quota totals

**Priority:** P1. **Evidence level:** confirmed source accounting omission.

[src/sync/storage_monitor.rs:695](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/storage_monitor.rs#L695) filters container state to created/running/paused and aggregates only volumes plus those containers. Runtime exit explicitly preserves resources for restart ([src/daemon/runtime.rs:1137](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/runtime.rs#L1137)). Snapshot rows are not included in that aggregate.

**Hardware/cost consequence:** Stopping a container does not free its bytes, yet the quota aggregate can drop them. Whole-tree snapshots consume additional disk without appearing in this aggregate. A host can run out of physical storage while tenant accounting suggests available quota.

**Recommended change:** Track storage by owned artifacts and deletion/reclamation state rather than execution state. Include retained rootfs, snapshots/clones, uploads and tenant-owned image artifacts according to the billing policy. Keep host physical capacity accounting separate from tenant logical charges.

**Acceptance check:** Create/write/stop/restart/delete a container and create/delete snapshots. Stopping must not reduce retained-byte accounting; deletion must release only after verified reclaim. Check totals against filesystem/project counters.

### P12. Storage worker errors bypass retry handling, and timeouts do not stop filesystem walks

**Priority:** P1. **Evidence level:** actual-crate SQLite reproduction of stranded work, plus source-confirmed timeout limitation.

Within [src/sync/storage_monitor.rs:297](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/storage_monitor.rs#L297), `?` inside the match exits the enclosing async function before the later `release_work` branch. Claimed rows become running; pending fetch selects pending only. Separately, [src/sync/storage_monitor.rs:137](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/storage_monitor.rs#L137) times out an awaited `spawn_blocking` walk without cooperative cancellation.

The new actual-crate test enqueued a nonexistent volume, ran the real worker and observed status `running`, attempts `0`, and no recorded retry error after failure.

**Hardware/cost consequence:** An inaccessible or slow tree can abort a batch, leave a claimed item outside normal retry selection, and continue consuming metadata I/O after the caller reports a timeout. Even if a later stale repair re-enqueues it, accounting is delayed and repeated walks can overlap.

**Recommended change:** Scope item processing in an inner async Result block so all errors reach release/backoff logic. Add reclaimable leases and attempt budgets. Bound blocking-walk concurrency and use cooperative cancellation or filesystem counters; report partial/error measurements explicitly.

**Acceptance check:** Inject permission errors, disappearing files and slow enumeration. The item must return to retry or terminal failure, other items must progress, and timed-out work must not accumulate background scans.

### P13. Snapshots and forks materialize whole trees instead of shared deltas

**Priority:** P2. **Evidence level:** confirmed algorithm; physical-copy cost is filesystem-dependent.

[src/http/handlers.rs:13850](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/http/handlers.rs#L13850) calls the recursive copy helper. Snapshot copies the visible rootfs; fork then copies that snapshot again into a child. The helper ([src/utils/filesystem.rs:219](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/utils/filesystem.rs#L219)) uses `fs::copy` per file without an explicit portable reflink/snapshot contract or hard-link preservation.

**Hardware/cost consequence:** A branch can require two traversals and copies of the merged image, not just changed data. Filesystem/library behavior may optimize individual copies on some hosts, so physical duplication must be measured; there is still full namespace traversal and no explicit shared lineage-storage representation.

**Recommended change:** Prefer immutable base plus writable snapshot/delta references, or filesystem-native snapshots/reflinks with explicit capability checks. Preserve sparse extents and hard links; retain base leases while descendants depend on them. Exclude guest pseudo-filesystems and unrelated mounts by policy.

**Acceptance check:** Create many branches from a large base with small writes. Measure incremental allocated bytes, metadata operations, p99 snapshot latency and dependency-safe deletion; do not use apparent file size as physical savings.

### P14. Snapshot API deletion loses retry ownership; reclamation depends on a separate host janitor

**Priority:** P1. **Evidence level:** confirmed delete error handling; external reclamation exists.

[src/http/handlers.rs:14780](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/http/handlers.rs#L14780) deletes the database record and ignores `remove_dir_all` errors. Snapshot/fork creates directories before later database writes that can fail. `expires_at` is persisted. A separate host janitor does implement expiry/orphan cleanup ([scripts/ops/quilt-host-janitor.sh:257](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/scripts/ops/quilt-host-janitor.sh#L257)), so it would be incorrect to claim no snapshot GC exists. Installation and timer health are operational dependencies, and its keep-count policy can retain expired candidates.

**Hardware/cost consequence:** Failed deletes and failed creations can leave untracked trees. The API does not reliably establish reclamation on success; later cleanup depends on the external janitor. At scale, repeated branching or permission failures can reduce usable disk between cleanup runs or when the timer is absent/unhealthy.

**Recommended change:** Use durable delete intents/tombstones and operation-owned staging directories. Reclaim before final record removal; retry failures. Implement pin/lineage-aware expiry and startup orphan reconciliation. Keep metrics for retained, pending-reclaim and orphan bytes.

**Acceptance check:** Inject failure after copying, before record insertion, and during deletion. Restart. All artifacts must remain attributable and either recover or be reclaimed. Expired unpinned snapshots must free bytes without breaking live descendants.

### P15. Heavy snapshot/fork filesystem work runs directly inside async tasks

**Priority:** P2. **Evidence level:** confirmed execution-model defect.

[src/http/handlers.rs:13934](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/http/handlers.rs#L13934) spawns an async task, but directly invokes synchronous tree copying and size walking inside it. Fork/clone paths also call the synchronous helper across async request/operation flows.

**Hardware/cost consequence:** An async task does not make filesystem traversal asynchronous. Large or concurrent copies can occupy Tokio workers, slowing unrelated admission, readiness and control operations while also saturating storage.

**Recommended change:** Route operations through a bounded blocking/I/O executor with durable queue ownership and byte-weighted concurrency. Acquire admission for temporary amplification before copying; expose progress and cancellation behavior.

**Acceptance check:** Snapshot large trees concurrently while measuring API, heartbeat and exec latency. Bound active copy jobs and transient bytes; unrelated requests must remain responsive under slow-disk faults.

### P16. Snapshot consistency and copy fidelity exceed what the implementation establishes

**Priority:** P1 for consistency correctness. **Evidence level:** confirmed source gap.

[src/http/handlers.rs:13796](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/http/handlers.rs#L13796) accepts app-consistent mode, but snapshot work copies a running directory without a visible application quiesce, freezer or atomic filesystem snapshot. [src/utils/filesystem.rs:219](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/utils/filesystem.rs#L219) skips walk errors and does not preserve hard-link topology, ownership/xattrs or all special-file semantics.

**Hardware/cost consequence:** A failed or inconsistent snapshot can still appear successful, wasting stored bytes and causing restore failures. Lost hard links can amplify allocation; multi-file state copied over time is not a point-in-time application checkpoint.

**Recommended change:** Implement actual quiesce/atomic capture or reject unsupported consistency modes. Treat traversal errors as failures. Define and test ownership, modes, xattrs, links, sparse files and mount boundaries as part of snapshot storage format.

**Acceptance check:** Snapshot a concurrently updated database and metadata-rich filesystem. Restore and run application integrity checks. Failure to preserve required metadata or consistency must prevent publication.

### P17. Cold serverless allocation checks max_instances before a separate unbounded reservation step

**Priority:** P1. **Evidence level:** confirmed check-then-create race in inspected pool path.

[src/sync/pool.rs:109](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/pool.rs#L109) reads total pool count, then awaits container creation. [src/sync/functions.rs:1727](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/functions.rs#L1727) inserts a warming row later without rechecking the max inside that transaction.

**Hardware/cost consequence:** Concurrent cold invocations can each observe capacity below max_instances, then allocate too many containers before reconciliation trims overflow. This consumes memory, disk and startup bandwidth during bursts and is separate from safe atomic acquisition of an existing warm container.

**Recommended change:** Reserve a warming slot atomically before creating runtime resources. Count ready, busy, warming and in-flight reservations together; release via lease on failure. Add a host/tenant budget for aggregate warm capacity across functions.

**Acceptance check:** Race cold requests with max_instances=1 and inject creation failure/restart. Exactly one slot may allocate; others queue or fail according to policy. Orphaned slot and runtime cleanup must be deterministic.

The deeper pass used the actual FunctionManager and SQLite schema: two callers both read an empty pool, then both added an instance with `max_instances=1`; observed total was two. This reproduces the manager-level interleaving, not two complete HTTP requests, and strengthens the check/reservation diagnosis above.

### P18. Registry/blob paths buffer complete layers and repeat full-content reads

**Priority:** P2. **Evidence level:** confirmed source amplification; benchmark required.

[src/registry/client.rs:358](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/registry/client.rs#L358) collects the entire HTTP body and converts it to Vec. Pull code verifies then persists full buffers; cached pulls read whole blobs. [src/image/store.rs:112](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/image/store.rs#L112) calls `get_blob`, which reads the whole file; image rootfs preparation reads blobs again before extraction.

**Hardware/cost consequence:** Memory scales with concurrent layer bytes, not merely a small streaming window. Repeated reads and validation passes compete with tenant page cache and disk traffic. Per-pull concurrency limits do not establish a global byte budget across simultaneous pulls.

**Recommended change:** Stream to unique staged files with incremental verification and one atomic publish. Stream decompression from verified file descriptors; use a global byte-weighted pull/extract budget. Reuse trusted immutable metadata under an explicit verification policy without weakening artifact verification.

**Acceptance check:** Pull several large images concurrently and measure peak RSS, host pressure, bytes read and p99 launch time. Corrupt/truncate downloads and verify none publish. Bound memory independently of layer size.

### P19. Cgroup finalization omits intended swap/PID tightening and lacks a reclaim/locality policy

**Priority:** P2. **Evidence level:** confirmed finalization omissions; broader tuning is workload-dependent.

[src/daemon/cgroup.rs:174](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/cgroup.rs#L174) skips the branch containing `memory.swap.max=0`; [src/daemon/cgroup.rs:357](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/cgroup.rs#L357) applies memory.max but does not return to that swap branch or tighten the initialization PID floor. On v1, initialization skips memory cgroup creation and finalization only attempts a file write. Live resize uses host pressure, not a requested-byte reservation ([src/daemon/elasticity.rs:70](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/elasticity.rs#L70)).

**Hardware/cost consequence:** Configured policy and effective kernel behavior can diverge. There is no explicit memory.high/oom.group or NUMA/cpuset policy here, so pushing density without measuring reclaim, swap and locality risks latency cliffs. A 4-GiB default limit is a cap, not 4 GiB of preallocated RAM; it must not be multiplied into a false RSS claim.

**Recommended change:** Unify initial/final/runtime application with verified effective values. Make swap, PID, reclaim and CPU-burst policy explicit. Reserve resize deltas atomically. Add topology-aware placement only for measured classes that benefit, keeping shared-core pools flexible.

**Acceptance check:** Read effective kernel limits after launch/resize on v1/v2 supported hosts. Exercise memory pressure, swap and OOM isolation beside latency-sensitive tenants; compare p99 latency and useful work per host.

The real Linux cgroup-method probe requested 128 MiB, 50% CPU and 64 PIDs. After finalization it observed `memory.max=134217728`, `cpu.max="50000 100000"`, `memory.swap.max="max"`, `pids.max=512`. This confirms effective swap/PID values in the extracted methods on cgroup v2; deployment-level parent cgroups can further constrain them.

### P20. Janitor can delete a newly created snapshot before its database record is inserted

**Priority:** P1. **Evidence level:** reproduced using the exact orphan-cleanup shell function in an isolated temp tree.

[scripts/ops/quilt-host-janitor.sh:239](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/scripts/ops/quilt-host-janitor.sh#L239) deletes every snapshot directory without a row, with no age or in-flight-operation check. Snapshot creation copies into its final snapshot path before inserting the row ([src/http/handlers.rs:14057](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/http/handlers.rs#L14057)). The preserved shell probe creates a fresh in-flight directory, supplies an empty DB result and confirms the function deletes it.

**Hardware/cost consequence:** A background disk-saving operation can destroy an active snapshot or fork copy. This produces failed work, retry I/O and possible publication of incomplete artifacts rather than predictable reclamation.

**Recommended change:** Create operation-owned staging outside the published snapshot namespace; atomically publish only with durable ownership. Give orphan reconciliation a lease/grace period and require that no live operation owns the path. Keep cleanup and application lifecycle in one ownership protocol even if they run in separate processes.

**Acceptance check:** Run janitor at every snapshot creation failpoint, including a deliberately slow copy. No live/staging tree may disappear. Kill the creator, expire its lease and verify abandoned data is reclaimed.

## Quilt VM findings

### V01. VM placement admits nodes with fully committed CPU and RAM

**Priority:** P1. **Evidence level:** reproduced using extracted production placement engine.

[crates/vmm/src/runtime/placement.rs:57](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/runtime/placement.rs#L57) compares each request with total maxima. Active CPU and memory affect score only. The production control plane uses this engine ([crates/vmm/src/control_plane.rs:4428](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/control_plane.rs#L4428)); worker admission rechecks storage but not remaining CPU/RAM ([crates/vmm/src/daemon.rs:1405](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/daemon.rs#L1405)).

**Hardware/cost consequence:** The probe admits a 2-vCPU/2-GiB VM onto an 8-vCPU/8-GiB node whose full 8 CPUs and 8 GiB are already committed. This is uncontrolled overcommit rather than a declared oversubscription policy; it can push the host into severe memory pressure.

**Recommended change:** Reserve queued/starting/running resource commitments atomically at submission and worker admission. Deduct host memory, runner overhead and safety reserves. Make CPU oversubscription explicit per service class. Revalidate stale node reports before committing, and release through a durable lifecycle.

**Acceptance check:** A full node must reject without an intentional configured policy. Race admissions, queued launches, restart/recovery and rescheduling; capacity may never be allocated twice.

### V02. Placement score mixes unnormalized units and favors spreading over consolidation

**Priority:** P2. **Evidence level:** reproduced using extracted placement engine.

[crates/vmm/src/runtime/placement.rs:134](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/runtime/placement.rs#L134) adds free memory MiB and free storage MiB to CPU, cache bonuses and queue terms. Bigger free capacity wins. A probe shows only 4 GiB of additional allocatable disk outweighs both the 1,000 warm-cache and 2,000 exact-image bonuses.

**Hardware/cost consequence:** Disk-size differences can dominate CPU balance and image locality. More empty hosts win over partly used fitting hosts, so the policy cannot intentionally consolidate workloads or minimize per-host base-image replication and idle power. Spreading may still be appropriate for some SLO/failure policies; the issue is implicit units and priorities.

**Recommended change:** Filter hard feasibility first, then score normalized residuals or use best-fit/decreasing with workload classes. Make consolidation versus spreading explicit; apply failure-domain rules before density preference. Estimate transfer/extraction cost in a comparable normalized term.

**Acceptance check:** Replay a heterogeneous arrival trace. Compare admitted workload count, stranded CPU/RAM/storage, image replication, cold-start p99, power and failure-domain constraints against the current policy.

### V03. Disk admission compares reservations with total-minus-reserve, not operation-sized free space

**Priority:** P1. **Evidence level:** reproduced placement omission; confirmed worker formula.

[crates/vmm/src/runtime/placement.rs:67](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/runtime/placement.rs#L67) does not use disk_free_mb. Worker [crates/vmm/src/daemon.rs:1034](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/daemon.rs#L1034) compares reservations to total capacity less min-free; `ensure_storage_headroom` only asks whether current free is below a fixed floor. [crates/vmm/src/host/storage/mod.rs:217](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/storage/mod.rs#L217) collapses cache and instance filesystems into one bottleneck report.

**Hardware/cost consequence:** A request can pass while its physical materialization needs more free bytes than exist, especially with cache/log/snapshot/other-host consumers. Conversely, charging every VM `2 × logical image size + 1 MiB` can strand space on reflink/sparse hosts. A single selected filesystem total is not an accurate multi-filesystem capacity vector.

**Recommended change:** Track logical writable ceilings, current allocated bytes, shared base bytes, snapshot/log overhead and operation peak separately. Reserve by backing filesystem, including staging amplification. Check current free against incremental demand plus a safety floor; account for already-reserved but unmaterialized demand without double-counting resident bytes.

**Acceptance check:** Test dense, sparse and reflink-capable disks, separate cache/runtime mounts, external disk consumption and concurrent launches. No ENOSPC should occur after successful admission under the declared allocation model.

### V04. Private disk cost depends on reflink support; fallback scans the full logical image

**Priority:** P2. **Evidence level:** confirmed source behavior; savings depend on filesystem.

[crates/vmm/src/host/storage/overlay.rs:80](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/storage/overlay.rs#L80) hard-links the root to the base if possible. Private disk materialization calls [crates/vmm/src/security/permissions.rs:158](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/security/permissions.rs#L158), which tries Linux FICLONE then reads the source in chunks, skipping all-zero writes. Reservation remains based on twice provenance size ([crates/vmm/src/runtime/storage.rs:10](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/runtime/storage.rs#L10)).

**Hardware/cost consequence:** VM already has meaningful sharing and sparsity support; it is not universally making full physical copies. On a non-reflink filesystem, though, launch scans the entire logical image, including holes, and duplicates nonzero data. Cross-filesystem root hard-link failure adds another copy. Huge sparse images can be cheap in bytes but expensive to scan.

**Recommended change:** Expose and validate actual hard-link/reflink/sparse-fallback mode. Keep compatible roots on an intentional storage tier; use SEEK_DATA/SEEK_HOLE or equivalent extent-aware fallback where supported. Consider a real block-delta backing design only if measured fallback cost justifies its added complexity.

**Acceptance check:** Benchmark launch bytes read/written, duration, allocated blocks and failure cleanup on chosen filesystems. Verify base immutability, private writes and crash durability; never replace private writable disks with unsafe writable hard links.

### V05. Block I/O is synchronous, single-queue, and serialized by a device mutex

**Priority:** P2. **Evidence level:** confirmed data-path architecture; throughput impact requires KVM benchmark.

[crates/vmm/src/host/runner.rs:3362](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L3362) contains one queue; [crates/vmm/src/host/runner.rs:3784](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L3784) drains requests inline and [crates/vmm/src/host/runner.rs:3847](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L3847) blocks on flush. Device state is `Arc<Mutex<...>>` and I/O processing is reached through KVM exit handlers.

**Hardware/cost consequence:** One slow disk request or flush can hold device state and delay the vCPU handling it. Aggregate NVMe parallelism is not automatically translated into one VM’s useful throughput. Many VMs can still create parallel I/O across separate devices; this is not a claim of one global fleet lock.

**Recommended change:** Measure before redesigning. Evaluate bounded async workers or io_uring, request batching and multiple queues with proper ownership. Preserve flush ordering, barriers, error reporting, fairness and snapshot/recovery semantics.

**Acceptance check:** Run random/sequential read/write and fsync workloads at varied queue depths with noisy neighbors. Measure guest p99, host CPU/IOPS, mutex contention and useful completed operations per host.

### V06. Block descriptors allocate/copy buffers and each completed request pulses an interrupt

**Priority:** P2. **Evidence level:** confirmed source work amplification.

[crates/vmm/src/host/runner.rs:3909](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L3909) allocates per descriptor, reads into a temporary buffer and copies into guest memory. Writes copy guest memory into a new buffer. Queue completion calls `pulse_irq_line` for each request ([crates/vmm/src/host/runner.rs:3795](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L3795)).

**Hardware/cost consequence:** High IOPS create allocator and memory-copy traffic plus interrupt/ioctl overhead before NVMe bandwidth is exhausted. This consumes CPU otherwise available for additional guests.

**Recommended change:** Use bounded reusable buffers or validated scatter/gather views, avoid unnecessary copying where safe, and batch notifications when negotiated semantics allow. Keep strict bounds and descriptor validation; host memory safety must not be exchanged for speed.

**Acceptance check:** Profile allocation count, copied bytes, KVM exits and interrupt/ioctl rate per completed I/O. Compare small-block p99 and host CPU at equal correctness and fairness.

### V07. Guest discard/write-zeroes is not implemented in the block protocol

**Priority:** P2. **Evidence level:** confirmed feature gap.

[crates/vmm/src/host/runner.rs:229](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L229) and the block feature/request dispatch advertise/handle block-size, flush, reads/writes and ID, not discard/write-zeroes. Unsupported request types return UNSUPP.

**Hardware/cost consequence:** Deleting data inside a guest filesystem does not inherently return the private image’s allocated extents to the host. Long-lived write/delete churn can grow physical storage even with sparse or reflink initialization.

**Recommended change:** Implement negotiated discard and write-zeroes with correct sparse-hole/reflink behavior, ranges, alignment, durability and capability checks. Track actual reclaimed extents and guarantee shared bases remain immutable. Until then, budget dirty lifetime growth and provide an explicit offline compaction path if needed.

**Acceptance check:** Write and delete large guest files, run fstrim, then compare host allocated extents. Test reflink sharing, zero-read semantics, snapshots and crash recovery; space must reclaim without corruption.

### V08. Runner launch has no per-VM cgroup/resource envelope in the inspected runtime

**Priority:** P1 before aggressive multitenancy. **Evidence level:** confirmed source gap; deployment-wide external limits unknown.

[crates/vmm/src/host/executor.rs:233](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/executor.rs#L233) spawns the runner directly. No cgroup assignment, CPU weight/quota, I/O weight or memory envelope was found in the host runner/executor/admission path. Guest RAM mapping size constrains guest address space but does not establish an envelope for all host-side work.

**Hardware/cost consequence:** vCPU count is not CPU fairness, and guest RAM is not total host RSS. Runner/device buffers, thread stacks, page cache, console queues and execution helpers consume additional resources. External systemd limits may exist but were not supplied as live host evidence.

**Recommended change:** Create a verified per-VM cgroup before runner execution, account host overhead, and place helper processes under the appropriate ownership boundary. Add class-specific CPU/I/O policy and a host reserve. Enforce memory commitments independently of kernel overcommit behavior.

**Acceptance check:** Stress guest CPU, block/network traffic and console/exec activity alongside neighbors. Verify cgroup membership, bounded overhead and cleanup on startup failure and daemon restart.

### V09. Memory mapping supports COW restore, but has no explicit NUMA/reclaim policy

**Priority:** P3. **Evidence level:** confirmed implementation scope; benchmark opportunity.

[crates/vmm/src/host/runner.rs:727](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L727) maps ordinary guest RAM; file-backed mappings use MAP_PRIVATE and can share clean snapshot pages until dirtied. No host NUMA placement, affinity, balloon device or explicit huge-page policy was found in the inspected host paths.

**Hardware/cost consequence:** Snapshot COW is an existing benefit worth preserving. Large multi-socket machines may suffer remote-memory access or uneven memory use; idle guest RAM cannot be deliberately reclaimed through a balloon contract here. Huge pages can help some workloads but can also increase fragmentation and memory waste.

**Recommended change:** Measure NUMA locality, page faults, page-table overhead, dirty COW growth and guest working sets. Offer topology-aware dedicated classes and a separately designed reclaim mechanism where justified. Avoid cross-tenant memory deduplication as a blanket density shortcut.

**Acceptance check:** Compare default versus tuned policy on actual multi-socket hardware at equal memory commitment and guest latency SLO. Quantify resident/private/shared memory over time; do not equate virtual mapped memory with committed physical RAM.

### V10. Idle runner sockets poll frequently, while console logging and input queues are unbounded

**Priority:** P2. **Evidence level:** confirmed source overhead; fleet effect needs measurement.

[crates/vmm/src/host/runner.rs:1871](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L1871) retries accept with 50-ms sleeps; console/control listeners use 25-ms sleeps. [crates/vmm/src/host/runner.rs:1936](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L1936) writes and flushes console output on each broadcast. Control input accumulates in VecDeque and console clients are retained in a Vec without a shown byte/client budget.

**Hardware/cost consequence:** Each active 25-ms polling loop can wake around 40 times/sec while idle; aggregate overhead scales with enabled loops and VMs. Console-heavy guests consume disk and lock time, and queued input/clients can add host memory outside guest RAM. Flush here is not necessarily durable fsync, but it is repeated synchronous work.

**Recommended change:** Use readiness-driven accept/reactor paths and bounded queues/client counts, with explicit backpressure. Add per-VM console log rotation/byte limits and batch output. Keep diagnostic usefulness while budgeting its cost.

**Acceptance check:** Measure wakeups/context switches, idle CPU and RSS per 100/1,000 guests, then stress console and control clients. Disk use and queue memory must remain bounded, and inactive guests should approach event-driven idle behavior.


## Additional Prod findings from the Linux verification pass

### P21. Idle log pipes consume the shared blocking pool

**Priority:** P1. **Evidence:** reproduced through the actual Prod runtime routine on Linux.

Every stdout/stderr capture calls `spawn_blocking` and then blocks in `BufReader::lines()` for the lifetime of the open pipe: [src/daemon/runtime.rs:222](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/runtime.rs#L222). Startup installs two readers per container. The application uses the ordinary Tokio main runtime, with no application blocking-pool override found: [src/main.rs:322](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/main.rs#L322). Tokio's usual default limit is 512 blocking threads; the exact effective build/runtime setting should be recorded on deployed hosts.

The additional test invoked the real capture routine with four idle pipes on a runtime whose blocking pool was deliberately limited to four. An unrelated blocking task could not complete within 150 ms; after the pipe writers were closed it completed. This demonstrates the mechanism without pretending to launch 256 real containers. Two lifetime readers per container mean roughly 256 containers could occupy a 512-thread pool, before other blocking work. This is a contention point, not an exact maximum-container benchmark: streams can close, other consumers share the pool, and workloads differ.

**Hardware consequence:** hundreds of host threads and stack reservations are paid for idle guests; queued filesystem and other blocking work can suffer starvation. Host daemon memory/threads also sit outside individual guest accounting. Increasing the pool only moves the ceiling and raises host overhead.

**Change:** use nonblocking pipe descriptors registered with an async readiness mechanism, drain with byte budgets, and supervise reader cancellation on exit/delete. Reserve any genuinely blocking work for a separate bounded executor. Publish reader count, queued work and capture lag.

**Acceptance:** thousands of idle open streams should not create thousands of blocked OS threads. A slow or silent guest must not delay unrelated image/storage work; cancellation must close descriptors and release tasks.

### P22. Log retention is bounded in SQLite but unbounded in daemon memory and line size

**Priority:** P1. **Evidence:** reproduced using actual `Container::add_log` and actual log capture.

[src/daemon/runtime.rs:323](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/runtime.rs#L323) pushes into an unbounded vector. The capture channel's 1,024-item bound limits strings, not their bytes, and `lines()` accepts an arbitrarily long line. Each received line is formatted/cloned into the container's memory before DB batching. DB retention and the channel therefore do not establish an RSS bound. Existing batching is useful and should be preserved; this is not a claim that every stdout line causes its own transaction.

The actual-crate tests retained 20,000 lines / 2,560,000 payload bytes and accepted one 2 MiB line (2,097,161 bytes after prefixing). Those are small reproductions, not stress or exhaustion tests. Buffer capacity, allocator overhead and duplicate copies are additional costs. Idle streams also run 250-ms flush timers, about eight timer ticks per second per container across stdout/stderr even when there is nothing to flush.

**Change:** use a ring bounded by total bytes and line count; cap/chunk input lines before allocation; bound queued bytes across all streams; expose truncation/drop counts. Arm flush deadlines only while a batch exists. Decide log retention and tenant charging explicitly; a guest's log flood must not silently consume uncharged daemon RAM.

**Acceptance:** feed long newline-free output, many small lines and a slow DB. Measure a finite daemon-memory plateau and fair progress for quiet neighbors. Deletion must release buffers and reader tasks.

### P23. Each minit polls at 10 ms and streaming exec has an unbounded output queue

**Priority:** P2. **Evidence:** confirmed active source path; density and RSS impact require benchmarks.

The container init loop accepts at most one connection, reaps children, then sleeps 10 ms unconditionally: [src/minit/main.rs:294](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/minit/main.rs#L294). A request creates a new worker thread and thread-creation failure panics via `expect`. The streaming exec handler uses an unbounded standard mpsc channel: [src/minit/main.rs:1129](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/minit/main.rs#L1129). Reader threads can keep encoding output into frames while the socket-writing thread is stalled by a slow client. Subsequent input-frame line reads also need a separate size budget from the bounded initial request.

**Hardware consequence:** approximately 100 idle wake opportunities per second per minit, or 100,000 at 1,000 containers, before daemon monitors and log timers. These are source-derived timer rates, not measured CPU utilization. The 10-ms accept pacing also implies an approximate 100-accept/s loop ceiling before work overhead; actual arrival bursts/backlog behavior must be measured. Concurrent exec adds several OS threads per session and a potentially growing output queue.

**Change:** block on socket/signal/child events, drain ready accepts fairly, use a bounded worker budget and byte-bounded output backpressure, and return an explicit overload error instead of panicking. Preserve process-group signal forwarding and zombie reaping correctness. The separate terminal manager already has a bounded ring; do not replace its good behavior with another unbounded transport.

**Acceptance:** compare idle CPU/context switches at 10/100/1,000 containers; saturate exec while a client stops reading; verify bounded RSS, responsive signals, complete child reaping and fair service across sessions.

### P24. Container-upload shaping and egress accounting use the opposite packet direction

**Priority:** P1. **Evidence:** reproduced with real Linux veth traffic and the exact configured TBF command.

[src/icc/network/bandwidth.rs:11](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/icc/network/bandwidth.rs#L11) says upload from container but installs a root qdisc on the **host** end of the veth. Host-end transmit goes toward the guest. The method named ingress/download reverses the same viewpoint. [src/icc/network/egress_tracking.rs:44](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/icc/network/egress_tracking.rs#L44) feeds that qdisc counter into periodic snapshots and tenant quota updates. Default limiting is zero/unlimited; a configured limit is attempted nonfatally in session setup. A limiter's absence does not create a trustworthy upload counter.

On isolated Linux namespaces at 4 Mbit/s, with the production 256 KiB burst and 50-ms latency settings, a 2,097,152-byte guest upload took 0.0193 s while the host-root counter rose only 1,898 bytes. The corresponding download took 3.9395 s and the counter rose 2,193,418 bytes. Payload and qdisc bytes differ because protocol/ACK overhead is included; the experiment establishes direction, not Internet throughput or billing precision.

**Hardware/cost consequence:** configured guest-upload isolation misses the intended direction; guest downloads can be throttled instead, and supposed egress usage can account for the wrong traffic. Shared NIC pressure and tenant economics cannot be tuned from this metric safely.

**Change:** define counters from the guest's perspective and enforce at the correct egress hook or host ingress/IFB/BPF path. Use independent robust interface counters for accounting, with reset/epoch handling, rather than requiring a shaping qdisc to exist. Decide how local/bridge traffic versus billable external traffic is classified.

**Acceptance:** transfer known bytes each way with limiting both on and off, restart interfaces and daemon, test concurrent flows/offloads, and prove the charged direction and reset behavior. Policy installation failures must be visible and follow an explicit fail-open/fail-closed contract.

### P25. Address allocation scans the subnet under the writer, and per-node CIDRs impose a separate ceiling

**Priority:** P2. **Evidence:** exact SQL executed with the production partial unique index; deployment-dependent capacity limit.

[src/sync/network.rs:768](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/network.rs#L768) uses a recursive CTE to enumerate every candidate, filters allocated addresses and sorts by a cursor-wrap expression before `LIMIT 1`. This occurs inside the allocation transaction. SQLite's plan uses a temporary ORDER BY b-tree: the cursor does not turn this into a bounded next-free lookup.

The preserved in-memory SQLite experiment evaluated roughly 3,080,080 VM instructions for an empty /16 and 11,920 for an empty /24. Observed medians on this Mac were 23.6 ms and 0.093 ms respectively; /16 at 95% occupancy was 32.2 ms. These are algorithm diagnostics on synthetic data, not predicted production latencies. The cost matters because other lifecycle mutations share a single writer.

The allocator excludes network, gateway and broadcast, leaving 253 addresses for a /24 or 65,533 for a /16. Cluster per-node CIDR choices can therefore constrain networked-container density far below the nominal 1,000-row cap even if hardware is idle. Not every deployment uses /24, and this does not limit non-networked workloads identically.

**Change:** maintain transactional free ranges/bitmap or indexed allocated-successor gaps; avoid sorting a full address space for each create. Preserve the partial unique constraint and rollback behavior. Publish remaining local addresses alongside CPU/RAM/storage and reject/reschedule before doing image work. Size node CIDRs and routing policies from intended density rather than a generic Kubernetes-style convention.

**Acceptance:** compare empty, fragmented and 95%-full ranges with concurrent creates/deletes; verify no duplicate IPs, efficient wraparound, restart recovery and predictable latency on the serialized writer.

### P26. Per-container monitoring and raw metrics amplify the single database writer

**Priority:** P2. **Evidence:** confirmed source behavior and arithmetic; no fleet throughput claim.

Each live monitor checks at one-second cadence and performs a container-info lookup plus an error-to-running conditional UPDATE even for an already healthy process: [src/sync/monitor.rs:288](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/monitor.rs#L288) and [src/sync/monitor.rs:713](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/monitor.rs#L713). The UPDATE changes no row when healthy, but still enters the SQL write path. Heartbeats are separately rate-limited; the recovery UPDATE is not. There is also a runtime child-status loop, so responsibilities should be consolidated before adding another monitor.

The HTTP service starts raw metrics collection every ten seconds: [src/http/server.rs:115](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/http/server.rs#L115). History retention is seven days with daily cleanup: [src/sync/service_runner.rs:214](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/service_runner.rs#L214). For 1,000 continuously sampled containers that is 8.64 million history samples/day and 60.48 million/seven days, potentially nearly another day's accumulation before cleanup. This counts rows only; actual bytes, WAL amplification and index cost are unmeasured. The read-eight/write-one WAL policy is deliberate; increasing writer connections does not fix SQLite write serialization.

**Change:** avoid unconditional repair writes on healthy ticks, cache immutable monitor metadata, and batch liveness transitions with generation fences. Collect at a cadence appropriate to product needs, keep a bounded high-resolution window and roll up older data. Budget telemetry writes/retention separately from lifecycle operations. Synchronous proc/cgroup reads inside async futures are not parallel merely because `buffer_unordered` is used; move blocking collection to a bounded collector if measurements justify it.

**Acceptance:** at target density record lifecycle p99, writer wait time, rows/sec, WAL growth, retention-delete duration and background CPU. Monitoring must remain bounded and detect exits promptly under DB pressure; retention must not monopolize the writer.

### P27. Exclusive GPU reservations survive stopped containers; partitioning is an explicit policy opportunity

**Priority:** P2. **Evidence:** confirmed reservation semantics; potential savings depend on workloads and supported GPU hardware.

GPU selection excludes every device with an assignment row: [src/sync/gpu.rs:327](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/gpu.rs#L327). Assignment ownership is tied to the container row with ON DELETE CASCADE: [src/sync/schema/migrations.rs:1658](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/sync/schema/migrations.rs#L1658). Stop/exit does not delete the row. Available-device selection and insertion occur in the serialized writer transaction; this audit does **not** claim a demonstrated GPU double-allocation race just because there is no standalone unique GPU index.

**Hardware consequence:** a stopped container can keep an entire expensive GPU unavailable. This can be intentional restart reservation, so releasing it silently would change the product contract. Current whole-device accounting cannot optimize partial demand or distinguish durable reservation from live execution.

**Change:** expose explicit guaranteed-versus-reclaimable GPU reservation classes, idle expiry and restart reacquisition behavior. Measure GPU duty cycle and memory demand. Where the model/driver supports it, evaluate MIG or an established isolation/partition scheme with topology-aware placement; ordinary time sharing is not a substitute for memory isolation. Charge reserved idle capacity or release it under an agreed policy. Keep PCI/NUMA locality with the selected host CPU/memory in the placement vector.

The repo invokes an external qgpu helper. Its internal memory scheduling, DMA and device isolation are outside these two repositories and remain a named verification boundary. The wrapper also needs a timeout/output budget around synchronous helper execution before it can be trusted during burst allocation.

**Acceptance:** stop/restart/delete/error/reconcile cases must yield the declared reservation behavior, including vanished devices and failed helpers. Validate concurrent requests and actual GPU accounting on representative hardware before promising increased GPU density.

### P28. Disk-throughput telemetry measures the init PID rather than the container workload

**Priority:** P2. **Evidence:** confirmed source scope mismatch.

[src/daemon/metrics.rs:251](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/metrics.rs#L251) reads `/proc/<pid>/io` using the container PID tracked by the runtime. That PID is the init/minit process; live descendants doing file I/O are separate processes. It is not an aggregate cgroup I/O counter. Linux can fold some waited-for child accounting into parent figures, which still does not produce a current complete descendant view. CPU and memory file-read failures also frequently leave default-zero metrics: [src/daemon/metrics.rs:90](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/src/daemon/metrics.rs#L90).

**Consequence:** apparent low disk activity can coexist with a busy NVMe, undermining packing, noisy-neighbor diagnosis and the choice of I/O budgets. A missing cgroup or permission problem can look like an idle workload. This is separate from filesystem-capacity metering in P09–P12: fixing one does not fix the other.

**Change:** use cgroup v2 `io.stat`/pressure and a correctly scoped cgroup identity; expose unavailable/stale metrics explicitly. Keep logical tenant bytes, physical allocated blocks, and actual device I/O as different measurements. Include host daemon/image/snapshot I/O in the host reserve because it may occur outside tenant cgroups.

**Acceptance:** keep minit idle while a descendant writes/reads and forks more workers; compare aggregate metrics with controlled I/O and host device counters. Missing/deleted controllers must produce an observable invalid sample rather than a credible zero.

### P29. Snapshot cleanup can delete files after a concurrent pin preserves the row

**Priority:** P1. **Evidence:** reproduced with the exact production cleanup/candidate functions and real SQLite, with a deterministic concurrent-pin interleaving.

The janitor selects old unpinned candidates, moves the snapshot tree to quarantine, and executes `DELETE ... WHERE id = ... AND pinned = 0`. It tests the sqlite3 process exit status, not the affected-row count. A pin committed after candidate selection makes the DELETE affect zero rows **successfully**; the shell then permanently removes the quarantined tree. See [scripts/ops/quilt-host-janitor.sh:257](https://github.com/ariacomputecompany/quilt-cloud/blob/7dddc9b7a21455abc0bc464195d34a3243f9903d/scripts/ops/quilt-host-janitor.sh#L257).

`prod-snapshot-pin-race.sh` retains the actual candidate and cleanup functions. Its DB wrapper commits a pin immediately after the candidate query, representing a valid concurrent API action. Result: `database_row_retained=true`, `pinned=true`, `snapshot_files_deleted=true`. This uses real SQLite and disposable files, not a production database. It is distinct from the pre-insert orphan race in P20: one loses an in-flight unregistered snapshot, the other loses a now-pinned registered snapshot.

**Change:** acquire a durable deletion claim transactionally against pin/reference generations before moving data. Define how pin requests interact with claimed deletion. Treat zero affected rows as a failed claim and restore safely; bind filesystem actions to the claim/generation and record durable retry state. Parent/descendant references need the same synchronization, not only a stale candidate query. Orphan cleanup must fail closed on database read errors.

**Acceptance:** interleave pin/unpin/new child/reference creation with selection, quarantine, DB mutation and crashes at every boundary. A successful pin must preserve readable data or return an explicit conflict; cleanup must converge without dangling rows or deleting a later generation.

## Additional VM findings from the Linux verification pass

### V11. Large guests map RAM over both virtio MMIO devices

**Priority:** P1. **Evidence:** two actual-crate probes, launch specification and x86 boot-map routine; no x86 KVM guest was booted in this audit.

[crates/vmm/src/host/kvm/machine.rs:33](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/kvm/machine.rs#L33) creates a single RAM slot starting at guest physical address zero and extending through requested memory. [crates/vmm/src/host/kvm/mmio.rs:22](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/kvm/mmio.rs#L22) places the devices at 0xd0002000 and 0xd0003000. Memory-region validation checks the RAM regions themselves but does not reject overlap with the MMIO layout. [crates/vmm/src/host/runner.rs:971](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/runner.rs#L971) declares ordinary RAM from 1 MiB to the guest top rather than reserving a device hole.

The real 4 GiB launch plan accepted one RAM slot covering **both** MMIO regions. The real e820 routine produced four entries and a RAM entry covering that range. This is a concrete address-layout contract defect affecting an ordinary large-memory request; it is not an estimate of when memory pressure occurs. With KVM, addresses registered as RAM do not provide the intended ordinary MMIO-exit behavior merely because another struct labels them devices.

**Change:** define one authoritative guest physical address map shared by RAM slots, devices, kernel/initrd placement, firmware/boot tables and restore validation. Reserve the MMIO hole, split RAM below/above it and account for the requested usable memory separately from the highest guest address. Validate every pair of regions and overflow before starting a runner.

**Acceptance:** boundary cases immediately below/at/above the first device, plus 4/8/16 GiB boots on x86 KVM. Assert disjoint maps, accurate usable RAM, working block/vsock I/O and consistent restore across the split. Until corrected, increasing per-VM memory can expose a correctness failure rather than improve hardware utilization.

### V12. A 24-bit network alias creates avoidable VM admission collisions

**Priority:** P2. **Evidence:** deterministic reproduction through the real TAP planner.

[crates/vmm/src/host/network.rs:105](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/network.rs#L105) derives a six-hex-digit alias, while the TAP device uses a wider identifier. The attach registry rejects an alias collision even when TAP names differ; kernel interface configuration occurs before the in-memory collision check: [crates/vmm/src/host/network.rs:180](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/network.rs#L180). No allocation/retry path for this alias conflict was found.

The actual planner produced alias `vm-37c594` for `audit-runtime-76` and `audit-runtime-4525`, with distinct TAP names `qvmtc5942ff2` and `qvmtc5945801`. The first repeated alias in that deterministic sequence appeared at plan 4,526. Those two must coexist for the attach conflict; this is not a hard limit at 4,526 VMs and historical deleted IDs need not stay reserved. Under an ideal uniform model the collision probability grows approximately as `1-exp(-n(n-1)/(2*2^24))`; production ID distribution and per-worker concurrency govern actual exposure.

**Change:** keep durable collision-resolved network allocation state, use sufficient identifier width, and validate ownership before kernel mutation. An informational alias should not create a stricter namespace than the actual device name unless a documented lookup requires it. Apply the same design review to Prod's truncated eight-character veth names, without asserting the identical observed pair or probability there.

**Acceptance:** inject repeated tokens/aliases, run concurrent attach/restart/delete, and verify unique ownership, retry and cleanup without disturbing another guest's interface.

### V13. Placement omits advertised architecture, local health and node tenant eligibility

**Priority:** P1. **Evidence:** real PlacementEngine probe plus control-plane/worker call tracing; deployment impact depends on node policy.

The engine filters scheduling state, heartbeat and capability flags but omits these advertised eligibility fields: [crates/vmm/src/runtime/placement.rs:37](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/runtime/placement.rs#L37). The actual probe accepted a node marked with another tenant, an unsupported architecture string and Unhealthy local-health state. The control-plane submission path supplies `list_nodes()` directly: [crates/vmm/src/control_plane.rs:4422](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/control_plane.rs#L4422). Worker admission checks execution-node ID, scheduling, provenance and storage; those checks are useful but do not make the placement engine's omitted fields effective: [crates/vmm/src/daemon.rs:1405](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/daemon.rs#L1405).

**Consequence:** an active/heartbeat-healthy node can still be the wrong hardware or fail a local-health policy. A node's optional tenant ownership cannot be assumed enforced just because the placement request has a tenant ID. This audit does not claim a demonstrated cross-tenant data disclosure; it identifies an eligibility contract that needs an explicit interpretation and enforcement. If node tenant metadata is informational, document that rather than implying dedicated-node isolation.

**Change:** build an explicit eligible-node predicate covering architecture/runner compatibility, local health, tenant/dedication policy, capabilities and topology; apply it consistently in initial placement, recovery and worker revalidation. Preserve scheduling state as the operational drain control, and establish how local-health degradation transitions to it.

**Acceptance:** mixed-architecture and dedicated/shared fleets, healthy heartbeat with unhealthy local state, draining transitions and recovery onto replacement nodes. No invalid choice should reach expensive image or runner preparation.

### V14. Launch queue snapshots do not provide bounded in-flight startup pressure

**Priority:** P2. **Evidence:** confirmed live enqueue/reconcile path; burst cost needs measurement.

The in-memory queue is a mutex-protected VecDeque with duplicate detection but no hard enqueue capacity: [crates/vmm/src/runtime/vm.rs:26](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/runtime/vm.rs#L26). Placement consults the last advertised queue depth/capacity, which is useful feedback but not an atomic slot reservation. A capacity of zero explicitly allows unbounded mode. [crates/vmm/src/host/supervisor.rs:297](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/host/supervisor.rs#L297) drains requests into a JoinSet; `max_items=0` means drain all, and control-plane worker admission invokes that form. Per-runtime locks prevent duplicate launch of the same VM, not concurrent launch across the node.

**Hardware consequence:** a burst can fan out image verification/copying, temporary disk growth, runner creation and memory setup faster than NVMe/CPU/RAM can absorb. A low queue depth after dequeue can hide many active startups. An error while joining returns early and drops other tasks, so cancellation/recovery ownership should be tested carefully; this report does not infer permanent orphaning solely from the JoinSet behavior. The launch-lock registry also grows with runtime IDs without a demonstrated prune path.

**Change:** atomically acquire queued and in-flight startup slots, with byte/CPU/device-weighted stage budgets rather than one generic count. Preserve durable operation ownership across cancellation and restart; process all results or explicitly cancel/compensate each claimed operation. Bound and prune per-runtime coordination state safely.

**Acceptance:** cold-image bursts and restart recovery with slow copies, launch failures and cancellation. Measure active preparations and peak temporary bytes; queue plus in-flight reservations must obey limits independently of heartbeat staleness.

### V15. Quota checks scan lifetime metering history behind a serialized repository lock

**Priority:** P2. **Evidence:** confirmed source scaling path; no production growth rate assumed.

[crates/vmm/src/runtime/platform/service.rs:168](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/runtime/platform/service.rs#L168) loads all tenant runtimes and all tenant meter records, then computes lifetime resource-seconds plus the last-minute invocation count in Rust. It is called during quota enforcement before runtime submission. [crates/vmm/src/runtime/persistence.rs:4133](https://github.com/ariacomputecompany/quilt-vm/blob/309f33cf999a0f39d1c8f95cf82ec0c61a0b222a/crates/vmm/src/runtime/persistence.rs#L4133) returns the complete history. The SQLite repository serializes access through one mutex-protected connection; enabling WAL does not create parallel reads inside that same mutex. No meter-history pruning path was found in the inspected tree.

**Hardware consequence:** a long-lived tenant's create/invoke path becomes proportional to accumulated history and allocates a vector of all those rows. DB size and lock hold time grow together. Active runtime storage accounting can additionally look up per-runtime provenance. This is avoidable control-plane work consuming CPU/RAM/IO that should support guest density.

**Change:** maintain transactional current reservations and durable cumulative aggregates; query a bounded timestamp range/index for rate windows. Separate immutable financial history from operational admission counters, with reconciliation and a defined archive/retention policy. Consider a small read pool or dedicated DB executor only after removing the full-history work; adding connections alone cannot fix linear materialization or SQLite write serialization.

**Acceptance:** replay the same small create at fixed active-runtime count with increasing historical records. Admission latency and temporary allocation should remain bounded, totals must reconcile exactly after replay/restart, and archival must preserve required accounting semantics.

## Existing strengths to preserve

Prod already attempts shared immutable bases with per-container writable OverlayFS layers. It also has an OCI content/layer store and a separate cleanup path for stale zero-reference layers and unreferenced blobs. These are useful foundations; the report does not propose replacing all of them with a new runtime. The important consolidation is one content identity, ownership protocol and accounting model across the fast-start, OCI and operational paths.

Prod storage measurement uses allocated filesystem blocks, deduplicates hard-linked inodes within a measurement, avoids following symlinks, and runs walks on a blocking pool. The remaining problems are path visibility, retained artifact coverage, retry/cancellation and physical-sharing semantics. Block counts cannot by themselves distinguish exclusive versus shared reflink extents across independently measured objects.

Prod cleanup has persisted task claiming and retries, and its container cleanup path attempts mount cleanup before rootfs deletion. It would be incorrect to characterize all cleanup as an unchecked recursive delete. Metrics are batched, a latest-value table exists, and historical metrics have a cleanup policy; optimizing storage monitoring should preserve these improvements.

The host janitor includes snapshot orphan/expiry cleanup, pin/parent filters, quarantine-based deletion, staged-release retention, journal caps and disk alerts. Deployment scripts install a timer. These reduce leakage when installed and healthy, but they do not fix races with live operations or replace enforcement at allocation time. The audit did not connect to production hosts to verify timer health.

VM storage already includes runtime-scoped artifact paths, locks, leases, maintenance, content verification and sparse/reflink-aware copying. Its hot image-load path avoids unconditional full verification until cached verification metadata becomes stale. File-backed guest restore uses private COW mappings. Preserve these facilities while correcting admission and adding incremental physical capacity accounting.

## Applying the same principles across both products

| Concern | Shared contract | Container implementation | VM implementation |
|---|---|---|---|
| Admission | Atomic, idempotent resource reservation tied to operation/runtime ID | Workload requests and cgroup policy | Guest commitments plus runner overhead |
| CPU | Class-specific sharing, ceilings, optional dedicated placement | cpu.weight/cpu.max and measured pressure | Runner/vCPU cgroup plus affinity when justified |
| RAM | Explicit host reserve, commitments, actual working set and headroom | Cgroup limits and verified descendants | Guest mapping commitment, COW dirtiness and host overhead |
| Base storage | Immutable content identity and restart-safe leases | OCI/base-image tree | Registered raw image/cache blob |
| Writable storage | Enforced logical ceiling plus physical extent accounting | Upper layer/project quota | Private image/delta and discard |
| Snapshots | Durable ownership, dependency graph, bounded operations and reclaim | Filesystem layer/snapshot contract | Disk plus VM-state snapshot contract |
| I/O | Weighted fairness and bounded background work | I/O controller and pull/copy queue | Runner device queues and host I/O policy |
| Placement | Hard fit first, then normalized packing/locality policy | Replace GPU-only ordinary placement | Correct resource filters and score units |

Share typed policy/accounting concepts where practical, but do not force identical storage implementations: OverlayFS trees and VM block images have different reclaim, crash-consistency and snapshot requirements. A VM having a configured vCPU count is not equivalent to a container having a CPU quota; resource classes must define what is guaranteed.

## Capacity and cost model

For each node, derive allocatable CPU, memory, byte/inode storage and I/O budgets from actual hardware and explicit host reserves. Memory commitment includes platform/runner overhead; do not rely on a pressure percentage alone. Count starting and queued work as reservations. Retained stopped disks still consume storage even when they consume no active guest CPU.

For identical workloads, a useful *upper bound* on admissible count is:

```
N <= min(
    allocatable CPU / per-workload CPU request under the chosen overcommit policy,
    allocatable memory / per-workload committed memory including overhead,
    allocatable private-storage budget / enforced private-storage commitment,
    measured sustainable IOPS / workload IOPS at the required latency,
    measured sustainable network budget / workload network demand,
    applicable PID, FD, address, queue and policy ceilings
)
```

This is not a prediction that all workloads hit these bounds simultaneously. Heterogeneous workload mixing and correlated peaks determine packing quality. A limit is not necessarily a reservation, and a virtual disk/image length is not its current physical allocation. Keep these concepts separate in APIs and metrics.

Track physical storage as a conservation ledger:

```
physical pool usage = shared bases + exclusive writable extents
                    + shared snapshot/COW extents counted once
                    + logs/metrics/DB/WAL/uploads/staging
                    + pending-reclaim/orphan allocations + filesystem overhead
```

For billing, define separately whether tenants pay for logical capacity, allocated blocks, exclusive extents, snapshot retention or an explicit share of shared infrastructure. Do not sum per-file reflink block counts and call the result unique pool consumption. Cross-check the ledger against filesystem free bytes and inodes with a documented reconciliation tolerance.

Illustrative arithmetic, not an observed saving: if 100 containers each otherwise duplicate a 2-GiB base and each writes 100 MiB, full private trees are about 210 GiB while a perfectly shared base plus writable deltas is about 11.8 GiB before metadata, copy-up and snapshots. Conversely, a 40-GiB sparse VM image with only 3 GiB allocated may reserve 80 GiB under the current two-times-logical formula. Neither example justifies thin overcommit without enforceable growth limits and headroom.

Optimize dollars per successful workload-hour or useful completed operation at the target p99 latency/error rate. Packing until host CPU or disk is 100% is not an economic win if tenants suffer retries, OOMs, failed launches or noisy-neighbor latency.

## Remediation sequence and release gates

### Phase 1: establish truthful enforcement and accounting

Implement Prod fail-closed cgroups and a pre-exec attachment barrier. Fix VM remaining-capacity filtering. Add transactional node/tenant reservations with operation IDs, retry leases, resize deltas and recovery. Correct retained disk/snapshot accounting and storage worker failure handling. Protect shared disk bytes/inodes and verify effective limits.

Gate: failures cannot escape enforcement; concurrent allocation cannot exceed the declared budget; a stopped artifact remains accounted until actual reclamation. Tests must include worker/control-plane crash and stale heartbeat scenarios.

### Phase 2: consolidate storage ownership

Unify immutable content identity and per-image single-flight construction. Separate upper/work/merged paths; rebuild leases after restart. Replace blanket deployment cache clearing with immutable version publication and lease-aware retirement. Fix snapshot staging/janitor races, durable deletion and actual consistency semantics. Make all fallback storage modes observable and budgeted.

Gate: repeated restart, deploy, branch and delete cycles converge to expected physical storage. No active artifact can be reclaimed; every failed operation leaves a recoverable owner or a safely reclaimable staging lease.

### Phase 3: improve packing and background-work economics

Replace fixed/GPU-only placement with resource vectors and normalized policy scoring. Introduce global byte-weighted pull/extract/copy budgets and atomic serverless warming slots. Stream image data. Tune retention based on actual working sets, not image count alone.

Gate: replayed workload traces improve accepted workload-hours and cost without worsening agreed cold-start/steady-state latency and failure-domain constraints.

### Phase 4: tune VM execution on real hardware

Prioritize event-driven idle behavior, bounded diagnostics and discard. Profile block locks, copies, interrupts and queue depth before adding async/multiqueue complexity. Evaluate NUMA/huge-page/reclaim policy only against representative guest traces.

Gate: functional disk/flush/snapshot correctness remains intact; each optimization has a measured CPU, memory or storage benefit at equal tenant SLO and isolation.

## Linux bare-metal measurement plan

Capture the deployed commit and configuration first. Inventory sockets/cores/SMT, NUMA memory, usable RAM, kernel/KVM capabilities, filesystem type/mount options/reflink/project-quota support, byte and inode headroom, NVMe models and sustained I/O, NIC queues/offloads, service cgroup delegation, FD/PID limits and operational timer health. Repository defaults are not evidence of actual deployment.

Run the following on disposable representative Linux hosts, using both container and VM variants when applicable:

| Experiment | Purpose and required evidence |
|---|---|
| Mixed-size arrival/departure replay | Fragmentation, fairness, pending latency, image replication and successful workload-hours |
| Idle density ramp | Incremental platform RSS, page tables, threads, FDs, CPU, wakeups, PIDs and network-address pressure |
| Cold image burst and warm reuse | Extraction count, startup p50/p95/p99, transient RSS, bytes read/written and fallback rate |
| Realistic memory working sets | Reservation versus RSS/PSS, reclaim/swap, PSI, OOM domains, COW dirtiness and neighbor p99 |
| Write/delete churn | Allocated/exclusive/shared extents, inode use, discard reclaim and quota enforcement |
| Snapshot/fork/restart/deploy cycles | Atomic consistency, incremental physical bytes, cleanup backlog and stable cache references |
| I/O-heavy noisy neighbor | Device queue depth, host CPU per I/O, fsync latency, throttle time and neighbor p99 |
| Console/network/exec burst | Bounded buffers/logs, packet rate, loss/latency, memory outside guest allocation |
| Failure and recovery matrix | Delayed/missing heartbeat, disk pressure, permission failure, partial extraction/copy, killed worker and restart convergence |

Use multiple workload distributions, not just empty sleep containers. Keep a small set of operational headroom/SLO gates and stop ramping when one fails. Record confidence intervals over repeated runs and preserve host configuration with results. Choose overcommit only after measuring correlated peaks; do not turn unbounded overcommit into a hidden default.

## Validation performed

| Check | Executed scope | Result / interpretation |
|---|---|---|
| Prod actual Linux binaries | `cargo test --locked --bins --no-fail-fast -j 2`, Rust 1.92/aarch64 | 550 passed: 545 preexisting tests plus five audit probes; no failures/ignored |
| VM actual Linux workspace | `cargo test --locked --workspace --no-fail-fast -j 2`, ordinary user | 272 preexisting tests passed; no failures/ignored |
| Added actual-crate VM checks | Placement, TAP names, RAM/MMIO and x86 e820 routine | Five new tests passed; filter also runs three existing tests |
| Real Linux kernel checks | Private OverlayFS/cgroup namespaces; exact extracted cgroup methods | Three passed: hidden writable paths, descendant migration behavior, effective final limits |
| Real Linux traffic check | Private veth/netns, exact root TBF parameters, 2 MiB each direction | Confirmed reversed direction for advertised guest upload |
| Exact allocator SQL | Production SQL/partial index; in-memory SQLite on Mac | Full range enumeration and temporary ORDER BY b-tree; measurements retained |
| Janitor pin race | Exact shell functions and real SQLite | Pinned row retained after snapshot files removed |
| Original isolated probes | Extracted placement helpers/stubs and orphan janitor function | Six passed; preserved as lower-level evidence, not a substitute for real-crate tests |
| Fozzy strict determinism | Deep doctor five runs/seed 20261229; strict deterministic test | Passed; scripted process contract only |
| Fozzy actual execution | Host-backed recorded Docker exec of all ten new crate probes | Passed; three additional existing VM tests selected by name filter |
| Fozzy trace lifecycle | Strict verify, replay, CI, report, artifacts inspection | Passed; replay validates recorded outcomes, does not reboot guests or repeat kernel work |

The initial VM run as root passed 255/260 library tests and failed five configuration tests because the intentional root refusal occurred before the expected assertions. Running normally as non-root passed all 272 workspace tests. The root log is retained for transparency and is not presented as five hardware defects. The initial Mac offline Cargo attempt could not resolve uncached dependencies; Linux builds supplied the real suite evidence instead.

Audit probes deliberately assert undesirable behavior. After remediation, replace them with desired invariants in the real repositories. `PROBE_PROVENANCE_V2.md` names each routine and limit; `REPRODUCING.md` explains injection into clean pinned disposable checkouts and the execution environment. Linux results here are stronger than the original source-only audit, while full Prod daemon startup, mounted tenant workloads, x86 KVM boots, production load, filesystem exhaustion and NUMA/device throughput remain unexecuted.

Fozzy's deterministic scripted run must not be described as executing the application. Its host-backed trace did execute the added actual-crate tests. Neither trace memory summaries nor zero leak counters measure guest/daemon RSS. Fuzzing and schedule exploration were not represented as application coverage: these scenario wrappers expose no input/fault channel into the application, and replaying a fixed successful subprocess under a fuzz command would not test new interleavings. Instead, concurrency-sensitive pool and snapshot races use explicit valid interleavings against real components. No failing Fozzy trace needed shrinking. Future fixes need full fault-injection scenarios with application-visible commands and invariants, then meaningful fuzz/explore/shrink coverage.

## Findings refined or ruled out during the deeper pass

| Question | Resolution |
|---|---|
| Does network restart reconciliation necessarily erase all valid sessions? | No. `daemon/server/startup.rs` restores live veth session handles before kernel reconciliation. Individual recovery errors are ignored and remain a fault-test target; the broad all-session-loss hypothesis was rejected. |
| Does VM disk copying always duplicate every byte? | No. Reflink and sparse fallback already exist. V04 concerns fallback traversal and actual backend dependence, not absence of sharing support. |
| Does Prod have no snapshot janitor? | It has an external host janitor. P14 concerns durable ownership/operational dependency; P20 and P29 identify specific races in that existing cleanup. |
| Are all log/terminal buffers unbounded? | No. DB log retention, capture channel item count and terminal rings are bounded. P22/P23 identify the byte/line/vector/streaming gaps that remain. |
| Does missing GPU uniqueness automatically prove oversubscription? | No. Selection and insertion are inside the serialized writer transaction. P27 concerns lifecycle reservation and whole-device granularity. |
| Do detached vCPU failures prove the daemon never notices? | No. The worker has guest probes and heartbeat-expiry degradation. Direct runner failure propagation is still worth improving, but no separate permanent-undetected-failure finding is claimed. |
| Does a 4,526-plan alias collision mean a hard 4,526-VM ceiling? | No. It is one deterministic collision; concurrent registry population and ID distribution determine the operational risk. |
| Do passing unit suites validate bare-metal density or x86 boot correctness? | No. The new probes demonstrate gaps not covered by those suites, including the RAM/MMIO overlap. |

## Coverage, residual questions and implementation priorities

The reviewed decision paths and explicit boundaries are listed in `SOURCE_COVERAGE.md`. Inventory totals—221 Prod Rust source files / 144,341 lines and 73 VM Rust files / 64,128 lines—describe repository size, not a claim of line-by-line review or complete bug absence. Source snapshots match the original audit commits; deployed revisions are unknown.

Before implementation, capture actual per-node hardware/configuration and answer: Which filesystems back images, writable layers, volumes, DB and VM disks? Are project quotas, reflinks and discard truly enabled there? Which parent/service cgroups constrain the daemon/runner? What are actual subnet sizes and tenant network policies? Are failed/retained containers intentionally charged/reserved? Which qgpu version and device partitioning contracts are deployed? Which host janitor timers and cache-clearing deployment steps run? These determine activation and magnitude, not whether the demonstrated source mechanisms exist.

The highest-priority patch groups are: (1) enforcement/reservation correctness and V11 address-map correctness; (2) cache/snapshot ownership and P29 pin-safe deletion; (3) host-memory/threads/log bounds and correct storage/network accounting; (4) observable, budgeted cold-start/recovery/telemetry stages; (5) measured placement and device-path tuning. Do not raise the arbitrary count cap or enable aggressive memory/disk overcommit as a standalone optimization.

Additional benchmark opportunities, without inflating the confirmed defect count: VM cache maintenance scans registered refs for each unleased digest (potential O(digests × refs)); global byte-weighted image/snapshot budgets can reduce burst amplification; DNS full-cache refresh is debounced and should be measured with create churn; conntrack sizing and NIC queue/offload behavior need packet-rate tests; runtime coordination maps should be pruned under long-lived churn. Preserve existing cache leases, generation fences, WAL/read separation, sparse/reflink support, terminal rings and guest-heartbeat recovery while changing these paths.

## Investigation log and evidence retention

This report was expanded as the audit progressed. The second pass uses local authenticated `gh`, shallow/sparse temporary clones, actual Linux builds and private kernel probes. `DEEP_AUDIT_WORKLOG.md` records scope and measured evidence. No upstream source, commits, PRs, messages, deployment or production infrastructure were changed. Test fixtures were injected only into temporary checkouts.

The final handoff retains report/provenance/source anchors, small reproduction sources, logs and portable trace outcomes. Dedicated checkouts, compiled binaries, Cargo downloads and audit-owned Docker resources are removed after verification; `cleanup-v2.json` records the final check. Preexisting engine/images/containers and historical workspace Fozzy artifacts are preserved. Docker/Colima virtual disk compaction is separate from logical layer deletion and is not performed automatically.
