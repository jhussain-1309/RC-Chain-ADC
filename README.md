# Dual-mode RC-chain ADC (N = 4, SKY130) — final design (comparator V2)
## System block diagram

![Dual-mode RC-chain ADC - complete system](docs/dual_adc_system_block_diagram.svg)

This is an amplifier-less, 4th-order RC-chain ADC with one select pin, `sel`:

| sel | Mode | Clock fs | Band fB | Stage C | VCO on |
|---|---|---|---|---|---|
| 0 | high bandwidth (`hbw`) | 760 MHz | 10 MHz | 2.1 pF | 760 MHz ring (clkgen) |
| 1 (= VDD) | low bandwidth (`lbw`) | 34.2 MHz | 450 kHz | 2.1 + 44.57 = 46.67 pF | 34.2 MHz ring (lbw_clkgen) |

**Step-by-step run instructions: see `HOW_TO_RUN.md`.**

OSR = 38 in both modes. Both modes share:

- R = 4931.2 Ω and the RZ DACs (pulse 0.8–1.3 Ts, 2× current)
- IREF = 10 µA
- the comparators, PTAT bias and retiming
- one set of 4 × 256 reconstruction-filter coefficients

**Comparator V2:**

- preamp with 20 kΩ poly loads (3.3 kΩ in stage 4) and a 50 µA tail
- StrongARM latch with precharged inner nodes lx/ly
- ratioed SR latch with keepers

The SKY130 ngspice models are in `DUAL_ADC_N4_SKY130_v2/pdk/`. Nothing else needs to be installed apart from the tools below.

---

## 1. Requirements

- Linux (or WSL) with **python3** (standard library only).
- **ngspice ≥ 41 with OSDI** (Verilog-A) support. Check with `ngspice -v`.
- **xschem** is only needed to open or edit the schematics. The corner run does not use it.

## 2. Run all corners — one command

```bash
unzip DUAL_ADC_N4_SKY130_V2_final.zip
cd DUAL_ADC_N4_SKY130_V2_final
./run_all_corners.sh --smoke      # 1) ~10 min: checks ngspice, PDK and Verilog-A load (no SNDR)
./run_all_corners.sh              # 2) all 45 corners, sel = 0 and sel = 1 (90 simulations)
```

Progress is printed live, one line per finished simulation:

```
[12/90] v2_lbw_chip_ss_m40C_1.62V   SNDR 54.6 dB  SFDR 61.7 dB  P 2.6 mW  (104 min, total 21.3 h)
```

Results go to `results/` and are updated after every run:

| File | Content |
|---|---|
| `results/summary.md` | one table per mode, with SNDR min/max |
| `results/summary.csv` | all numbers: SNDR, SNR, SFDR, ENOB, total power, power of each comparator, iext |
| `results/iext_trim.csv` | clock current used at each corner and the clock frequency it gives |
| `results/runs/<run>/` | netlist (`.cir`) and full `ngspice.log` of each run |

**Restart-safe:** if the job stops, run the same command again. Finished runs are skipped; use `--rerun` to force them.

### What happens for each corner

1. **Clock trim.** The on-chip VCO is current-controlled. Short clock-only simulations (secant search) find the off-chip current `iext` that gives exactly 760 MHz (sel = 0) or 34.2 MHz (sel = 1) at that process, temperature and VDD. This is the same as trimming iext on the real chip. The values are cached in `iext_trim.csv`.
2. **Complete-chip simulation with bond wires** (`tb_dual_chip_v2_bondwire_hbw`, 4.2 µs, or `tb_dual_chip_v2_bondwire_lbw`, 68.9 µs). The chip `dual_adc_chip_v2` contains the ADC, PTAT bias, dual clock, pad drivers on their own vdd_io / vss_io, and 100 pF decoupling per supply pin. Every pin, including `sel`, goes through a bond wire of 0.5 Ω + 3 nH, with 1 pF pad capacitance. The Verilog-A reconstruction filter sits off-chip. These runs use the fast solver setting (reltol 1e-3), which reads about 3 dB pessimistic. For the ADC with ideal supplies, use `--tb adc` (reltol 1e-4).
3. **Analysis.** The Verilog-A reconstruction filter rebuilds the input. A 2048-point FFT then gives SNDR, SNR, SFDR and ENOB in the signal band.

### Corners

| Set | Corners | Simulations (both modes) |
|---|---|---|
| `full` (default) | process tt, ss, ff, sf, fs × T −40, 27, 125 °C × VDD 1.62, 1.80, 1.98 V = 45 | 90 |
| `standard` | tt/ss/ff/sf/fs at 27 °C 1.8 V, plus ss −40 °C 1.62 V, ff 125 °C 1.98 V, sf −40 °C 1.62 V, fs 125 °C 1.98 V = 9 | 18 |
| `quick` | tt, 27 °C, 1.8 V | 2 |

VDD is applied to every supply. In sel = 1 it is also applied to `sel`. These stay fixed at every corner:

- VCM and VDUMP at 0.9 V
- IREF at 10 µA
- the input: 0.72 V amplitude, 4.824 MHz (hbw) or 217.1 kHz (lbw)

### Run time

On one CPU core, a 760 MHz run takes about 1 h and a 34.2 MHz run about 1.5–2 h. The full set is about 125 core-hours.

Each ngspice uses about 2 threads with KLU, so `--jobs` defaults to half the CPU threads. On a 32-thread machine, 16 jobs run at once and the full set takes about 8 h. The script prints its estimate when it starts.

### Options

```
--set full|standard|quick        corner set (default full)
--corners tt:27:1.8,ss:-40:1.62  own list of process:temp:vdd
--modes hbw | lbw | hbw,lbw      hbw = sel 0 (760 MHz), lbw = sel 1 (34.2 MHz); default both
--tb chip | adc | both           chip (default) = complete chip with bond wires (0.5 Ω + 3 nH) on every pin, pad drivers, decaps
                                 adc = ADC + on-chip PTAT + clock with ideal supplies (no bond wires)
--jobs N                         simulations in parallel
--no-trim                        skip the clock trim, use the built-in iext tables / estimate
--keep-waves                     keep the wrdata waveform files (large)
--out DIR                        results folder
--dry-run                        list the runs only
```

Example: 9 corners in sel = 1, 8 in parallel:

```bash
./run_all_corners.sh --modes lbw --set standard --jobs 8
```

---

## 3. Open the schematics (GUI)

```bash
bash DUAL_ADC_N4_SKY130_v2/open.sh tb_dual_adc_v2_lbw      # or tb_dual_adc_v2_hbw, tb_dual_clk, ...
```

Set the corner in the testbench text block:

- `.lib ... sky130.lib.spice tt`
- `.temp 27`
- `.param vsel=... vddv=... iext=...`

Then click Netlist and Simulate. Run one simulation at a time.

After editing a schematic, run `sim/make_netlists.sh` (needs xschem) so the corner runner uses the new netlists.

## 4. Package contents

```
run_all_corners.sh            one-command corner run
sim/run_corners.py            corner runner (trim + ADC runs + reports)
sim/make_netlists.sh          regenerate sim/netlists/ from the schematics
sim/netlists/v2/              ready netlists: tb_dual_adc_v2_hbw/lbw, tb_dual_chip_v2_bondwire_hbw/lbw, tb_dual_clk
DUAL_ADC_N4_SKY130_v2/        complete design (README.txt has the circuit details)
   pdk/sky130A/               SKY130 ngspice models (all process corners)
   xschem/adc/                dual_adc_n4_rz_v2, cap_sel, DACs, retiming DFFs, RZ enable
   xschem/bias_clock/         dual_clkgen, clk_mux, 760 MHz and 34.2 MHz VCOs, PTAT bias
   xschem/comparator/         lk_comparator_v2, lk_comparator_lp_v2
   xschem/chip/               dual_adc_chip_v2 (complete chip with pads), bond wire, pad buffer
   xschem/veriloga/           reconstruction filters, PTAT and clock models (.va + compiled .osdi)
   xschem/testbenches/        all testbenches
   docs/                      schematic pictures (incl. dual_adc_chip_v2, bondwire, both bond-wire testbenches), iext and PTAT tables
```

## 5. Known results (tt, 27 °C, 1.8 V, on-chip PTAT + clock)

| Mode | SNDR | SNR | SFDR | Total power |
|---|---|---|---|---|
| sel = 0 (760 MHz, 10 MHz band) | 59.38 dB | 61.77 dB | 63.1 dB | 3.79 mW |
| 34.2 MHz, same circuit without the mode switch | 61.85 dB | 64.5 dB | 65.2 dB | 2.20 mW |
| 34.2 MHz, chip + bond wires (fast solver) | 54.59 dB | 55.5 dB | 61.7 dB | 2.20 + 0.40 mW pads |
| 760 MHz, chip + bond wires (fast solver) | 55.0 dB | — | — | 3.40 mW |

The bond-wire rows come from the same circuits without the mode switch. The ground bounce (about 35 mVpp) sets a shared limit near 54–55 dB.

Dual clock check (`tb_dual_clk`, iext 98 µA): 749 MHz with sel = 0 and 34.8 MHz with sel = 1. The unused oscillator stops.

## 6. Troubleshooting

| Message | Fix |
|---|---|
| `ngspice not found` | Install ngspice ≥ 41 and put it in PATH. |
| `pre_osdi ... failed` / unknown model `rc_adc_recon_*` | Your ngspice has no OSDI support, or a different OSDI version. Two compiled versions are included (`*_osdi03`, `*_osdi05`). Otherwise recompile: `openvaf rc_adc_recon_rz.va` (and `rc_adc_recon_lbw.va`) in `xschem/veriloga/`. |
| Run marked `FAILED` | Read `results/runs/<run>/ngspice.log`. Timestep errors at extreme corners usually clear with `--rerun`. |
| Trim says the clock "did not start" | The run continues with the estimated iext. Check that corner with `tb_dual_clk` in the GUI. |
| About 44 dB at sel = 0 | The 4.2 µs testbench was shortened, so the start-up (~1.2 µs) falls inside the FFT window. Keep `.tran` at 4.2 µs. |
