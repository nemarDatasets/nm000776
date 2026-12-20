VERIFY: RESOLVED
Verifier: lane 7 code A, 2026-11-05T07:08Z. STATE gated_ok (fb-l7a-a1-0638), snapshot fc1fc6c232 (commit fc1fc6c). Tree <PATH_TO_DATA>/figshare_31406649/bids; dataset_text.participants reads every cohort participants.tsv and applies subject_prefix_map to its codes (as for the recordings).
P0-1 RESOLVED 27 subjects sub-H1..H20, sub-P1..P7 (unchanged), and participants.tsv now has sex and age per subject from the two cohort participants.tsv files (e.g. sub-H1 M 22); participants.json has age, sex; README "Columns sex, age come from the source participants.tsv ... (27 subjects)" (the false "no demographic columns" sentence is gone).
P1-2 RESOLVED unchanged (subjects_expected 27 with evidence).

--- previous ---
VERIFY: UNRESOLVED
P0-1 UNRESOLVED (core merge fixed; participants part still open, unchanged since the earlier verify) configs/figshare_31406649.json (snapshot f39c2bb7ec) subject_prefix_map {"^Healthy Participants": "H", "^Patient Participants": "P"}; bids/ 27 subjects sub-H1..H20, sub-P1..P7, one run each. But bids/participants.tsv is still participant_id only (28 lines incl. header); participants.json describes only participant_id; no group/sex/age although both source participants.tsv files have gender and age. bids/README "## Participants" first bullet still says "The source participants.tsv has no demographic columns, so only participant_id is given." (false), followed by paper quotes on the patient group (61 ± 12 years) and the healthy group (23 ± 3) with no per-subject data.
  Concrete fix: read participants.tsv from each cohort zip, key sub-N -> H<N>/P<N> through subject_prefix_map (converter: apply the prefix map when joining source participants rows, which today join on the bare label), write sex (from gender), age, and group = healthy / drop_foot (from each zip's snirf2BIDS_mapping.csv cond "Normal"/"Drop Foot"), describe them in participants.json, and drop the "no demographic columns" sentence. Re-convert and re-gate.
P1-2 RESOLVED config subjects_expected 27 with subjects_evidence "20 healthy ... and 7 patients ...; census participants 27"; 27 sub-* dirs.
Earlier-verify NEW P1 (all-zero placeholder events) RESOLVED: sub-H2, sub-H5, sub-P4 now have no events.tsv (previously one "0 0 0 0" row).
Gate: STATE last line 2026-11-05T02:54:44Z gated_ok; snapshot converter_commit f39c2bb7ec.
