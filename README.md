<h1 align="center">Compute EOG Artifact SSP Projectors</h1>

<p align="center">
  Computes SSP (signal-space projection) projectors for eye-blink and eye-movement (EOG) artifacts in continuous MEG/EEG data with MNE-Python.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.673"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.673-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Computes SSP (signal-space projection) projectors for eye-blink and eye-movement (EOG) artifacts in continuous MEG/EEG data with MNE-Python.**

Detects EOG events (blinks and eye movements) in a continuous raw `.fif` recording and computes SSP projectors for them with `mne.preprocessing.compute_proj_eog`, then saves the projectors (`proj.fif`), a topomap of the projectors, EOG-evoked joint plots and an HTML report; `product.json` gives the number of projectors computed and shows the topomap. Use it to build EOG projectors to apply in later preprocessing. It needs a continuous raw `.fif` recording (`mne.io.read_raw_fif`; epoched files are not accepted) with an EOG channel, or a channel named by `ch_name`. Known issue: `main.py` also reads a `qrs_threshold` key that is neither registered nor in `config.json`, and `compute_proj_eog` has no such argument, so runs currently stop with an error (see Limitations).

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/projection` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.673](https://doi.org/10.25663/brainlife.app.673) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG recording (raw `.fif`) with an EOG channel, or a channel named by `ch_name`. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/projection` (tag `proj-eog`) | EOG SSP projectors (`proj.fif`). |
| `out_figs` | `generic/image/png` | Topomap of the EOG projectors (`eog_projectors.png`) and EOG-evoked joint plots (`eog_<i>.png`, one per channel type). |
| `out_report` | `report/html` | HTML report with the projectors (`report.html`). |

<details>
<summary><b>Parameters</b> (20)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tmin` | number | `required` | Start of the epochs around each detected EOG event, in seconds relative to the event. |
| `tmax` | number | `required` | End of the epochs around each detected EOG event, in seconds relative to the event. |
| `n_grad` | number | `required` | Number of SSP vectors for gradiometers. |
| `n_mag` | number | `required` | Number of SSP vectors for magnetometers. |
| `n_eeg` | number | `required` | Number of SSP vectors for EEG. |
| `l_freq` | number | `required` | Filter low cut-off frequency for the data channels, in Hz. |
| `h_freq` | number | `required` | Filter high cut-off frequency for the data channels, in Hz. |
| `average` | boolean | `required` | Compute the SSP vectors after averaging the EOG-locked epochs. |
| `filter_length` | string | `required` | Filter length used for the EOG channel and the data channels, as a duration string such as `10s`. |
| `ch_name` | string | `required` | Name of the EOG channel used to detect events. Blank (converted to `None`) uses the recording's EOG channel(s). |
| `avg_ref` | boolean | `required` | Add an EEG average-reference projector. |
| `no_proj` | boolean | `required` | Exclude the SSP projectors already present in the input file. |
| `event_id` | number | `required` | Event ID assigned to the detected EOG events. |
| `eog_l_freq` | number | `required` | Low cut-off frequency (Hz) of the band-pass applied to the EOG channel for event detection. |
| `eog_h_freq` | number | `required` | High cut-off frequency (Hz) of the band-pass applied to the EOG channel for event detection. |
| `tstart` | number | `required` | Start the artifact detection after `tstart` seconds. |
| `qrs_threshold` | not applicable | `required` | Read by `main.py` and passed to `compute_proj_eog`, which has no such argument; not in the registration or `config.json`. See Limitations. |
| `filter_method` | enum | `required` | Filtering method: `fir` or `iir`. |
| `iir_params` | string | `required` | Parameters for IIR filtering, used only when `filter_method` is `iir`; blank (converted to `None`) uses MNE's default 4th-order Butterworth (see `mne.filter.construct_iir_filter()`). Passed to MNE as given, without parsing. |
| `meg` | enum | `required` | `separate` computes the MEG projectors for magnetometers and gradiometers separately; `combined` computes them jointly (requires `n_mag == n_grad`). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.673](https://doi.org/10.25663/brainlife.app.673).
2. Select the input `mne`: a `neuro/meeg/mne/raw` dataset from your project (continuous data; epoched data are not accepted).
3. Adjust the EOG detection and SSP parameters if needed (the form is pre-filled with the registered values).
4. Press **Execute**.
5. The EOG projectors (`proj.fif`), the figures and the HTML report (`report.html`) are saved to your project.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its `brainlife_utils` submodule:

   ```bash
   git clone --branch v1.0 --recurse-submodules https://github.com/BrainlifeMEEG/SSP-projectors-EOG.git
   cd SSP-projectors-EOG
   ```

2. Create a `config.json` with the input path and the parameters:

   ```bash
   cat > config.json <<'EOF'
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "tmin": -0.2,
       "tmax": 0.2,
       "n_grad": 2,
       "n_mag": 2,
       "n_eeg": 2,
       "l_freq": 1.0,
       "h_freq": 35.0,
       "average": true,
       "filter_length": "10s",
       "ch_name": "",
       "avg_ref": false,
       "no_proj": false,
       "event_id": 998,
       "eog_l_freq": 1,
       "eog_h_freq": 10,
       "tstart": 0.0,
       "filter_method": "fir",
       "iir_params": "",
       "meg": "separate"
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The results are written to `out_dir/`, `out_figs/` and `out_report/`, and `product.json` is written to the current directory. With the current `main.py` this run stops at the `qrs_threshold` problem described under Limitations.

## Configuration Parameters

The input path is the config key `mne` (a raw `.fif` file); the other keys are the parameters below. `main.py` reads every key with `config[...]` and has no fallback, so each key must be present in `config.json`; a blank string (`""`) is converted to `None` before use. Except for `qrs_threshold` (not registered) and `return_drop_log` (registered as `true`, `false` in the shipped `config.json`; `main.py` ignores it), the brainlife.io form is pre-filled with registered values that are the same as in the `config.json` shipped with the App.

| key | type | default | description |
|---|---|---|---|
| `tmin` | number | `required` | Start of the epochs around each detected EOG event, in seconds relative to the event. |
| `tmax` | number | `required` | End of the epochs around each detected EOG event, in seconds relative to the event. |
| `n_grad` | number | `required` | Number of SSP vectors for gradiometers. |
| `n_mag` | number | `required` | Number of SSP vectors for magnetometers. |
| `n_eeg` | number | `required` | Number of SSP vectors for EEG. |
| `l_freq` | number | `required` | Filter low cut-off frequency for the data channels, in Hz. |
| `h_freq` | number | `required` | Filter high cut-off frequency for the data channels, in Hz. |
| `average` | boolean | `required` | Compute the SSP vectors after averaging the EOG-locked epochs. |
| `filter_length` | string | `required` | Filter length used for the EOG channel and the data channels, as a duration string such as `10s`. |
| `ch_name` | string | `required` | Name of the EOG channel used to detect events. Blank (converted to `None`) uses the recording's EOG channel(s). |
| `avg_ref` | boolean | `required` | Add an EEG average-reference projector. |
| `no_proj` | boolean | `required` | Exclude the SSP projectors already present in the input file. |
| `event_id` | number | `required` | Event ID assigned to the detected EOG events. |
| `eog_l_freq` | number | `required` | Low cut-off frequency (Hz) of the band-pass applied to the EOG channel for event detection. |
| `eog_h_freq` | number | `required` | High cut-off frequency (Hz) of the band-pass applied to the EOG channel for event detection. |
| `tstart` | number | `required` | Start the artifact detection after `tstart` seconds. |
| `qrs_threshold` | not applicable | `required` | Read by `main.py` and passed to `compute_proj_eog`, which has no such argument; not in the registration or `config.json`. See Limitations. |
| `filter_method` | enum | `required` | Filtering method: `fir` or `iir`. |
| `iir_params` | string | `required` | Parameters for IIR filtering, used only when `filter_method` is `iir`; blank (converted to `None`) uses MNE's default 4th-order Butterworth (see `mne.filter.construct_iir_filter()`). Passed to MNE as given, without parsing. |
| `meg` | enum | `required` | `separate` computes the MEG projectors for magnetometers and gradiometers separately; `combined` computes them jointly (requires `n_mag == n_grad`). |

The `config.json` shipped with the App and the registration also carry `copy` and `return_drop_log`. `main.py` does not read them: it always passes `copy=True` and `return_drop_log=False`, so changing them has no effect.

## Technical Details

### Projector computation

`mne.preprocessing.compute_proj_eog` filters the EOG channel (`eog_l_freq` to `eog_h_freq`) and finds the EOG events (peaks of blinks and eye movements), filters the data channels (`l_freq` to `h_freq`), cuts epochs from `tmin` to `tmax` around the events, averages them if `average` is true, and derives `n_grad`, `n_mag` and `n_eeg` SSP vectors from the result. `main.py` calls it with `copy=True`, `reject=None`, `flat=None` and `bads=[]`, so the input data are not modified and no epoch rejection or additional bad channels are applied; the recording is loaded into memory by MNE. The projectors are written with `mne.write_proj`.

### Figures and report

- `out_figs/eog_projectors.png` is the topomap of the computed projectors (`mne.viz.plot_projs_topomap`), also shown in `product.json`.
- `out_figs/eog_<i>.png` are the joint plots (`Evoked.plot_joint`) of the average of `mne.preprocessing.create_eog_epochs(raw)` baseline-corrected over the whole epoch. That call uses MNE's own defaults: the config keys above (`ch_name`, `eog_l_freq`, `tmin`, ...) are not forwarded to it.
- `out_report/report.html` is an `mne.Report` with the projectors (`Report.add_projs`).

## Limitations

- The input must be continuous raw data read with `mne.io.read_raw_fif`; epoched `.fif` files are not accepted. The recording needs an EOG channel (type `eog`), or its name in `ch_name`; without either, MNE raises "No EOG channel(s) found".
- `main.py` reads `config['qrs_threshold']` and passes it to `mne.preprocessing.compute_proj_eog(...)`. That key is not in the registration or in `config.json`, so the run stops with a `KeyError`; and if the key were added, MNE would raise a `TypeError` because `compute_proj_eog` has no `qrs_threshold` argument (it belongs to the ECG counterpart, `compute_proj_ecg`). This is a code/config inconsistency that this README documents and does not fix.
- The EOG-evoked joint plots are saved with `for i, fig in enumerate(plot_joint())`. MNE returns a list of figures only when the data have several channel types; with a single channel type it returns one figure and this loop raises a `TypeError`.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Compute EOG Artifact SSP Projectors. brainlife.io App. [doi:10.25663/brainlife.app.673](https://doi.org/10.25663/brainlife.app.673)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Saeed Zahran (https://github.com/zahransa)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
