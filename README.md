[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000776-blue)](https://doi.org/10.82901/nemar.nm000776)

# fNIRS Dataset of Gait-Related Ankle Activity across Healthy and Drop Foot Patients


[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.3389%2Ffnrgo.2026.1726286-blue)](https://doi.org/10.3389/fnrgo.2026.1726286)

BIDS-NIRS conversion of a public fNIRS data release (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata)

A functional near-infrared spectroscopy (fNIRS) dataset of ankle-related motor activity recorded from the primary motor cortex (M1) during three gait-cycle states: rest, dorsiflexion, and plantar flexion. The dataset includes 27 participants across two cohorts: healthy controls (n=20; 10 male/10 female; 23±3 years) and individuals with ankle mobility impairments (n=7; 4 male/3 female; 61±12 years) with conditions including left hemiplegia, diabetic neuropathy, and ankle instability. Signals were acquired using a NIRSport2 system with a 20-channel motor-cortex montage at 10.1725 Hz and dual wavelengths (760–850 nm). Task presentation was implemented in PsychoPy®, with a 180 s protocol for healthy participants and a 240 s protocol for patients to accommodate clinical constraints. Ethical approval was granted under AU/EA/2023/04/004 in accordance with the Declaration of Helsinki. The dataset supports standardized evaluation of ankle-state decoding pipelines, analysis of M1 hemodynamic responses across task blocks, and investigation of distribution shifts between healthy and impaired cohorts for rehabilitation-oriented brain–computer interface development.

## Source

- Repository: figshare (figshare:31406649)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.31406649.v1
- URL: https://figshare.com/articles/dataset/_b_fNIRS_Dataset_of_Gait-Related_Ankle_Activity_across_Healthy_and_Drop_Foot_Patients_b_/31406649
- Creators (repository metadata): Naqash Ahmad; Hammad Nazeer; Noman Naseer; Jamila Akhter
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.3389/fnrgo.2026.1726286 (Offline and simulated-online fNIRS decoding of ankle movements for prospective exo-ankle control: a pilot study in healthy adults and ankle-impaired patients) 
## Key counts

- Subjects: 27 (sub-H1 to sub-H20: 20 healthy; sub-P1 to sub-P7: 7 patients with ankle mobility impairment).
- Recordings: 27 SNIRF files, one per subject (task Motor, under sub-*/nirs/).
- Channels: 40 per recording (sub-*/nirs/*_channels.tsv). All 40 are typed MISC with units AU: 20 NIRx source–detector pairs, each at 760 nm and 850 nm. The sidecar *_nirs.json therefore has MiscChannelCount 40 and NIRSChannelCount 0 (see Channels).
- Sampling rate: 10.1725 Hz (10.17 Hz rounded), SamplingFrequency in each *_nirs.json.
- Wavelengths: 760 and 850 nm.
- Sessions: none (no session label in this copy).
- Events: 238 events; 19 of the 27 runs have an events.tsv (see Events).

## Authors

- The Authors field in dataset_description.json and the Creators field in .nemar/metadata.json hold the four verified dataset creators of figshare record 10.6084/m9.figshare.31406649.v1: Naqash Ahmad, Hammad Nazeer, Noman Naseer, Jamila Akhter.
- The placeholder "Enter author names here" is not present in either file.
- The paper's author list is a different list. It is cited separately in "Paper and verification" and is not the dataset creator list.

## Licence

- Dataset licence: CC-BY-4.0 (License field in dataset_description.json).
- Full licence text: LICENSE (official NEMAR CC-BY-4.0 text).

## Contents of this copy

- Recordings converted: 27 of 27 selected (snirf files in the release); subjects: 27; total duration: 1.61 h.
- fNIRS recording files found by the census, by format: {'snirf': 27}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'m': 3, 'csv': 2}. They stay available from the source repository.
- The two cohorts reuse the labels sub-1..; this copy prefixes them H (healthy) and P (patients).
- Tasks (BIDS task labels): Motor.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type: channels.tsv type/units/status of 27 runs are those stated by the source BIDS channels.tsv (the SNIRF dataType is kept as exported by the authors).

## Ethics

dataset_description.json (EthicsApprovals) holds two statements, quoted exactly:

1. "The studies involving humans were approved by AU/EA/2023/04/004, Institutional Review Board of Air University, Islamabad. The studies were conducted in accordance with the local legislation and institutional requirements. The participants provided their written informed consent to participate in this study." (Ahmad et al., Frontiers in Neuroergonomics 2026, doi:10.3389/fnrgo.2026.1726286)
2. "Ethical approval was granted under AU/EA/2023/04/004 in accordance with the Declaration of Helsinki." (figshare record 10.6084/m9.figshare.31406649.v1, abstract)

## Participants

- participants.tsv lists the 27 converted subjects. Columns sex, age come from the source participants.tsv or the recording file headers (27 subjects).
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "This group included four male and three female subjects with an average age of 61 ± 12 years (see Table 1 for detailed demographics)."
- Paper text on mean age (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "The average age of the participants was 23 ± 3 years."
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "The healthy control group (n = 20) consisted of individuals including 10 male and 10 female individuals."
- Census value, age range: 20.0-76.0 years (source: BIDS participants.tsv).
- Census value, population: clinical: ankle mobility impairments (source: metadata text).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, in v1.0.22–v1.0.23 all 27 SNIRF files were rebuilt value-by-value in w-mode HDF5 with MeasurementDate set to 1985-01-01 and MeasurementTime set to 00:00:00 (0 residual raw-byte dates), and tags outside a technical allow-list (units, manufacturer, model, software version) dropped.
- Subject labels: the source codes are kept unchanged as BIDS labels (sub-H1 to sub-H20, sub-P1 to sub-P7). No renaming was needed, so no source-to-label mapping file is part of this copy.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 27 of 27 converted files open with mne.io.read_raw_snirf (MNE-Python).

## Channels

- Each of the 27 recordings has 40 channels in its *_channels.tsv, all with type MISC and units AU. One of the 1,080 channels is marked bad (see Known issues), the others good. They are the 20 NIRx source–detector pairs (names such as S1_D1 760 and S1_D1 850), each measured at 760 nm and 850 nm.
- Why MISC: the source's own BIDS channels.tsv labels these channels MISC, and the conversion kept that type (see Conversion). The channel type is not re-labelled.
- Why the sidecar says NIRSChannelCount 0 and MiscChannelCount 40: BIDS counts a channel under NIRSChannelCount only when its channels.tsv type is NIRS. Because the type is MISC, the count of 40 is in MiscChannelCount. Both files describe the same 40 channels.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]); coordsystem.json carries the coordinate system stated by the source BIDS coordsystem.json.
- Census position class: (a) MNI / template 3D.

## Events

- 238 events in total, in 19 events.tsv files (one per run that has events). The other 8 runs (sub-H2, sub-H3, sub-H4, sub-H5, sub-H6, sub-H7, sub-H8, sub-P4) have no events.tsv in this copy.
- Columns are onset, duration and trial_type. trial_type is the SNIRF stimulus name (/nirs/stim*/name) as stored in the source file: 0 or 1. The source does not state what 0 and 1 mean; task-Motor_events.json says so.
- The SNIRF pulse-amplitude column (value = 1.0 in every row of every file; a constant, not an event code) was dropped from the 19 events.tsv files in version 1.0.16. It remains in the SNIRF files of the source release.
- Condition labels found by the census (in the release files; not necessarily in events.tsv): 1; 0.

## Code and quality checks

- code/: the conversion code and inputs used for this copy, run.sh and reproduce.py (both expect the source release, downloaded separately from figshare), review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK; channel layout CONSISTENT, 3 outlier recordings.

## Paper and verification

- Paper: Naqash Ahmad (first author) (2026). Offline and simulated-online fNIRS decoding of ankle movements for prospective exo-ankle control: a pilot study in healthy adults and ankle-impaired patients. Frontiers in Neuroergonomics. https://doi.org/10.3389/fnrgo.2026.1726286
- Correspondence with the paper (data statement: figshare record 10.6084/m9.figshare.31406649 describes the same 27 participants, montage and approval number as the paper / deposit ReferencesAndLinks https://doi.org/10.6084/m9.figshare.31406649.v1 and https://doi.org/10.3389/fnrgo.2026.1726286; N: 20 healthy + 7 ankle-impaired patients / deposit 27 sub-* folders, 27 snirf; task: rest, dorsiflexion and plantar flexion of the ankle (PsychoPy paradigm) / deposit TaskName Motor; device: NIRSport2, 10.1725 Hz, 760/850 nm, 8 x 8 montage, 20 channels, 3 cm, motor cortex / deposit NIRx NIRSport 2; 10.1725 Hz; 8 sources, 8 detectors; 20 pairs; 760/850; paper authors: Ahmad N., Nazeer H., Naseer N., Obaid Baig M., Shakil S., Tong K. (Air University); the dataset creators are listed under "Authors" above, not taken from the paper).
- No copy of the paper is included; it is cited by DOI.
- Agrees (7): device.sampling_rate_hz (10.1725); device.wavelengths_nm (760, 850); placement.n_sources (8); placement.n_detectors (8); placement.n_channels (20); participants.n (27); participants.age_unit (years).
- Filled in from the paper (3): ManufacturersModelName = NIRSport2 in *_nirs.json (27 files) (doi:10.3389/fnrgo.2026.1726286, page 3, paragraph 16); NIRSPlacementScheme = montage according to the 10-20 system, over primary motor cortex (see README) in *_nirs.json (27 files) (doi:10.3389/fnrgo.2026.1726286, page 3, paragraph 19; rule: descriptive); EthicsApprovals (two statements, see Ethics) in dataset_description.json (doi:10.3389/fnrgo.2026.1726286, page 13, paragraph 104).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (3): placement.sd_distance_mm (30); placement.regions (primary motor cortex); participants.population (adults, patients: ankle mobility impairment (left hemiplegia, diabetic neuropathy, ankle instability).
- Disagrees (2): participants.age_mean: deposit 32.963, paper healthy: 23; patients: 61; participants.age_sd: deposit 18.363, paper healthy: 3; patients: 12. The data were kept; see Known issues.
- Ethics (paper): "The studies involving humans were approved by AU/EA/2023/04/004, Institutional Review Board of Air University, Islamabad." "Ethical approval was granted under AU/EA/2023/04/004 in accordance with the Declaration of Helsinki." (doi:10.3389/fnrgo.2026.1726286, page 13, paragraph 104); consent: "Written informed consent was obtained from all participants prior to enrolment.".

## Known issues

- Channel quality: S5_D7 760 in sub-H7 is marked bad. It gets less than 1% of the typical light (the median over the channels of the recording) in 67% of the one-second windows, and no heartbeat is visible in its spectrum. No other channel is, for at least half of the recording, zero or negative, constant, flat at a ceiling, or this dark. In nine other channels no heartbeat is visible either, but they get more light and are not marked: S5_D5 760 in sub-H11 and sub-H12, S1_D2 760 in sub-H7, sub-H17, sub-H18 and sub-H20, S2_D1 760 in sub-H5, S5_D7 850 in sub-H7 and S5_D7 760 in sub-P1. Check them before computing HbO and HbR. A heartbeat here is a peak at least twice as high as its surroundings at the pulse frequency common to the channels (0.8 to 2 Hz).
- Paper/report check, participants.age_mean: the paper states healthy: 23; patients: 61 (doi:10.3389/fnrgo.2026.1726286, page 3, paragraph 14); the deposited data show 32.963. The data were kept as released (raw data are the reference).
- Paper/report check, participants.age_sd: the paper states healthy: 3; patients: 12 (doi:10.3389/fnrgo.2026.1726286, page 3, paragraph 14); the deposited data show 18.363. The data were kept as released (raw data are the reference).

## Directory layout

Every entry below exists in this copy (checked against the tree at version 1.0.23).

```
.bidsignore                      ignore rule for .nemar/
.gitattributes                   git-annex rule for derivatives/neuralreport/
.gitignore                       ignores .nemar/
.github/workflows/               bids-validation.yml, pr-merge.yml, version-check.yml
.nemar/metadata.json             NEMAR platform metadata (title, creators, keywords, licence)
CHANGES                          version history
LICENSE                          CC-BY-4.0 licence text (official NEMAR text)
README                           this file
dataset_description.json         BIDS dataset metadata (Version 1.0.23)
participants.tsv                 27 rows: participant_id, sex, age
participants.json                data dictionary for participants.tsv
task-Motor_events.json           data dictionary for events.tsv (task Motor)
sub-H1 ... sub-H20, sub-P1 ... sub-P7
  nirs/                          per subject: *_nirs.snirf, *_nirs.json, *_channels.tsv,
                                 *_optodes.tsv, *_coordsystem.json, and *_events.tsv where present
derivatives/neuralreport/        NeuralReport QC report (README.md, dataset_description.json,
                                 report.html, summary.json)
code/                            conversion, QC, processing and review code and reports
  README
  summary.json
  conversion/
    reproduce.py, run.sh, requirements.txt
    inputs/                      census_measure.json, census_row.json, plan_row.json
    scripts/fnirs500/            census.py, census_build.py, census_curation.py,
                                 census_fields.py, census_meta.py, census_positions.py,
                                 classify.py, common.py, containers_report.py,
                                 download.py, figshare_details.py, harvest_sources.py,
                                 literature500.py, manifest.py, merge_extra.py,
                                 next_wave.py, open_containers.py, osf_children.py,
                                 papers_collect.py, papers_exa.py, papers_extract.py,
                                 papers_lib.py, papers_link.py, report.py,
                                 resolve_urls.py, verify.py, zenodo_harvest.py,
                                 zenodo_probe.py, zenodo_report.py
    scripts/fnirs_bids/          __init__.py, bids_writer.py, convert.py, dataset_text.py,
                                 gate.py, model.py, packet.py, privacy.py, readers.py,
                                 readers_table.py, readers_vendor.py, snirf_io.py, stage.py
    scripts/fnirs_bids/configs/  figshare_31406649.json
  pipeline/
    convert_gate.sh, enrich.py, enrich_paper.py, fnirs_datescan.py,
    fnirs_deposit.sh, loadcheck.py, qc.py, runner.sh
  processing/
    README, config.py, fnirs_pipeline.py
  qc/
    README, channels.json, recordings.tsv, units.json
  review/
    GATE.txt, REVIEW_PASS.txt, VERIFY_OK.txt, conv_conversion_report.json,
    conv_gate_report.json, conv_validator.json, loadcheck.json,
    packets__figshare_31406649.md, verify__figshare_31406649.md
  track2/
    wave_dce.json
```

The source-to-label mapping file listed in earlier versions was removed in 1.0.14 (it was an identity mapping; see Conversion).
