# Deterministic coherent-memory UVM/SVA adapter

The reusable UVM/SVA environment lives in AMBA-Protocol-Verification. It uses this repository's unchanged source lock `5f7837cc04f20689db64f1a2fc1264f86b6b44f2`: four actual-core modules, the memory subsystem and request bridge, and all six original baseline testbench files (seven simulations).

[Accepted fresh detached merged-source evidence](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/ac793cebfa6d721ac857a0273b9a13a6f58388bf/reports/coherent-owned-merged-2026-12-06/SUMMARY.md) records 32/32 executor controls, 35/35 Coherent integration controls and 46/46 required substeps at AMBA source `7d9ddd743248532fb390c48d6dff6425803e4492`, with enclosing exits 0. Implementation PR #26 merged normally after independent oracle and executor review. This separate fresh merged-source run completed with actual one-command launcher exit 0 and all 37 execution inputs matching the reviewed implementation. This documentation does not change RTL, testbenches, old launchers, licences or historical reports.

The finite inventory comprises 16 assertion controls (eight legal/eight individually identified negatives), nine deterministic UVM scenarios, fourteen qualified expected-failure children and all seven preserved baseline simulations. The nine scenarios performed 1,392,273 comparisons, with 2,565 issued requests, 2,564 acceptances, 2,537 commitments, 2,561 response availabilities and 2,560 consumed responses; four accepted requests were reset-cancelled and one was cancelled before acceptance. These counts are not coverage results. The two actual-core programs each issued/completed eight memory requests within ADDI/LW/SW/JAL.

Acceptance, acknowledged peer invalidation, memory commitment and response consumption occur on distinct defined edges. The oracle models bytes and cache metadata independently and predicts required peer invalidation without relying on DUT `inv_valid`. Internal cache probes check separately identified invariants; they never supply expected read data. Shared active-low reset preserves committed RAM, clears caches/doorbell and cancels outstanding responses. The existing combinational READY is not asserted to be reset-gated.

## Reproduce through the owned execution boundary

Use the qualified installed Python, Questa 2025.2/UVM-1.2 and ModelSim 2020.1 paths specified in the AMBA environment. Choose unused short internal-drive paths and preserve adequate free space.

```powershell
git clone --filter=blob:none --no-checkout --config core.autocrlf=false --config core.longpaths=true https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification.git C:\coherent-env-new
git -C C:\coherent-env-new sparse-checkout set scripts verification tools docs
git -C C:\coherent-env-new checkout --detach 7d9ddd743248532fb390c48d6dff6425803e4492
powershell.exe -NoProfile -ExecutionPolicy Bypass -File C:\coherent-env-new\scripts\run_coherent_milestone.ps1 -OutputDir C:\coherent-run-new -ExpectedEnvironmentSha 7d9ddd743248532fb390c48d6dff6425803e4492
if ($LASTEXITCODE -ne 0) { throw 'Required Coherent verification failed or was incomplete' }
```

The command qualifies the unchanged pinned executor, qualifies the Coherent adapter, then executes all declared tests serially with full-SHA source locking, owned cleanup, strict marker/accounting checks and bounded persistence. The original `scripts/run_coherent.ps1` remains historical and available; its parent-only cleanup is not the trusted boundary for this new milestone. Its original HDL, simulation semantics and expected counts are retained through the owned launcher: 71 subsystem scenarios/1,477 checks; staged 135; concurrent 106; bridge 159; reset/commit 163; shared store/store 106 and shared read/write 106.

[Measured VCD-derived figures](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/ac793cebfa6d721ac857a0273b9a13a6f58388bf/reports/coherent-owned-merged-2026-12-06/WAVEFORMS.md) show contention/invalidation, partial writes, reset versus commitment and actual-core interaction. Raw capture and committed bytes are preserved identically and hashed separately. The renderer does not establish functional correctness or timing closure.

## Scope and attribution

Original Apache-2.0 licences, Talib/M. Roohan Khan attribution, source history and historical evidence are preserved. Functional coverage, constrained randomization and the original licence-blocked advanced ALU/APB environments remain **NOT RUN**. This is a bounded write-through clean I/S/E word-memory subsystem, not full inherited AXI/peripheral SoC, full ISA or coherence compliance, dirty writeback, coverage closure, synthesis, timing, FPGA or hardware verification.
