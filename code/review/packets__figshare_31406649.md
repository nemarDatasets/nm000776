# Review packet: figshare_31406649

- cid: figshare:31406649 | family: snirf | census format: snirf | device: NIRx | licence: CC-BY-4.0 | census hours 1.61 | census participants 20
- BIDS tree: <PATH_TO_DATA>/figshare_31406649/bids
- converter snapshot: <PATH_TO_DATA>/<PIPELINE_CAMPAIGN>/code/fc1fc6c232/scripts/fnirs_bids (commit fc1fc6c232)
- dataset config: <PATH_TO_DATA>/<PIPELINE_CAMPAIGN>/code/fc1fc6c232/scripts/fnirs_bids/configs/figshare_31406649.json

## Gate report
```json
{
 "id": "figshare_31406649",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 785,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 532,
   "warning:JSON_KEY_RECOMMENDED": 244,
   "warning:EVENTS_TSV_MISSING": 8,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 27,
  "ok": 27,
  "data_exact": 27,
  "n_times_ok": 27,
  "time_equal": 27,
  "mne_ok": 27
 },
 "events": {
  "expected": 238,
  "tsv": 238,
  "src_stim_rows": 238,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 27
 },
 "warnings": [],
 "privacy": {
  "n_files": 160,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 160,
 "bytes": 34668903,
 "subjects": 27,
 "hours": 1.61,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 27, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 27; ok 27; fail 0; subjects 27 (census measured 20); hours 1.61; subject rules {'bids': 27}
- errors: 0
- first and last recordings (of 27):
  - {"bids": "sub-H1/nirs/sub-H1_task-Motor_run-1_nirs.snirf", "n_times_src": 1936, "n_times_out": 1936, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 190.317, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-H10/nirs/sub-H10_task-Motor_run-10_nirs.snirf", "n_times_src": 1852, "n_times_out": 1852, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 182.059, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-H11/nirs/sub-H11_task-Motor_run-11_nirs.snirf", "n_times_src": 1856, "n_times_out": 1856, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 182.452, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-P6/nirs/sub-P6_task-Motor_run-6_nirs.snirf", "n_times_src": 2534, "n_times_out": 2534, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 8, "events_tsv": 8, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 249.102, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-P7/nirs/sub-P7_task-Motor_run-7_nirs.snirf", "n_times_src": 2807, "n_times_out": 2807, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 7, "events_tsv": 7, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 275.939, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
- aggregates over recordings: {'data_exact': 27, 'time_equal': 27, 'mne_ok': 27, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 27, 'events_from_source_events_tsv': 27}

## Tree (top level + first subject; tree total 160 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-H1
- sub-H10
- sub-H11
- sub-H12
- sub-H13
- sub-H14
- sub-H15
- sub-H16
- sub-H17
- sub-H18
- sub-H19
- sub-H2
- sub-H20
- sub-H3
- sub-H4
- sub-H5
- sub-H6
- sub-H7
- sub-H8
- sub-H9

## dataset_description.json
```
{
  "Name": "fNIRS Dataset of Gait-Related Ankle Activity across Healthy and Drop Foot Patients",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "<template placeholder, removed in 1.0.14>"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.31406649.v1",
    "https://figshare.com/articles/dataset/_b_fNIRS_Dataset_of_Gait-Related_Ankle_Activity_across_Healthy_and_Drop_Foot_Patients_b_/31406649",
    "https://doi.org/10.3389/fnrgo.2026.1726286"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter",
      "Version": "fc1fc6c232",
      "CodeURL": "<UPSTREAM_CONVERTER_URL>",
      "Description": "Conversion of the public release to BIDS-NIRS for a NEMAR BIDS archive copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.31406649.v1",
      "URL": "https://figshare.com/articles/dataset/_b_fNIRS_Dataset_of_Gait-Related_Ankle_Activity_across_Healthy_and_Drop_Foot_Patients_b_/31406649"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.3389/fnrgo.2026.1726286)."
}

```
## participants.tsv
```
participant_id	sex	age
sub-H1	M	22
sub-H10	M	27
sub-H11	F	21
sub-H12	F	22
sub-H13	F	20
sub-H14	F	22
sub-H15	F	21
sub-H16	F	22
sub-H17	F	23
sub-H18	F	22
sub-H19	F	25
sub-H2	M	24
sub-H20	F	26
sub-H3	M	21
sub-H4	M	22
sub-H5	M	22
sub-H6	M	23
sub-H7	M	25
sub-H8	M	26
sub-H9	M	26
sub-P1	M	76
sub-P2	M	46
sub-P3	M	72
sub-P4	M	60
sub-P5	F	74
sub-P6	F	40
sub-P7	F	60

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "sex": {
    "Description": "Sex as given in the source"
  },
  "age": {
    "Description": "Age as given in the source (participants.tsv, or the recording file header)",
    "Units": "year"
  }
}

```
## README
```
# fNIRS Dataset of Gait-Related Ankle Activity across Healthy and Drop Foot Patients

Conversion of a public fNIRS data release to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

A functional near-infrared spectroscopy (fNIRS) dataset of ankle-related motor activity recorded from the primary motor cortex (M1) during three gait-cycle states: rest, dorsiflexion, and plantar flexion. The dataset includes 27 participants across two cohorts: healthy controls (n=20; 10 male/10 female; 23±3 years) and individuals with ankle mobility impairments (n=7; 4 male/3 female; 61±12 years) with conditions including left hemiplegia, diabetic neuropathy, and ankle instability. Signals were acquired using a NIRSport2 system with a 20-channel motor-cortex montage at 10.1725 Hz and dual wavelengths (760–850 nm). Task presentation was implemented in PsychoPy®, with a 180 s protocol for healthy participants and a 240 s protocol for patients to accommodate clinical constraints. Ethical approval was granted under AU/EA/2023/04/004 in accordance with the Declaration of Helsinki. The dataset supports standardized evaluation of ankle-state decoding pipelines, analysis of M1 hemodynamic responses across task blocks, and investigation of distribution shifts between healthy and impaired cohorts for rehabilitation-oriented brain–computer interface development.

## Source

- Repository: figshare (figshare:31406649)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.31406649.v1
- URL: https://figshare.com/articles/dataset/_b_fNIRS_Dataset_of_Gait-Related_Ankle_Activity_across_Healthy_and_Drop_Foot_Patients_b_/31406649
- Creators (repository metadata): Naqash Ahmad; Hammad Nazeer; Noman Naseer; Jamila Akhter
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.3389/fnrgo.2026.1726286 (Offline and simulated-online fNIRS decoding of ankle movements for prospective exo-ankle control: a pilot study in healthy adults and ankle-impaired patients) [paper link (confirmed, reverse;title)]

## Contents of this copy

- Recordings converted: 27 of 27 selected (snirf files in the release); subjects: 27; total duration: 1.61 h.
- fNIRS recording files found by the census, by format: {'snirf': 27}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'m': 3, 'csv': 2}. They stay available from the source repository.
- The two cohorts reuse the labels sub-1..; this copy prefixes them H (healthy) and P (patients). The sourcedata/ SNIRF copies in each zip are the same recordings and are not converted twice.
- Tasks (BIDS task labels): Motor.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type: channels.tsv type/units/status of 27 runs are those stated by the source BIDS channels.tsv (the SNIRF dataType is kept as exported by the authors).

## Participants

- participants.tsv lists the 27 converted subjects. Columns sex, age come from the source participants.tsv or the recording file headers (27 subjects).
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "This group included four male and three female subjects with an average age of 61 ± 12 years (see Table 1 for detailed demographics)."
- Paper text on mean age (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "The average age of the participants was 23 ± 3 years."
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "The healthy control group (n = 20) consisted of individuals including 10 male and 10 female individuals."
- Census value, age range: 20.0-76.0 years (source: BIDS participants.tsv).
- Census value, population: clinical: ankle mobility impairments (source: metadata text).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 27 of 27 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]); coordsystem.json carries the coordinate system stated by the source BIDS coordsystem.json.
- Census position class: (a) MNI / template 3D.

## Events

- 238 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 27 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- Condition labels found by the census (in the release files; not necessarily in events.tsv): 1; 0.


```
## sample sub-H1/nirs/sub-H1_task-Motor_run-1_nirs.json
```
{
  "TaskName": "Motor",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 0,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 190.317,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH",
  "MiscChannelCount": 40
}

```
## sample sub-H1/nirs/sub-H1_task-Motor_run-1_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	MISC	S1	D1	760.0	AU	good
S1_D2 760	MISC	S1	D2	760.0	AU	good
S1_D3 760	MISC	S1	D3	760.0	AU	good
S2_D1 760	MISC	S2	D1	760.0	AU	good
S2_D3 760	MISC	S2	D3	760.0	AU	good
S2_D4 760	MISC	S2	D4	760.0	AU	good
S3_D2 760	MISC	S3	D2	760.0	AU	good
S3_D3 760	MISC	S3	D3	760.0	AU	good
S4_D3 760	MISC	S4	D3	760.0	AU	good
S4_D4 760	MISC	S4	D4	760.0	AU	good
S5_D5 760	MISC	S5	D5	760.0	AU	good
S5_D6 760	MISC	S5	D6	760.0	AU	good
S5_D7 760	MISC	S5	D7	760.0	AU	good
S6_D5 760	MISC	S6	D5	760.0	AU	good
S6_D7 760	MISC	S6	D7	760.0	AU	good
S6_D8 760	MISC	S6	D8	760.0	AU	good
S7_D6 760	MISC	S7	D6	760.0	AU	good
S7_D7 760	MISC	S7	D7	760.0	AU	good
S8_D7 760	MISC	S8	D7	760.0	AU	good
S8_D8 760	MISC	S8	D8	760.0	AU	good
S1_D1 850	MISC	S1	D1	850.0	AU	good
S1_D2 850	MISC	S1	D2	850.0	AU	good
S1_D3 850	MISC	S1	D3	850.0	AU	good
S2_D1 850	MISC	S2	D1	850.0	AU	good
S2_D3 850	MISC	S2	D3	850.0	AU	good
S2_D4 850	MISC	S2	D4	850.0	AU	good
S3_D2 850	MISC	S3	D2	850.0	AU	good
S3_D3 850	MISC	S3	D3	850.0	AU	good
S4_D3 850	MISC	S4	D3	850.0	AU	good
S4_D4 850	MISC	S4	D4	850.0	AU	good
S5_D5 850	MISC	S5	D5	850.0	AU	good
S5_D6 850	MISC	S5	D6	850.0	AU	good
S5_D7 850	MISC	S5	D7	850.0	AU	good
S6_D5 850	MISC	S6	D5	850.0	AU	good
S6_D7 850	MISC	S6	D7	850.0	AU	good
S6_D8 850	MISC	S6	D8	850.0	AU	good
S7_D6 850	MISC	S7	D6	850.0	AU	good
S7_D7 850	MISC	S7	D7	850.0	AU	good
S8_D7 850	MISC	S8	D7	850.0	AU	good
S8_D8 850	MISC	S8	D8	850.0	AU	good

```
## sample sub-H1/nirs/sub-H1_task-Motor_run-1_events.tsv
```
onset	duration	trial_type	value
3.93216	10.0	0	1.0
48.955392	10.0	1	1.0
53.968896	10.0	0	1.0
63.995904	10.0	1	1.0
69.00940800000001	10.0	0	1.0
78.938112	10.0	1	1.0
83.951616	10.0	0	1.0
93.978624	10.0	1	1.0
98.992128	10.0	0	1.0
109.019136	10.0	1	1.0
113.934336	10.0	0	1.0
123.961344	10.0	1	1.0
128.974848	10.0	0	1.0
139.001856	10.0	0	1.0
184.025088	10.0	0	1.0

```
## sample sub-H1/nirs/sub-H1_optodes.tsv
```
name	type	x	y	z
S1	source	-39.835	-9.543	89.911
S2	source	-63.1	23.879	52.682
S3	source	-69.286	-48.011	65.668
S4	source	-84.098	-13.846	24.756
S5	source	38.717	-8.599	90.282
S6	source	62.315	24.986	53.08
S7	source	69.044	-46.885	66.427
S8	source	83.687	-11.831	25.487
D1	detector	-35.971	27.644	77.821
D2	detector	-39.429	-48.345	92.764
D3	detector	-70.634	-11.463	63.077
D4	detector	-77.435	19.001	18.879
D5	detector	35.174	28.261	77.967
D6	detector	38.78	-47.709	93.218
D7	detector	69.701	-9.782	63.617
D8	detector	76.997	20.379	19.465

```
## sample sub-H1/nirs/sub-H1_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
