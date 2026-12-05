# Wideband 3–5 GHz Charge-Pump PLL

Cadence Virtuoso simulation project for a coarse/fine-tuned charge-pump PLL
implemented in a gpdk 45 nm CMOS environment. The design targets a 3–5 GHz
output range; the attached transient results show two operating points near
4.0 GHz and 4.4 GHz.

## Architecture

```text
Reference and feedback clocks
             │
             ▼
       Phase-frequency detector
             │
             ▼
          Charge pump
             │
             ▼
     Second-order loop filter
             │
             ▼
 Current-starved 3-stage ring VCO ──► internal ÷2 ──► PLL output
             ▲                                      │
             └──────────── feedback ÷40 ◄───────────┘
```

The ring VCO uses analog fine tuning and a SAR-style digital coarse-tuning
loop. A digital frequency comparator performs successive-approximation
coarse calibration. The VCO runs at approximately twice the PLL output
frequency; an internal divide-by-2 produces the 4.0/4.4 GHz output operating
points.

### Circuit schematics

![Top-level charge-pump PLL schematic](images/pll-top-level-schematic.png)

![Three-stage current-starved ring VCO schematic](images/vco-three-stage-ring-schematic.png)

## Simulation results

| Target output | Simulated output |
| ---: | ---: |
| 4.0 GHz | 3.99488 GHz |
| 4.4 GHz | 4.40798 GHz |

Cadence Virtuoso transient simulations report 7.02 fs integrated RMS jitter
and 1.49 mW locked-state power. These are simulation results, not
measurements from fabricated silicon.

### Selected simulation plots

![Coarse-tuning response](images/coarse-tuning-response.png)

![Fine-tuning response](images/fine-tuning-response.png)

![PLL output simulation near 4 GHz](images/pll-output-near-4ghz.png)

![PLL output simulation near 4.4 GHz with the reported RMS jitter result](images/pll-output-near-4-4ghz-jitter.png)

## Tools and files

- **Simulation:** Cadence Virtuoso / Spectre
- **Process environment:** gpdk 45 nm

This repository currently contains documentation and captured schematics /
simulation plots, not the editable Cadence design database or simulation
netlists. The results are therefore illustrative and cannot be reproduced
from this repository alone. Foundry PDK files and restricted process models
are not included.
