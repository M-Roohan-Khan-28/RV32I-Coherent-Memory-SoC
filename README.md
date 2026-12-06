# RV32I Coherent Memory SoC

This repository preserves the [Talib reference project](https://github.com/sha1kh-talib/RISC-V-SoC-with-Coherent-Memory-Subsystem) and its Git history under Apache-2.0. The **tested milestone** is a bounded two-requester coherent word-memory subsystem in `rtl/coherent/coherent_word_memory.sv`, plus two inherited RV32I cores executing a small shared-memory program against it. The inherited full AXI/peripheral SoC remains experimental and is **not** included in the passing claim.

## Deterministic UVM/SVA extension

The [new owned verification adapter](docs/DETERMINISTIC_UVM_SVA.md) independently checks the bounded memory/bridge/core contract and preserves all seven original baselines. Its accepted fresh detached merged-source run passed executor 32/32, integration 35/35 and 46/46 required substeps at AMBA merge `7d9ddd743248532fb390c48d6dff6425803e4492`, with actual enclosing exits 0. The historical baseline launcher below remains preserved; the new milestone uses the owned entry point described in the adapter guide.

## Tested scope

- Two requesters, one globally ordered request at a time, round-robin selection when both request together.
- 4 KiB shared behavioral RAM with byte writes and two four-line, direct-mapped, one-word caches.
- Write-through updates; `I` invalid, `S` shared clean and `E` clean exclusive-owner state. This is not an MSI write-back implementation.
- A write waits for an acknowledged invalidation of the other cache's matching line. Read sharing downgrades an exclusive line to shared. Cache lines evict cleanly.
- The single `0x1000_0000` doorbell word bypasses both caches. Other out-of-range or unaligned addresses return an error. Reset cancels an in-flight request, clears cache state and doorbell, and preserves RAM.
- `mem_ready`, invalidation acknowledgement and response ready can stall independently. The behavioral RAM initializes to zero for deterministic simulation; no synthesis claim is made.
- The processor harness runs two actual `rv32i_core` instances through request/acceptance bridges with ADDI, SW, LW and JAL instructions. The staged and concurrent programs check cross-core visibility, all 64 register values, exactly-once memory operations, and PC stability while stalled. The original core's PC hold and delayed load writeback were repaired in an attributable commit.

The accepted request is the ordering point. Because only one request can be outstanding, response and memory updates follow that order. Requesters hold payloads until `req_ready`; they consume responses with `rsp_ready`. See [architecture](docs/ARCHITECTURE.md).

At tested source `d850c9af48aaa911dc406425a889d09cccec1de6`, seven
bounded simulations passed: the preserved 71-scenario subsystem, 135-check
staged program and 106-check different-address concurrent program, plus a
159-check bridge contract, 163-check reset/commit contract, and two
106-check actual-core shared-address programs. The new programs distinguish
acceptance order from completion and require busy contention and held
invalidation. A bypassed bridge and inverted RAM write were detected with
nonzero wrapper exits. See [new raw results and measured traces](reports/technical-completion-2026-11-07/)
and [verification status](docs/VERIFICATION_STATUS.md). These are historical bounded branch results. The subsequent [locked eleven-project release](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/73e948a3f9f200b590421afe5893d055a000d33b/reports/technical-release-2026-11-08/RELEASE_SUMMARY.md) and the separate accepted UVM/SVA extension above retain their own tested source locks.

## Historical portable reproduction

For the current deterministic UVM/SVA milestone, use the [owned reproduction route](docs/DETERMINISTIC_UVM_SVA.md#reproduce-through-the-owned-execution-boundary). The original standalone launcher below remains preserved as historical portable tooling.

On Windows with ModelSim Intel FPGA Starter Edition 2020.1:

```powershell
$env:MODELSIM_BIN = 'C:\intelFPGA\20.1\modelsim_ase\win32aloem'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/run_coherent.ps1 -OutputDir build/coherent-fresh-1
```

Choose a new output directory for each run. The script writes seven raw
simulation logs, `compile.log`, `version.log` and `results.json`, and returns
nonzero for a compile error, fatal test, missing result marker, timeout or
missing simulator. The subsystem and new reset/commit tests use separate
reference memory models. The earlier `8aaf074` clean-clone milestone passed
71 subsystem scenarios, 1,477 checks and a 128-check staged two-core program
run; its evidence remains historical in [verification status](docs/VERIFICATION_STATUS.md).

## Source and limitations

The original RTL, UVM source, physical-design files and reports remain in
Git ancestry. The unchanged original directed bench is retained at
`tb/legacy/tb_directed_final.sv`; its unconditional passing placeholders and
ModelSim compile errors are excluded from the verified milestone. The new
tests do not establish full AXI SoC behavior, the full RV32I ISA, AXI
protocol compliance, coverage closure, timing closure, synthesis or hardware
operation. See the [ISA evidence boundary](docs/ISA_SUPPORT.md),
[provenance](docs/PROVENANCE.md) and repository [LICENSE](LICENSE).
