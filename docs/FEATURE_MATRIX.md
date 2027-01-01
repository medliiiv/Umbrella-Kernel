# Umbrella Kernel — Feature Matrix & Sultan Gap Analysis

Target platform: **Nothing Phone (4a) Pro** (`froggerpro`, Snapdragon 7 Gen 4, Qualcomm `walt` + DynamIQ Shared Unit, ARM64 4k pages)  
Base GKI branch: **`android15-6.6`** (`ack_release_month: 2026-04`, sublevel `127`, upstream ACK commit `15ceb45c5ff159dff068f97729760a3a1a5cab6a`)  
Kernel version string: **`6.6.127-android15-8-Umbrella`** (`keep_kmi: true`, `allow_version_mismatch: false`)  
Base repo: `WildKernels/GKI_KernelSU_SUSFS` (`upstream-susfs` @ `096dfebc`)

---

## 1. Existing Feature Matrix (Base `GKI_KernelSU_SUSFS` + Stock `android15-6.6.127`)

| Component / Option | Status in Base | Disposition |
| --- | --- | --- |
| `BakaSU` (`CONFIG_KSU=y`, single-manager) | Included | Enabled |
| `SUSFS` (`CONFIG_KSU_SUSFS=y`, v2.4.0 inline hooks) | Included | Enabled (28 files hooked; zero overlap with Sultan patches) |
| `NoMount` (`CONFIG_NOMOUNT=y` built-in) | Disabled upstream (LKM-only) | **Restored built-in** in `build.yml` + matching LKM metamodule |
| `Baseband Guard` (`CONFIG_BBG=y`) | Included | Enabled |
| `BPF Stack` (`DEBUG_INFO_BTF`, `BPF_SYSCALL`, `FUSE_BPF`) | Stock `=y` on 6.6 | Enabled |
| `Misc` (`OVERLAY_FS`, `TMPFS_XATTR`, `TMPFS_POSIX_ACL`, `KALLSYMS_ALL`) | Included | Enabled |
| `CONFIG_COMPACTION=y`, `CONFIG_TRANSPARENT_HUGEPAGE_MADVISE=y`, `CONFIG_LRU_GEN=y` | Stock `=y` | Preserved |
| `CONFIG_UCLAMP_TASK=y`, `CONFIG_ENERGY_MODEL=y`, `CONFIG_CPU_IDLE_GOV_TEO=y` | Stock `=y` | Preserved |
| `SCHED_FEAT(TTWU_QUEUE, false)` | Already `false` in stock 6.6.127 | Skipped (duplicate) |
| `use_perf` (20 WildKernels patches) | Included when `use_perf: true` | Enabled (see list below) |

### Existing `use_perf` Patches (20 — Not Duplicated)
- **Memory & Lib**: `optimized_mem_operations.patch`, `file_struct_8bytes_align.patch`, `reduce_cache_pressure.patch` (`vfs_cache_pressure=50`), `mem_opt_prefetch.patch`, `optimise_memcmp.patch`, `int_sqrt.patch`, `clear_page_16bytes_align.patch`
- **Power / Wakeup (already Sultan-authored or equivalent)**: `reduce_freeze_timeout.patch` (Sultan), `avoid_extra_s2idle_wake_attempts.patch` (Sultan), `minimise_wakeup_time.patch`, `add_timeout_wakelocks_globally.patch`, `reduce_pci_pme_wakeups.patch`
- **Scheduler (already Sultan-authored)**: `disable_cache_hot_buddy.patch` (Sultan `4c9612701d`)
- **Filesystem / Net / Logspam**: `reduce_gc_thread_sleep_time.patch`, `f2fs_reduce_congestion.patch`, `f2fs_enlarge_min_fsync_blocks.patch`, `increase_ext4_default_commit_age.patch`, `increase_sk_mem_packets.patch`, `silence_irq_cpu_logspam.patch`, `silence_system_logspam.patch`

---

## 2. Ported Sultan Kernel Optimizations (22 KMI-Safe Patches)

Source: `kerneltoast/android_kernel_google_tensynos` (Sultan Alsawaf).  
Every patch applies with `patch -p1 --forward --batch --fuzz=0` via `.github/actions/umbrella-sultan/action.yml` and preserves all Android/Qualcomm vendor hooks (`trace_android_vh_*` / `trace_android_rvh_*`).

### Power Management, Cpuidle, Schedutil & RCU (7)
| Patch | Target File(s) | Sultan Ref | Summary |
| --- | --- | --- | --- |
| `power/01-cpuidle-reject-idle-entry-on-need-resched.patch` | `include/linux/cpuidle.h` | `b8b64009f1`, `d91f7f0444` | Abort idle entry immediately when `need_resched()` is set; preserves `ct_cpuidle_enter/exit` |
| `power/02-rcu-make-grace-period-workers-unbound.patch` | `kernel/rcu/tree.c` | `450861b140` | Add `WQ_UNBOUND` to `rcu_gp` and `rcu_par_gp` workqueues |
| `power/03-schedutil-default-rate-limit-2000us.patch` | `kernel/sched/cpufreq_schedutil.c` | `627184a51c` | Set default `rate_limit_us` to 2000 us |
| `power/04-schedutil-amend-pending-freq-updates.patch` | `kernel/sched/cpufreq_schedutil.c` | `7a34bead7b` | Allow amending pending freq update while `work_in_progress` |
| `power/05-schedutil-unaffine-kthreads-when-dvfs-any-cpu.patch` | `kernel/sched/cpufreq_schedutil.c` | `2098d80493` | Skip `kthread_bind_mask` when `dvfs_possible_from_any_cpu` |
| `power/06-schedutil-use-lower-freq-step-if-close.patch` | `kernel/sched/cpufreq_schedutil.c` | `df27789128` | `<20%` lower-OPP hysteresis in `get_next_freq()`; preserves `trace_android_vh_map_util_freq` |
| `power/07-schedutil-allow-single-cpu-freq-drop-without-idling.patch` | `kernel/sched/cpufreq_schedutil.c` | `e57e985e1c` | Remove sticky-freq hold (`saved_idle_calls` in private `struct sugov_cpu`) |

### Scheduler & PELT (6)
| Patch | Target File(s) | Sultan Ref | Summary |
| --- | --- | --- | --- |
| `sched/01-sched-fair-zero-migration-cost-for-dsu.patch` | `kernel/sched/fair.c` | `9fdc36b532` | Set `sysctl_sched_migration_cost = 0UL` for DynamIQ Shared Unit |
| `sched/02-sched-fair-ascending-cpu-order-idle-lb.patch` | `kernel/sched/fair.c` | `bf7443e55e` | Iterate ascending CPU order in `_nohz_idle_balance()` |
| `sched/03-sched-fair-no-needless-lone-task-migration.patch` | `kernel/sched/fair.c` | `5dca47bf85` | Remove needless lone-task migration/ILB kick; preserves `trace_android_rvh_sched_nohz_balancer_kick` |
| `sched/04-sched-fair-remove-big-cpu-sticky-throughput-opt.patch` | `kernel/sched/fair.c` | `60d154ffc7` | Remove `SD_ASYM_CPUCAPACITY` sticky big-CPU throughput check |
| `sched/05-sched-fair-compile-out-numa-when-disabled.patch` | `kernel/sched/fair.c` | `ba4fdf7fa6` | Guard `task_tick_numa()` with `IS_ENABLED(CONFIG_NUMA_BALANCING)` |
| `sched/06-sched-pelt-16ms-half-life-default.patch` | `kernel/sched/pelt.c` | `95cae7f401` (adapted) | Default 16 ms PELT half-life via stock `sched_pelt_lshift=1` / `sysctl_sched_pelt_multiplier=2` (KMI-safe) |

### Memory Compaction, Kswapd & Zero-Alloc Hot Paths (9)
| Patch | Target File(s) | Sultan Ref | Summary |
| --- | --- | --- | --- |
| `mm/01-mm-disable-proactive-compaction-by-default.patch` | `mm/compaction.c` | `c7390f5ac9` | Default `sysctl_compaction_proactiveness = 0` (runtime tunable) |
| `mm/02-mm-disable-watermark-boosting-by-default.patch` | `mm/page_alloc.c` | `6458cdba62` | Default `watermark_boost_factor = 0` |
| `mm/03-mm-stop-kswapd-early-kmi-safe-waiters.patch` | `mm/internal.h`, `mm/page_alloc.c`, `mm/vmscan.c` | `e0adb7f63d`, `41d2838014`, `6e6c126528` (adapted) | Stop kswapd early using global `atomic_long_t kswapd_waiters` (no `struct pglist_data` ABI change!) |
| `mm/04-kernfs-avoid-dynamic-alloc-small-write-iter.patch` | `fs/kernfs/file.c` | `7798189073` | On-stack 64 B buffer for small sysfs/kernfs writes |
| `mm/05-kernel-avoid-dynamic-alloc-prctl-set-vma.patch` | `kernel/sys.c` | `f16e5bc9ad` | On-stack VMA name buffer in `prctl_set_vma()` |
| `mm/06-selinux-avoid-dynamic-alloc-scontext.patch` | `security/selinux/ss/services.c`, `security/selinux/hooks.c` | `b373e38b31`, `2addcc0b28` | On-stack buffers for temporary SELinux contexts (`SZ_128`, `INITCONTEXTLEN+1`) |
| `mm/07-f2fs-avoid-dynamic-alloc-match-ci-name.patch` | `fs/f2fs/dir.c` | `d7102f2756` | On-stack 128 B buffer in `f2fs_match_ci_name()` |
| `mm/08-binder-stub-out-debug-prints.patch` | `drivers/android/binder.c` | `a5b967985d` | Stub out `binder_debug()` / `binder_user_error()` when `!DEBUG` |
| `mm/09-uid-sys-stats-convert-uid-lock-to-rt-mutex.patch` | `drivers/misc/uid_sys_stats.c` | `0758c3f1ec` | Convert `uid_lock` from `spinlock_t` to `static struct rt_mutex` |

---

## 3. Dropped / Deferred Candidates (Engineering Rationale)

| Candidate | Reason Dropped / Deferred |
| --- | --- |
| `2e8ed0d2eb` (`pm_qos_lock` drop `_irqsave`) | Unsafe with Qualcomm vendor drivers invoking PM QoS from IRQ-disabled contexts |
| `f39c1e57e7` (`sched_domain` capacity field) | Touches `kernel/sched/sched.h` struct layout; KMI/vendor-hook risk on Qualcomm `walt` |
| `CASS` / `rvh_effective_cpu_util` removal | Replaces/removes Android scheduler vendor hooks required by Qualcomm `walt` |
| `3268943788` (`pageblock_order`) | Inapplicable — stock `android15-6.6.127` enables `CONFIG_TRANSPARENT_HUGEPAGE=y` |
| `5d944f6091` (`dma-buf/sync_file` drop `user_name`) | Removes field from exported `struct sync_file` — breaks GKI KMI |
| `a49c23f6c5` (`qos` idle wake filtering) | Modifies `include/linux/cpuidle.h` + `cpuidle-psci.c` across vendor idle drivers |
| `56040db35c` (`schedutil` FIE scale-up bypass) | Depends on Pixel/Tensynos FIE vendor extensions not present in generic GKI |
| `f04af783a6` (TTWU acquire barrier) | Micro-diff too brittle across Android 6.6 Qualcomm `walt` vendor hooks |
| `327e4b792b` (Unity CPU affinity override) | Opinionated app-specific hack; deferred from default build |

---

## 4. Branch Strategy & KMI Guardrails

- **`upstream-susfs`**: Clean mirror of `WildKernels/GKI_KernelSU_SUSFS` (`main`). Never commit Umbrella changes directly here.
- **`umbrella-dev`**: Active integration branch for atomic Umbrella patches, CI changes, and docs.
- **`umbrella-release`**: Fast-forwarded strictly from green CI-verified `umbrella-dev` builds (with `0` patch rejects, `0` ABI CRC diffs, and `CONFIG_NOMOUNT=y` verified).
