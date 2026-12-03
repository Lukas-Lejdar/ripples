# Cortical ripples

Course project for **NAIL087: Introduction to Computational Neuroscience I**.
The assignment investigates brief 80–150 Hz oscillatory bursts in local field
potential recordings from 64 electrodes in macaque primary visual cortex (V1),
comparing eyes-open and eyes-closed periods and coordination across electrodes.

## Project files

- `Ripple_project_neurosci_course.pdf`: assignment instructions.
- `data/ripple_band_project.ipynb`: lecturer-provided loading examples and ripple-detection code.
- `data/eyes.csv`: eye-state intervals.
- `data/ripples_paper_doostmohammadi.pdf`: reference paper on cortical ripples.
- `data/ripples_paper_xing.pdf`: reference paper describing the recordings.

## Recording data

Obtain the project data through the **Ripple project → data** link on the
[course page](https://csng.mff.cuni.cz/ikv1.html). The shared folder requires the
course password.

Place `LFP.nix` and, for the spike-coupling bonus, `spikes.nix` in `data/`.
These large recordings and the downloaded ZIP archive are excluded from Git.

## Planned analysis

1. Preprocess the LFP and compare power spectra between eye states.
2. Detect ripples and compare their properties and rates.
3. Examine the relationship between electrode distance and ripple-band envelope correlation.
4. Complete selected bonus analyses.

The final deliverables are an analysis notebook and a reproducible methods PDF.
