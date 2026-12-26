# Near-Memory Compaction for RocksDB in gem5

[![checks](https://github.com/h23yonsei/gem5-pnm-lsm-compaction/actions/workflows/checks.yml/badge.svg)](https://github.com/h23yonsei/gem5-pnm-lsm-compaction/actions/workflows/checks.yml)

A full-system gem5 simulation in which a modeled processing-near-memory (PNM) unit takes over
compaction from RocksDB, a key-value database. Compaction keeps RocksDB's files sorted by rewriting
them in the background, and competes with reads and writes for the CPU and its caches. Built with
Jaesik Jang for EEE4610 Electrical and Electronic Engineering Capstone Design at Yonsei University,
Spring 2026.

- **25% more writes and 35% more reads per second** than a one-core host that does its own
  compaction.
- **A second simulated core stands in for the unit** and does the merging, so the runs show what
  taking compaction off the host core gains, not what near-memory bandwidth would add.
- **Giving that core to RocksDB itself gains more:** 57% on writes and 39% on reads. The case for a
  PNM unit is its size: in the same 7 nm process, the core's caches alone take an
  [estimated](#area-estimate) 10 to 26 times the unit's area.

## How it works

```text
  core 0                                      core 1
  ┌──────────────────────┐   job (socket)   ┌──────────────────────┐
  │ rocksdb_pnm          │ ───────────────► │ pnm_compaction_unit  │
  │ (RocksDB's db_bench) │ ◄─────────────── │ (merges the files)   │
  └──────────┬───────────┘      result      └──────────┬───────────┘
             │ submit the job's size                   │ poll until done
             ▼                                         ▼
  ┌────────────────────────────────────────────────────────────────┐
  │ PNMCompactor, a gem5 MMIO device                               │
  │ done after (2 x input bytes) / 25 GiB/s + 500 ns               │
  └────────────────────────────────────────────────────────────────┘
```

The [worker](gem5/docs/DB_BENCH_CUSTOMIZATION.md) merges with RocksDB's own compaction code. The
[device](gem5/docs/GEM5_CUSTOMIZATIONS.md) only models a delay, which is far shorter than the merge.

Both cores are in-order `TimingSimpleCPU`s at 3 GHz with private caches (32+32 KiB L1, 512 KiB L2)
and share 3 GiB of dual-channel DDR4-2400. The [workload](gem5/docs/WORKLOADS.md) is `db_bench`:
25,000 random writes of 1 KiB values, then 25,000 random reads.

## Results

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/throughput-dark.svg">
  <img src="figures/throughput-light.svg" width="100%" alt="Bar chart of the throughput gains over the one-core host that the two tables below list">
</picture>

### Results with the current code

| | Write (ops/s) | Read (ops/s) | Core-0 L2 misses (M) |
| --- | ---: | ---: | ---: |
| One-core host (baseline) | 33,581 | 21,115 | 10.35 |
| With the PNM unit | 42,023 (**+25%**) | 28,608 (**+35%**) | 7.21 (−30%) |
| With a second core instead (control) | 52,639 (+57%) | 29,450 (+39%) | 6.34 |

The second core gains more because it can also run RocksDB's flushes, which write full memory
buffers to files, and compacts in less time. The offload saves no memory traffic in this model: DRAM
read requests rise by 8.7%.

### Limitations of the capstone runs

The capstone ran the baseline and the PNM unit twice, with larger gains on writes:

| Baseline → PNM unit | Write (ops/s) | Read (ops/s) | Core-0 L2 misses (M) |
| --- | ---: | ---: | ---: |
| First run (`v3`) | 29,141 → 46,217 (+59%) | 18,264 → 22,834 (+25%) | 11.06 → 3.94 (−64%) |
| Repeat run (`clean`) | 29,381 → 42,523 (+45%) | 21,913 → 24,731 (+13%) | 9.87 → 4.56 (−54%) |

These gains do not come from the offload alone:

- Only the worker's output was compressed, with Snappy.
- The two processes were not pinned to separate cores, so core 0's figures can include both.
- A unit error made the device's delay hundreds of times too short: 0.6–1.4 µs instead of
  0.15–1.3 ms. The merge itself, 73–365 ms per job in `v3`, set the pace either way.

The current code corrects all three. Its runs also start without KVM and systemd, so no single
change explains the difference. The code as submitted is tagged
[`capstone`](https://github.com/h23yonsei/gem5-pnm-lsm-compaction/tree/capstone); the guest programs
of the PNM runs were built from other revisions of it.

### Area (estimate)

An order-of-magnitude estimate, not a simulation result. From published constants for TSMC N7 and
assumed gate counts, [`tools/area_power_estimate.py`](tools/area_power_estimate.py) gives
0.010–0.019 mm² for a unit that handles RocksDB's file format and 0.18–0.25 mm² for the second
core's 576 KiB of caches. The comparison assumes that the unit compacts as fast as that core, which
no run here shows. A DIMM buffer chip also uses an older process, where the unit would be larger.

## Running it

```bash
python tools/check_results.py   # recompute these results from the runs in gem5/m5out/
```

The check needs only Python 3. To simulate, follow the
[installation guide](gem5/docs/INSTALL_GUIDE.md) on an x86-64 Ubuntu host; there are also
[commands for reading the output](gem5/docs/USEFUL_COMMANDS.md). The current code has been run only
[without KVM](gem5/docs/INSTALL_GUIDE.md#74-without-kvm). On Windows, clone with
`git clone -c core.longpaths=true`.

## Paper

The [paper](paper/pnm-compaction-paper.pdf) by Jaesik Jang and Seunghyun Lee proposes the hardware,
a unit in the DIMM's buffer chip. Its syscall-emulation experiments (Section 4) are not included
here. Section 5 reports the capstone's first run. Corrections to the paper:

- It credits the gains in Section 5 to the unit's DMA and comparator, which that run did not
  simulate. A second core, missing from Table 1, did the merging.
- The 1.49x "effective memory bandwidth" is `db_bench`'s write plus read MB/s.
- The worker's output was compressed, although Section 5.1 says compression was disabled.
- The runs used RocksDB 11.4.0, not 9.11.1 (reference [6]).

## Credits and license

Jaesik Jang worked on a syscall-emulation variant. The full-system study in this repository is mine:
the [device model](gem5/src/dev/pnm/), the
[compaction service](rocksdb/tools/pnm_compaction_service.h), [IPC](rocksdb/tools/pnm_ipc.h) and
[worker](rocksdb/tools/pnm_unit_main.cc), the
[run scripts, guest driver and disk image](gem5/configs/yonsei/), the
[fixes in gem5](patches/gem5.patch) and the evaluation.

Inside `gem5/` and `rocksdb/`, this is 13 files, about 1,900 lines, five documents in `gem5/docs/`,
the runs in `gem5/m5out/` and [changes](patches/) to twelve upstream files.
[`check_patches.sh`](tools/check_patches.sh) verifies on every push that the patches account for all
changes in those twelve. The rest is upstream: gem5 v25.1.0.1 (BSD 3-Clause) and RocksDB `main` at
`e492562` (version 11.4.0, GPLv2 or Apache 2.0). [`LICENSE`](LICENSE) lists which license covers
what.
