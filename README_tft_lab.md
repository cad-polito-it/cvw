# CVW for the Testing and Fault Tolerance labs

This branch (`tft_sbst`) is the upstream CORE-V Wally `main` plus a self-contained
flow for software-based self-test (SBST) and Z01X functional fault simulation,
used in the labs of *Testing and Fault Tolerance* (01RKZYG, Politecnico di Torino).
It extends the flow of the labs (branch `tft_lab`) to several core configurations.
It only adds files: merging a newer upstream `main` never conflicts.

## Core configurations

The course configurations are the derivatives of `config/derivlist_polito.txt`
(`python3 bin/run_cvw.py configs`). Every command takes `--config <name>`
(default: the `CVW_CONFIG` environment variable, else `syn_polito_rv32e`):

| Configuration | Core |
| --- | --- |
| `syn_polito_rv32e` | RV32I + Zicsr, no M extension, no caches, user mode, no PMP, AHB bus, reset vector `0x80000000` (the labs) |
| `syn_polito_rv32im` | the same plus the M extension (multiply and divide, 2 bits per cycle) |
| `syn_polito_rv32ic` | `syn_polito_rv32e` plus compressed instructions (Zca, Zcb) |
| `syn_polito_rv32ib` | `syn_polito_rv32e` plus bit manipulation (Zba, Zbb, Zbc, Zbs) |
| `syn_polito_rv32ik` | `syn_polito_rv32e` plus scalar cryptography (Zknd, Zkne, Zknh) |

`bin/run_cvw.py` generates the `config.vh` of the selected configuration under
`run/<config>/config/`, as `derivgen.pl` would; `make deriv` is not needed. It
refuses combinations known to break the flow: `M_SUPPORTED` without
`ZMMUL_SUPPORTED` (the netlist would have no multiply/divide unit), caches and
branch prediction (`testbench/cvw_tb.sv` does not support them yet). A
configuration, once released, is never changed: another choice of parameters is
a new derivative with its own name.

What a program needs to know about a configuration comes from its `config.vh`:

- `python3 bin/run_cvw.py march --config <name>` prints the GCC `-march` string;
- `python3 bin/run_cvw.py swconfig --config <name> --out <folder>` writes
  `cvw_config.h` (every integer parameter as `CVW_<NAME>`, for instance
  `CVW_PMP_ENTRIES`, `CVW_M_SUPPORTED`) and `cvw_config.mk` (`CVW_MARCH`,
  `CVW_MABI`, and `CVW_PROVIDES`, the extensions a test may require).

### Reference netlists

Two versions of Design Compiler map the same RTL to different netlists, with
different fault counts. To compare numbers, everybody simulates and grades the
same netlist: the maintainers synthesize each configuration once and distribute
its `gate/<config>/` folder as a zip (the netlist, the cell models, `synthesis.json`
and `reference.json`; not versioned here).

```bash
python3 bin/run_cvw.py install-gate --config syn_polito_rv32im <zip>   # into gate/syn_polito_rv32im/
python3 bin/run_cvw.py pack-gate --config syn_polito_rv32im --name <name> --out <zip>   # maintainers
```

`install-gate` refuses a netlist synthesized from other RTL or another version of
the configuration. Gate-level runs and Z01X runs record which netlist they used
(`netlist` in `latest_gate.json` and `zoix/latest.json`): the reference one, or a
local synthesis. `run_synthesis.sh` replaces the reference netlist with a local one.

The self-test suite of the course, [`cvw-sbst`](https://github.com/cad-polito-it/cvw-sbst),
is cloned inside this checkout and drives these commands with its own programs
(`--firmware`).

## Requirements

- Questa (`vlog`, `vsim`), Z01X (`zoix`, `fmsh`, `fault_report`), and Design
  Compiler (`dc_shell-xg-t`) for synthesis, all on `PATH`; Python 3.6 or later.
- A RISC-V GCC with the `rv32i`/`ilp32` multilib. `sbst/Makefile` looks in
  `/opt/riscv-2023.10.18/bin` and `/opt/cvw_toolchain/bin`, then on `PATH`;
  override with `bash compile_sbst.sh CROSS_COMPILE=<prefix>`.
- The Nangate45 Open Cell Library, which is not redistributed here:
  `NangateOpenCellLibrary_typical.db` (synthesis) and `NangateOpenCellLibrary.v`
  (cell models). Copy both into `lib/`, or set `CVW_SYNTH_DB` and
  `LIBRARY_SIM_PATH`; `/data/libraries/nangate45/` is used when present.
- No submodule is needed.

## Flow

Run everything from the repository root.

```bash
bash run_synthesis.sh --check     # tool and library paths only
bash run_synthesis.sh             # map the core to Nangate45 into gate/syn_polito_rv32e/
bash compile_sbst.sh              # sbst/*.S -> sbst/sbst.hex, .elf, .objdump, .map
bash run_rtl_nogui.sh             # RTL simulation of the program (run_rtl_gui.sh: waveforms)
bash run_gate_nogui.sh            # gate-level simulation; writes the core-port eVCD
bash run_zoix_fsim.sh             # Z01X: compile, good-machine replay, fault simulation
```

For another configuration add `--config <name>` to each script, and
`CONFIG=<name>` to `compile_sbst.sh` (which takes `-march` from the configuration):

```bash
bash run_synthesis.sh --config syn_polito_rv32im      # into gate/syn_polito_rv32im/
bash compile_sbst.sh CONFIG=syn_polito_rv32im
bash run_rtl_nogui.sh --config syn_polito_rv32im
```

Synthesis is needed once per configuration, and again only after RTL changes
or changes to that configuration.
Each command checks that its inputs are current: for instance, the gate
simulation refuses a program that was edited but not recompiled, and Z01X
refuses an eVCD older than the program or the netlist.

| Folder | Content |
| --- | --- |
| `sbst/` | `crt0.S` (startup), `vectors.S` (trap), `sbst_boot.S` (SBST routine), `main.S` (or `main.c` with `MAIN=main.c`), `link.ld` |
| `sbst/` (lab programs) | data-driven tests: `add_test.S` (table `add_vectors.inc`), `shift_test.S` (table `shift_vectors.inc`), `addsub_test.S`; build with `bash compile_sbst.sh MAIN=add_test.S`. Each table also sets `OBSERVE` (store every result, a signature, or nothing). Ready tables in `sbst/vectors/` |
| `zoix/` | `faults.sff` (fault list: the ALU by default), `faults_adder.sff`, `faults_shifter.sff`, `faults_regfile.sff`, `faults_core.sff` (use with `bash run_zoix_fsim.sh --faults <file>`), `strobe.sv` (AHB outputs, every cycle), `fsim.fmsh` |
| `atpg/`, `bin/stil2vectors.py` | optional: ATPG of the ALU adder with TestMAX (`tmax.sh` of the labs) and conversion of the STIL patterns into a table for `add_test.S` or `addsub_test.S` |
| `testbench/` | `cvw_tb.sv` (one core, RTL or gate, zero-wait AHB memory, exit mailbox `tohost` at `0x80040000`; every store in `stores.log` with its clock cycle), `waves.tcl` |
| `synthDC/scripts/` | `cvw_synth.tcl`, `cvw_wrapper.sv` (hierarchical compile that keeps `ieu/dp/alu` and `ieu/dp/regf`) |
| `run/<config>/` | every result of a configuration, in timestamped folders (`questa/`, `zoix/`, `synth/`); `questa/latest_rtl.json` and `latest_gate.json` name the last trial, `zoix/latest.json` the last fault simulation; not versioned |

The program ends by returning from `main`: `_exit` writes `(status << 1) | 1`
to `tohost`, and the testbench passes only on exit status 0.
`python3 bin/run_cvw.py clean` removes `run/` and the compiled program.
The labs use Questa for every logic simulation; `SIM=vcs` selects VCS where it is installed (not at LabInf).
