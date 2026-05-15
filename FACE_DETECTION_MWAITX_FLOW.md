# Face Detection MWAITX Flow

This note explains how the `latest_fd` face-detection benchmark uses AMD
`MONITORX` / `MWAITX`, where the wait points are, which generated OSCAR files
are used, and whether the behavior comes from runtime code or compiler-inserted
`fvcontrol`.

Short answer:

- The working MWAITX path is runtime-driven.
- The OSCAR-generated face-detection files already split the work into PE0,
  PE1, PE2, PE3 functions.
- The clock-gated binaries use thread-pool generated files that call
  `oscar_threadPool_create()` / `oscar_threadPool_join()`.
- The actual `MONITORX` / `MWAITX` instructions live in `oscarrt.c`, enabled by
  compiling that runtime with `-DOSCAR_AMD_CG`.
- For the main `p2` and `p4` clock-gated binaries, there is no compiler
  `fvcontrol` low-power transform in the hot path. The sleep behavior comes from
  the runtime.
- `face_fd_cg_p3` is special: its generated source contains `oscar_fvcontrol()`
  calls, but this local runtime implements `oscar_fvcontrol()` as a no-op stub.
  Those calls are not what execute MWAITX.

## Component Map

```mermaid
flowchart TD
  A[face.c / OpenCV-like face detector] --> B[OSCAR-generated PE wrapper]
  B --> C1[Baseline mcacc source]
  B --> C2[Clock-gated threadpool source]

  C1 --> D1[oscar_thread_create / oscar_thread_join]
  C2 --> D2[oscar_threadPool_create / oscar_threadPool_join]

  D1 --> E1[oscarrt.c baseline runtime]
  D2 --> E2[oscarrt.c compiled with -DOSCAR_AMD_CG]

  E2 --> F[worker waits in oscar_threadPool_sleep]
  F --> G[PAUSE short spin]
  G --> H[MONITORX on thpool_signal worker slot]
  H --> I[MFENCE and re-check]
  I --> J[MWAITX timer sleep]
```

## Built Binaries

The active Makefile builds these variants.

| Binary | Cores / PEs | Generated OSCAR source | Runtime object | MWAITX? | Notes |
|---|---:|---|---|---|---|
| `bin/face_fd_nogate_p1` | 1 | `oscar/oscar.mcacc.1.c` | `rt_1pe.o` | No | Serial baseline. |
| `bin/face_fd_nogate_p2` | 2 | `oscar/oscar.mcacc.2.c` | `rt_2pe.o` | No | Uses regular create/join. |
| `bin/face_fd_nogate_p3` | 3 | `oscar/oscar.mcacc.3_mcacc.c` | `rt_3pe.o` | No | Uses regular create/join. |
| `bin/face_fd_nogate_p4` | 4 | `oscar/oscar.mcacc.4.c` | `rt_4pe.o` | No | Uses regular create/join. |
| `bin/face_fd_cg_p2` | 2 | `oscar/oscar.mcacc.threadpool.2.c` | `rt_2pe_cg.o` | Yes | Worker sleeps with MWAITX while idle. |
| `bin/face_fd_cg_p3` | 3 | `oscar/oscar.mcacc.3.c` | `rt_3pe_cg.o` | Yes | Threadpool plus no-op `fvcontrol` calls. |
| `bin/face_fd_cg_p4` | 4 | `oscar/oscar.mcacc.threadpool.4.c` | `rt_4pe_cg.o` | Yes | Workers sleep with MWAITX while idle. |

`oscar/oscar.mcacc.8.c` exists, but the Makefile excludes it because it was
generated against an older detector API. The current tested build set is PE1,
PE2, PE3, and PE4.

## Build-Time Switch

The MWAITX behavior is selected in the runtime object rules:

```make
rt_2pe_cg.o: oscarrt.c oscarrt.h
	$(CC) $(RTBASE) -DPE2 -DOSCAR_AMD_CG -c -o $@ $<

rt_3pe_cg.o: oscarrt.c oscarrt.h
	$(CC) $(RTBASE) -DPE3 -DOSCAR_AMD_CG -c -o $@ $<

rt_4pe_cg.o: oscarrt.c oscarrt.h
	$(CC) $(RTBASE) -DPE4 -DOSCAR_AMD_CG -c -o $@ $<
```

The non-clock-gated runtime objects compile the same `oscarrt.c` without
`-DOSCAR_AMD_CG`, so the worker sleep loop falls back to a busy wait.

## Generated Code Entry Points

The generated OSCAR wrappers call one PE function on the master and launch the
other PE functions as worker tasks.

For `face_fd_cg_p2`, `oscar/oscar.mcacc.threadpool.2.c` does this:

```text
oscar_threadPool_create(&thr1, thread_function_001, (void *) 1);
w_cvHaarDetectObjectsCore_PE0(...);
oscar_threadPool_join(thr1);
```

For `face_fd_cg_p4`, `oscar/oscar.mcacc.threadpool.4.c` does this:

```text
oscar_threadPool_create(&thr1, thread_function_001, (void *) 1);
oscar_threadPool_create(&thr2, thread_function_002, (void *) 2);
oscar_threadPool_create(&thr3, thread_function_003, (void *) 3);
w_cvHaarDetectObjectsCore_PE0(...);
oscar_threadPool_join(thr1);
oscar_threadPool_join(thr2);
oscar_threadPool_join(thr3);
```

For `face_fd_cg_p3`, `oscar/oscar.mcacc.3.c` uses the same thread-pool pattern
for two workers:

```text
set_affinity_thread(1);
oscar_threadPool_create(&thr1, thread_function_001, (void *) 1);
oscar_threadPool_create(&thr2, thread_function_002, (void *) 2);
w_cvHaarDetectObjectsCore_PE0(...);
oscar_threadPool_join(thr1);
oscar_threadPool_join(thr2);
```

The baseline generated wrappers use regular pthread create/join wrappers:

```text
oscar_thread_create(...);
w_cvHaarDetectObjectsCore_PE0(...);
oscar_thread_join(...);
```

That difference is important. The baseline creates worker work and waits with
normal pthread synchronization. The MWAITX variants keep worker threads alive in
a runtime thread pool, so idle workers repeatedly return to
`oscar_threadPool_sleep()`.

## Runtime Call Flow

```mermaid
sequenceDiagram
  participant M as Master PE0
  participant R as oscarrt.c
  participant W as Worker PE1..PE3

  M->>R: oscar_threadPool_create(worker, function)
  R->>R: thpool_signal[worker] = function
  alt first use
    R->>W: pthread_create(worker loop)
  end
  W->>R: oscar_threadPool_sleep(worker)
  R-->>W: wake when thpool_signal != 0
  W->>W: run thread_function_N()
  W->>R: thpool_signal[worker] = 0
  M->>R: oscar_threadPool_join(worker)
  R-->>M: returns after thpool_signal == 0
  W->>R: oscar_threadPool_sleep(worker)
```

## Exact MWAITX Wait Point

The actual low-power wait is inside `oscarrt.c`:

```c
void oscar_threadPool_sleep(int thread_id)
{
    while (thpool_signal[thread_id] == 0) {
#ifdef OSCAR_AMD_CG
        for (spin = OSCAR_SPIN_COUNT; spin; spin--)
            PAUSE();

        if (thpool_signal[thread_id] != 0) break;

        MONITORX((void *)&thpool_signal[thread_id]);
        MFENCE();

        if (thpool_signal[thread_id] != 0) break;

        MWAITX(OSCAR_MWAITX_SAFETY_TIMER_CYC);
#else
        for (d = 100; d; ) d--;
        oscar_flush();
#endif
    }
}
```

The monitored address is:

```c
&thpool_signal[thread_id]
```

That is the worker's command slot. The master writes a non-null function pointer
there in `oscar_threadPool_create()`. The sleeping worker monitors that cache
line and wakes when the master writes to it or when the safety timer expires.

## What Sleeps and What Does Not

```mermaid
flowchart LR
  A[Master PE0] --> B[creates worker task]
  A --> C[runs PE0 detector work]
  A --> D[joins worker]
  D --> E[short spin in oscar_threadPool_join]

  F[Worker PE1..PE3] --> G[waits for thpool_signal]
  G --> H{OSCAR_AMD_CG?}
  H -->|No| I[busy wait + mfence]
  H -->|Yes| J[PAUSE then MONITORX/MWAITX]
  J --> K[runs PE worker function]
  K --> L[clears thpool_signal]
  L --> G
```

Only the idle worker-side sleep uses MWAITX. The master-side join currently does
a short busy wait while checking whether `thpool_signal[thread_id]` has been
cleared. That wait is usually short because it happens while the worker is
finishing a task.

## Is This the v2 Runtime Header Path?

No. This face-detection benchmark does not use the later
`oscar_clockgate_runtime_amd_v2.h` header-transform path.

The MWAITX implementation here is local to:

```text
oscarrt.c
```

`oscarrt.h` declares the OSCAR runtime functions, but the AMD instructions and
sleep logic are implemented in `oscarrt.c` behind:

```c
#ifdef OSCAR_AMD_CG
```

The generated OSCAR code does not include the v2 runtime header and the Makefile
does not run a sed/awk post-transform to replace busy-wait loops with
`OSCAR_CLOCKGATE_WHILE_*`.

## What About Compiler `fvcontrol`?

There are two separate mechanisms:

1. Runtime thread-pool MWAITX:
   `oscar_threadPool_sleep()` uses `MONITORX` / `MWAITX` when `oscarrt.c` is
   compiled with `-DOSCAR_AMD_CG`.

2. OSCAR `fvcontrol` calls:
   Some generated sources contain calls such as `oscar_fvcontrol(...)`.

For the active face-detection files:

| Generated file | `oscar_fvcontrol` calls? | Used for MWAITX? |
|---|---:|---|
| `oscar.mcacc.threadpool.2.c` | 0 | No, runtime sleep does MWAITX. |
| `oscar.mcacc.threadpool.4.c` | 0 | No, runtime sleep does MWAITX. |
| `oscar.mcacc.3.c` | Yes | No, runtime sleep does MWAITX. |
| `oscar.mcacc.3_mcacc.c` | Yes | No, baseline uses regular create/join. |
| `oscar.mcacc.1.c` / `.2.c` / `.4.c` / `.8.c` | 0 | No. |

In this local runtime, `oscar_fvcontrol()` is a stub:

```c
int oscar_fvcontrol(int chip, int vc, int module_id, int sub_module, int status)
{ (void)chip;(void)vc;(void)module_id;(void)sub_module;(void)status; return 0; }
```

So even where `fvcontrol` appears in the generated C, it does not perform
frequency control, voltage control, or MWAITX sleeping in this benchmark. The
measured clock-gating behavior comes from the thread-pool wait loop.

## PE / Core Picture

For the clock-gated thread-pool variants:

```text
p2:
  PE0 master: runs w_cvHaarDetectObjectsCore_PE0
  PE1 worker: waits in oscar_threadPool_sleep, runs PE1 work when signaled

p3:
  PE0 master: pinned by generated code to CPU1
  PE1 worker: waits/runs through thread pool
  PE2 worker: waits/runs through thread pool

p4:
  PE0 master: runs w_cvHaarDetectObjectsCore_PE0
  PE1 worker: waits/runs through thread pool
  PE2 worker: waits/runs through thread pool
  PE3 worker: waits/runs through thread pool
```

The worker runtime pins worker `thread_id` to `thread_id + 1`:

```c
set_affinity_thread(th_id + 1);
```

That was done so workers stay on dedicated cores for MWAITX experiments. The
`p2` generated file has a removed hard-coded master affinity call so the worker
does not collide with the master.

## Why This Reduces Energy

Without `-DOSCAR_AMD_CG`, idle workers execute a busy loop:

```text
while no task:
  decrement dummy loop
  mfence/oscar_flush
  repeat
```

With `-DOSCAR_AMD_CG`, idle workers do:

```text
while no task:
  short PAUSE spin
  MONITORX(&thpool_signal[thread_id])
  MFENCE
  re-check signal
  MWAITX(timer)
```

So the energy win comes from replacing long worker idle spinning with an AMD
userspace monitor/wait sleep. The task graph is still the OSCAR-generated face
detector; the runtime changes how idle worker PEs wait between tasks.

## Practical Verification Checklist

Build:

```sh
make clean
make all
```

Confirm the clock-gated runtime was compiled with `-DOSCAR_AMD_CG`:

```sh
make -n cgate | grep OSCAR_AMD_CG
```

Confirm generated clock-gated files use the thread pool:

```sh
grep -n "oscar_threadPool_create" oscar/oscar.mcacc.threadpool.2.c
grep -n "oscar_threadPool_create" oscar/oscar.mcacc.threadpool.4.c
```

Confirm the runtime contains the MWAITX path:

```sh
grep -n "MONITORX\\|MWAITX\\|oscar_threadPool_sleep" oscarrt.c
```

Run energy sweep:

```sh
OUTER_RUNS=5 INNER_RUNS=50 bash run_fd_eval_cores.sh
```

The relevant comparison is baseline `face_fd_nogate_pN` versus clock-gated
`face_fd_cg_pN` for the same PE count.

