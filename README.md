# Custom IC Design (0.5 µm CMOS)

[한국어](README.ko.md)

Transistor-level design and full-custom layout from the Semiconductor CAD Lab course
(Sejong University, Fall 2025). All three projects are individual work.

**Tools:** Cadence Virtuoso, Siemens Calibre (DRC / LVS / PEX), Synopsys HSPICE

| Project | Level | Key results |
|---|---|---|
| [1. DP-TSPC D flip-flop](#1-dp-tspc-d-flip-flop) | Post-layout | 550 MHz, jitter 17 ps p-p (0.93 %), clk-to-Q 1.76 ns, 7.2 mW, 4,540 µm² |
| [2. 4:1 serializer](#2-41-serializer) | Schematic | 2 Gb/s, jitter 14.9 ps (2.98 %), 33 mW, 16.5 pJ/bit |
| [3. Logic cell layouts (6 cells)](#3-logic-cell-layouts-6-cells) | Post-layout | DRC/LVS clean, pre- vs. post-layout delay for each cell |

Only screenshots and measured results are included. Netlists, PDK files and process
parameters are not.

---

## 1. DP-TSPC D flip-flop

**Target:** at least 550 MHz with jitter below 1 % of the clock period (post-layout, V<sub>DD</sub> = 5 V).

**Why DP-TSPC:** in a conventional TSPC flip-flop, the internal node is charged through two
stacked PMOS transistors, which sets a long setup time (about 0.25 ns in [1]). The
double-precharge TSPC precharges both internal nodes while CLK is low, so evaluation only
needs a discharge path.

### Design steps

1. **Input conditioning.** CLK, D and Q did not reach full swing at first. I added
   tapered buffer chains and compared stage ratios of ×1.5 and ×2.0. Under this
   testbench load, ×1.5 gave lower delay and lower power-delay product, because the
   larger ×2.0 stages added more self-loading than drive.
2. **Sizing against the post-layout eye.**
   - Footer MN1 4.8 → 8.0 µm and input MN0 3.2 → 6.0 µm to speed up evaluation.
   - Output pull-up MP2 3.2 → 11.0 µm to fix a slow rising edge.
   - MN2 1.6 → 3.0 µm to reduce a split rising edge (MN0 kept at 2× MN2, as required in [1]).
   - Output stack MN3/MN4 3.5 µm to center the eye crossing.
3. **Layout fix for the remaining split edge.** Sizing narrowed the split but could not
   bring jitter under 1 %. Applying multi-finger layout to MP1 and MP2 removed it.
4. **Layout rules I followed:** CLK and D routed first on the shortest straight paths,
   gate contacts placed at minimum spacing to shorten poly runs, and shielding around the
   dynamic nodes.

### Results (post-layout)

| Metric | Value |
|---|---|
| Operating speed | 550 Mb/s (550 MHz) |
| Clock-to-Q delay | 1.76 ns |
| Jitter | 17 ps p-p (0.93 % of 1,818 ps), 7.14 ps RMS |
| Power | 7.2 mW (5 V × 1.44 mA) |
| Energy | 13.09 pJ/bit |
| Area | 57.91 × 78.4 µm = 4,540 µm² |

| Schematic | Layout |
|---|---|
| ![schematic](01-dp-tspc-dff/img/schematic.png) | ![layout](01-dp-tspc-dff/img/layout.png) |

| Post-layout transient (D / CLK / Q) | Eye diagram and jitter histogram |
|---|---|
| ![transient](01-dp-tspc-dff/img/post_layout_transient.png) | ![eye](01-dp-tspc-dff/img/eye_jitter.png) |

### Limitations

- Clock-to-Q (1.76 ns) takes about 97 % of the 1.818 ns period, so the setup margin left
  for the next stage is small. Splitting the output driver into one more stage would
  give more slack.
- Above 600 MHz, jitter exceeded 1 % and the eye became unstable.

---

## 2. 4:1 serializer

**Target:** maximum data rate with jitter below 3 %. Based on the transmitter in the
SK hynix GDDR6 paper [2]. **Schematic-level simulation only (no layout).**

### Design steps

- **Removed the main driver and feedback EQ filter.** Jitter from supply noise grows
  with the number of buffer stages n, and random jitter grows with √n [3]. Dropping
  the main driver shortens the path and cuts power; the pre-driver drives the load directly.
- **Optimized one stage at a time, from input to output:**
  1. *Sampler:* added a buffer after each sampler NAND to restore full swing.
  2. *Merging NAND:* split the series pull-down NMOS into two parallel paths and sized
     the PMOS larger (asymmetric P/N) to balance rise and fall times.
  3. *Output chain:* scaled stages by ×1.5 instead of ×2 (12.8 → 19.2 µm instead of
     25.6 µm), which gave sharper edges and lower jitter at this load.
- **Symmetry:** the same sizing on all four data paths (D0–D3) to avoid channel skew.
- **Multi-finger:** tried, but showed no meaningful difference at schematic level
  (layout parasitics are not modeled), so single-finger devices were kept.

### Results (schematic)

| Metric | Value |
|---|---|
| Data rate | 2 Gb/s |
| Jitter | 14.9 ps (2.98 % of UI) |
| Power | 33.0 mW (5 V × 6.6 mA) |
| Energy | 16.5 pJ/bit |

| Sampler (one of four) | Merging NAND and output stage |
|---|---|
| ![sampler](02-4to1-serializer/img/sampler_schematic.png) | ![output](02-4to1-serializer/img/output_stage_schematic.png) |

| din<0:3> → dout at 2 Gb/s | Eye diagram and jitter histogram |
|---|---|
| ![transient](02-4to1-serializer/img/transient_2gbps.png) | ![eye](02-4to1-serializer/img/eye_jitter.png) |

### Limitations

- Results are pre-layout. Layout parasitics would add delay and jitter.

---

## 3. Logic cell layouts (6 cells)

NAND2, NOR2, two D-latch types and two master-slave D flip-flop types
(Type 1: transmission-gate based, 16 transistors; Type 2: tristate-inverter based,
20 transistors). All passed Calibre DRC and LVS. Delays were measured before and after
PEX (50 % to 50 %).

| Cell | Size (µm) | Pre-layout avg. delay | Post-layout avg. delay | Increase | Max. speed (post) |
|---|---|---|---|---|---|
| NAND2 | 18.7 × 23.5 | 199.5 ps | 523 ps | +162 % | 1.91 GHz |
| NOR2 | 18.61 × 29.63 | 97 ps | 335 ps | +245 % | 2.90 GHz |
| D-latch Type 1 | 34.36 × 23.4 | 331 ps | 985 ps | +197 % | 1.015 GHz |
| D-latch Type 2 | 38.98 × 23.45 | 324 ps | 915 ps | +182 % | 1.09 GHz |
| DFF Type 1 | 73.4 × 25.5 | 2,530 ps | 5,775 ps | +128 % | 134.75 MHz |
| DFF Type 2 | 78.2 × 23.65 | 2,295 ps | 6,700 ps | +191 % | 105.9 MHz |

Max. speed is 1 / (post-layout average delay) for the gates and latches. For the
flip-flops, the clock-to-Q delay, the logic delay and the setup time were included.

| NAND2 | NOR2 | D-latch Type 1 |
|---|---|---|
| ![nand2](03-cell-layouts/img/nand2.png) | ![nor2](03-cell-layouts/img/nor2.png) | ![dlatch1](03-cell-layouts/img/dlatch_type1.png) |

| D-latch Type 2 | DFF Type 1 | DFF Type 2 |
|---|---|---|
| ![dlatch2](03-cell-layouts/img/dlatch_type2.png) | ![dff1](03-cell-layouts/img/dff_type1.png) | ![dff2](03-cell-layouts/img/dff_type2.png) |

**Follow-up:** the NOR2 fall delay grew from 44 ps to 270 ps (+513 %), the largest
increase of the six cells. I checked that result with a parasitic RC estimate in
[parasitic-rc-estimator](https://github.com/hongs0396-max/parasitic-rc-estimator).

---

## References

1. K.-Y. Chae, H.-J. Ki, I.-C. Hwang and S.-W. Kim, "Double precharge TSPC for high-speed
   dual-modulus prescaler," *IEEE TENCON*, 1999, pp. 609–612.
2. K.-D. Hwang et al., "A 16Gb/s/pin 8Gb GDDR6 DRAM ...," *IEEE ISSCC*, 2018.
3. X. Mo et al., "Design methodologies for low-jitter CMOS clock distribution,"
   *IEEE Open Journal of the Solid-State Circuits Society*, 2021.
