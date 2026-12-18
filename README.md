[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001466-blue)](https://doi.org/10.82901/nemar.nm001466)

# Listening to a consonant chord progression during live face-to-face gaze enhances neural activity in social systems

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1523%2Fjneurosci.1116--25.2026-blue)](https://doi.org/10.1523/jneurosci.1116-25.2026)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Included in this dataset are the data collected from self-reported typically developing participants engaged in a dyadic music listening task in which two individuals sat across from each other while listening to musical stimuli with a structured chord or predictable progression (Chord Progression [...]


## Citation and contact

Watts, Dash. "Listening to a consonant chord progression during live face-to-face gaze enhances neural activity in social systems". https://dataverse.yale.edu/citation?persistentId=doi:10.60600/YU/YD0KXW. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source

- Repository: doi (doi:10.60600/yu/yd0kxw)
- Dataset DOI: https://doi.org/10.60600/yu/yd0kxw
- URL: https://dataverse.yale.edu/citation?persistentId=doi:10.60600/YU/YD0KXW
- Creators (repository metadata): Watts, Dash
- Publication year: 2026
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/legalcode)
- Associated paper: doi:10.1523/jneurosci.1116-25.2026 (Listening to a Consonant Chord Progression during Live Face-to-Face Gaze Enhances Neural Activity in Social Systems) [dataset config (reviewed)]


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: in accordance with approved guidelines established by the Yale University Human Investigation Committee (HIC #1501015178).


## At a glance

- 19 participant(s); 152 SNIRF recording(s); task(s): unknown; device (sidecar): Shimadzu LABNIRS; sampling 30.303 Hz (conversion is preserving BIDS structure; details in Conversion below).

## Contents of this copy

- Recordings converted: 152 of 152 selected (table files in the release); subjects: 19; total duration: 5.509 h.
- fNIRS recording files found by the census, by format: {'table': 152}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'xlsx': 479, '': 171, 'mat': 84, 'jpg': 40, 'obj': 40, 'mtl': 40, 'mp3': 24}. They stay available from the source repository.
- Not converted: per-run .mat files (P<nn>_*.mat), stimulus mp3 files.
- Tasks (BIDS task labels): unknown.
- Device (census): Shimadzu.
- Signal type (census): vendor binary (Shimadzu .omm).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 54720}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 19 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Participants were adults (20 men, 18 women, 2 nonbinary; 37 right-handed, 3 left-handed) who were at least 18 years (mean age: 27.2 ± 9.6 years) and self-report"
- Paper text on mean age (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Participants were adults (20 men, 18 women, 2 nonbinary; 37 right-handed, 3 left-handed) who were at least 18 years (mean age: 27.2 ± 9.6 years) and self-report"
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Participants were adults (20 men, 18 women, 2 nonbinary; 37 right-handed, 3 left-handed) who were at least 18 years (mean age: 27.2 ± 9.6 years) and self-report"

## Conversion

- signal tables were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, one channel per source-detector pair and wavelength); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: Shimadzu OMM binary: 3937 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 3939 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 3940 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 3941 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 3942 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 3943 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 3944 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 3945 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 3946 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release); Shimadzu OMM binary: 5623 records of 978 bytes at offset 11515545; 120 of 120 channels carry light; three raw intensities per channel written as CW amplitude (unit not stated); wavelengths = nominal 780/805/830 nm, the header table gives the measured per-emitter values (medians [np.float64(779.0), np.float64(807.0), np.float64(826.0)] nm); source/detector = Shimadzu channel number (probe .inf not in the release).

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 780.0, 805.0, 830.0 | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13086250/fullTextXML (Materials and Methods > Functional NIRS signal acquisition) | Hemodynamic signals were acquired using three wavelengths of light (780, 805, and 830 nm) | paper |
| Sampling frequency (Hz) | 30.303 | per-record float64 time stamps in every .OMM (152 files) | time stamps step 0.033 s (1/0.033 = 30.303 Hz) | derived-from-data |
| Device | Shimadzu LABNIRS | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13086250/fullTextXML | an 80-fiber multichannel, continuous-wave fNIRS system (LABNIRS, Shimadzu) | paper |
| Channel kinds | raw CW light intensity at 780/805/830 nm per Shimadzu channel (NIRSCWAMPLITUD... | scripts/fnirs_bids/readers_shimadzu_omm.py (branch fnirs-facts-readers, commit b7bec7c); byte layout in a release file (.md) | record = float64 time, 8 B mark, uint16 nch, nch x (uint16 unidentified + 3 uint16 intensities) | stated |
| Channel layout | big-endian; header strings + wavelength table, 0x20 fill to 11515545, then 97... | a release file (.md) | records (978 B): float64 time (s; 0.033 s steps), 8 bytes mark, uint16 nch (= 120), 120 x 4 uint16 | stated |
| Path length | sd_distance_mm=None; dpf=None | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13086250/fullTextXML | not stated in the extracted text | paper |

- Flag: Sampling frequency (Hz) not stated by the release or its paper; the value comes from the device specification, a software convention or a test on the data (see Confidence), not from the dataset.
- Wavelengths (nm): file header wavelength table (stated): 3 x 40 float64 per emitter, ranges [[776.0, 801.0, 825.0], [783.0, 810.0, 828.0]], medians [779.0, 807.0, 826.0]
- Sampling frequency (Hz): paper: "Signals were recorded at 30 Hz." (PMC13086250)
- Channel kinds: 360 channels = 120 Shimadzu channels x 3 wavelengths; the small 4th value per channel is not written
- Path length: probe file (the probe .inf file named in the OMM header) (named in header) is not in the release

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 728 events across all 152 runs (one `*_events.tsv` per run). `trial_type` stores the numeric `mark` byte from the Shimadzu `.OMM` binary record (not a condition or stimulus name):
  - `2` (152 events, once per run at `onset = 0.0 s`): Shimadzu `.OMM` recording-start marker (`0x02`).
  - `64` (576 events, 4 per run in 144 of 152 runs at approximately `5 s`, `35 s`, `65 s`, and `95 s`; 8 runs contain only the `2` start marker): Shimadzu `.OMM` external trigger pulse (`0x40`) marking the four stimulus-block onsets within each ~130 s run.
  - `duration` is `n/a` (the `.OMM` mark byte records onsets only) and `value` is `1.0` for all events.
- Recovering the four 2 x 2 experimental conditions (`NoFaceMusic`, `FaceMusic`, `NoFaceScrambled`, `FaceScrambled`): the `.OMM` binary files do not encode condition labels, so they are not stored in `*_events.tsv`. However, the run-level condition mapping is recoverable from the pinned Yale Dataverse release (`doi:10.60600/yu/yd0kxw`, version 1) in `SocialMusic_forDataverse.xlsx` (https://dataverse.yale.edu/file.xhtml?fileId=41015, sheet `NIRS data excel sheet`, referred to as `SocialMusic_forDryad.xlsx` in the upstream `README.md`), which maps each dyad `ID` (`1`–`20`, corresponding to `sub-01`–`sub-20`; dyad 3 / `P03D` has no `.OMM` files) and `.OMM` `FileName` to its `Run Name` (`Scrambled` = paper's "No Chord Progression" condition; `Music` = "Chord Progression"). Within each `sub-<NN>`, BIDS `run-1` through `run-8` follow the chronological `.OMM` filename order in `P<NN>D/P<NN>/` (verified 152/152 against `RecordingDuration`).

## Known gaps

- dyad split: one OMM = two participants (two-person 40-channel probe); channel-to-participant map is in the probe .inf, not released.
- channel k written as S<k>_D<k> (emitter/detector per channel not in the release).
- file name prefixes vary between dyad folders.

## Source data, code and quality checks

- Conversion scripts and quality-check summaries are hosted separately in the converter repository cited in `dataset_description.json` (`GeneratedBy[0].CodeURL`); no standalone processing script is bundled in this BIDS release.
- Conversion QC summary: unit check OK; channel layout consistent across recordings, with 8 runs lacking trigger `64` markers.

## Paper and verification

- Paper: Dash A. Watts (first author) (2026). Listening to a Consonant Chord Progression during Live Face-to-Face Gaze Enhances Neural Activity in Social Systems. Journal of Neuroscience. https://doi.org/10.1523/jneurosci.1116-25.2026
- Association with this dataset: confirmed (data statement: Yale Dataverse record with the paper's title; README describes the dyadic music listening data / deposit ReferencesAndLinks doi:10.60600/yu/yd0k [...]; N: 20 dyads (40 participants) / deposit 19 sub-* folders, 152 recordings (OMM exports hold both members of a dyad); task: consonant chord progression vs unstructured music with face / no-face gaze / deposit TaskName unknown; device: Shimadzu LABNIRS, 780/805/830 nm, 30 Hz, 20 emitters + 20 detectors and 29 channels per participant / deposit Shimadzu LABNIRS, 30.303 Hz, 780/805/830, [...]; authors: Watts D.A. et al., Hirsch lab (J Neurosci 2026) / deposit Authors: Watts, Dash).
- Checked against this deposit at commit 2ef9b3ec0dea (paper-to-deposit verification against doi:10.1523/jneurosci.1116-25.2026).
- Agrees (3): device.make (Shimadzu); device.wavelengths_nm (780, 805, 830); device.sampling_rate_hz (30).
- Filled in from the paper (2): ManufacturersModelName = LABNIRS in *_nirs.json (152 files) (doi:10.1523/jneurosci.1116-25.2026, page 4, paragraph 44; note: 80-fiber system shared by the two members of a dyad); EthicsApprovals = in accordance with approved guidelines established by the Yale University Human Investigation Committee (HIC #1501015178 [...] in dataset_description.json (doi:10.1523/jneurosci.1116-25.2026, page 3, paragraph 23).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (9): placement.sd_distance_mm (30); placement.holder (cap in three sizes (60, 56.5 or 54.5 cm)); placement.regions (bilateral temporoparietal junction, inferior frontal gyrus, middle frontal gyrus); placement.digitized (yes); placement.digitizer (structure.io 3D scanner (Occipital) with FieldTrip); participants.age_mean (27.2); participants.age_sd (9.6); participants.age_unit (years); participants.population (adults).
- Disagrees (4): placement.n_sources: deposit 120, paper 20; placement.n_detectors: deposit 120, paper 20; placement.n_channels: deposit 120, paper 29; participants.n: deposit 19, paper 40. The data were kept; see Known issues.
- Ethics (paper): "in accordance with approved guidelines established by the Yale University Human Investigation Committee (HIC #1501015178)" (doi:10.1523/jneurosci.1116-25.2026, page 3, paragraph 23); consent: "All participants provided written informed consent in accordance with approved guidelines".

## Known issues

- Paper/report check, placement.n_sources: the paper states 20 (doi:10.1523/jneurosci.1116-25.2026, page 5, paragraph 47); the deposited data show 120 (match note: per participant). The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_detectors: the paper states 20 (doi:10.1523/jneurosci.1116-25.2026, page 5, paragraph 47); the deposited data show 120 (match note: per participant). The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_channels: the paper states 29 (doi:10.1523/jneurosci.1116-25.2026, page 5, paragraph 47); the deposited data show 120. The data were kept as released (raw data are the reference).
- Paper/report check, participants.n: the paper states 40 (doi:10.1523/jneurosci.1116-25.2026, page 3, paragraph 22); the deposited data show 19 (match note: 20 dyads = 40 people). The data were kept as released (raw data are the reference).
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 152 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Source files not included in this release

The original upstream files that the BIDS conversion was made from (1 x .json) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.
