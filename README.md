# AC Gain Analysis of CNTFET Amplifier

AC gain analysis of single-stage, two-stage and three-stage common-source amplifiers built with gate-all-around carbon nanotube field-effect transistors (GAA-CNTFETs) on an 11 nm technology node.

## What this project is

Scaling silicon MOSFETs below about 10 nm runs into short-channel effects, drain-induced barrier lowering (DIBL) and poor on/off ratios. The CNTFET is a candidate replacement. Its channel is one or more carbon nanotubes (CNTs), which give good gate control and low leakage.

This project asks: **which CNTFET device parameters give the highest AC gain in a common-source amplifier, and how does the gain scale when stages are cascaded?** Four parameters are swept one at a time, each time keeping the earlier winners fixed:

1. number of CNTs (channels) in the device
2. CNT diameter, which is set by the chirality
3. gate oxide thickness (`tox`)
4. gate dielectric material (`kox`)

## Circuits

- Single-stage common-source amplifier
- Two-stage cascade
- Three-stage cascade

All three use GAA-CNTFETs. The same sweeps were run on each, and the parameter values that gave the maximum AC gain were selected.

## Device model and simulation approach

The amplifiers are simulated at circuit level with the Stanford University **Virtual Source CNTFET (VS-CNTFET)** compact model, a physics-based model for sub-10 nm CNTFETs calibrated against experimental data. The compact model replaces device-level TCAD simulation. The circuit simulator is **Synopsys HSPICE**. It solves the model together with the amplifier circuit, first for the DC operating point and then for the AC frequency response. References for the model:

- C. S. Lee, E. Pop, A. D. Franklin, W. Haensch, H.-S. P. Wong, "A compact virtual-source model for carbon nanotube FETs in the sub-10-nm regime, Part I: Intrinsic elements," *IEEE Trans. Electron Devices*, vol. 62, no. 9, pp. 3061-3069, 2015.
- C. S. Lee, E. Pop, A. D. Franklin, W. Haensch, H.-S. P. Wong, "A compact virtual-source model for carbon nanotube FETs in the sub-10-nm regime, Part II: Extrinsic elements, performance assessment, and design optimization," *IEEE Trans. Electron Devices*, vol. 62, no. 9, pp. 3070-3078, 2015.
- J. Luo et al., "Compact model for carbon nanotube field-effect transistors including nonidealities and calibrated with experimental data down to 9-nm gate length," *IEEE Trans. Electron Devices*, vol. 60, no. 6, pp. 1834-1843, 2013.

## Parameter sweeps

Each sweep changes one parameter and holds the others fixed. A DC analysis first finds the operating point that gives the maximum gain for each configuration.

| Step | Swept parameter | Range | Chosen value | Reason |
|------|-----------------|-------|--------------|--------|
| 1 | Number of CNTs | varied (gain rises with count) | **40** | Best swing and gain. More tubes make the device wider, since adjacent CNTs need at least 4 nm pitch to avoid fringing effects |
| 2 | CNT diameter | 0.79 to 1.72 nm (see below) | **1.25 nm**, chirality (16, 0) | Highest gain. Also low power |
| 3 | Oxide thickness `tox` | 1 to 3 nm | **1 nm** | Thinner oxide gives slightly higher gain |
| 4 | Dielectric constant `kox` | 3.9 to 24 (see below) | **24** (ZrO2) | Gain rises with `kox` |

**Diameters and chiralities simulated**

| Chiral vector (n, 0) | Diameter (nm) |
|----------------------|--------------:|
| (10, 0) | 0.79 |
| (14, 0) | 1.10 |
| (16, 0) | 1.25 |
| (20, 0) | 1.59 |
| (22, 0) | 1.72 |

**Gate dielectrics simulated**

| Material | `kox` |
|----------|------:|
| Silicon dioxide (SiO2) | 3.9 |
| Hafnium silicate (HfSiO4) | 11 |
| Hafnium dioxide (HfO2) | 16 |
| Zirconium dioxide (ZrO2) | 24 |

## Results

With 40 CNTs, 1.25 nm diameter, `tox` = 1 nm and `kox` = 24, the maximum AC gain is:

| Configuration | AC gain |
|---------------|--------:|
| Single stage | **19.102 dB** |
| Two stages | **38.26 dB** |
| Three stages | **56.34 dB** |

Gain in dB roughly doubles for two stages and triples for three, as expected for a cascade: each stage contributes about the same gain in dB.

## Why the trends look this way

- **More CNTs, higher gain.** Parallel tubes lower the channel resistance, so more current flows. The gain saturates in practice because the device width grows with tube count.
- **Larger diameter, higher gain.** Diameter sets the band gap and threshold voltage. The 1.25 nm tube was chosen for high gain at low power.
- **Thinner oxide, higher gain.** A thinner oxide raises the gate capacitance and lowers the threshold voltage. More carriers flow for the same gate voltage, which raises the current and the gain.
- **Higher `kox`, higher gain.** Thinner oxides leak more. High-k dielectrics keep the gate capacitance high without needing the oxide to be extremely thin, so they help gain while limiting leakage.

## Repository status

This repository currently holds the project description and results. The simulation input files, model files and plots are not yet included, and the HSPICE version is not yet recorded. They will be added under `simulation/` and `plots/`, and the README will be updated with run instructions.
