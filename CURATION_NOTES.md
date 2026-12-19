# Curation notes — known gaps and bad entries

Running log of data-availability gaps and known-bad curated entries, so they
aren't mistaken for complete/correct data. Surfaced during the jetscape-analysis
observable-encoding migration (see `JETSCAPE-analysis/MIGRATION_NOTES.md`).

## 5020 (Pb-Pb 5.02 TeV)

### Missing / not yet curated (`hepdata: N/A` in `config/STAT_5020.yaml`)

These observables have **no curated HEPData** here — not present under
`data/5020/...` and not registered in `hepdata_database.yaml`:

| Observable | Inspire | Note |
|---|---|---|
| `inclusive_jet/pt_small_R_atlas` | 2623088 | not curated |
| `inclusive_jet/rg_atlas` | 2512925 | not curated |
| `inclusive_jet/d12_atlas` | 2623088 | not curated; config marked `# TODO: Update` |
| `inclusive_jet/dR12_atlas` | 2909617 | not curated; config marked `# TODO: Update` |
| `dijet_trigger_jet/pt_pair_atlas` | 2811406 (arXiv 2407.18796) | not curated — see bad entry below |
| `dijet_trigger_jet/xj_atlas` | 2811406 (arXiv 2407.18796) | not curated — see bad entry below |
| `dijet_trigger_jet/yield_atlas` | 2811406 (arXiv 2407.18796) | not curated — see bad entry below |

### Known-bad entries (curated but WRONG — to delete/replace)

**`data/5020/dijet_trigger_jet/{pt_pair_atlas,xj_atlas,yield_atlas}/`** — each
contains a `HEPData-ins2165916-v1-yaml/` dir that is a **byte-identical copy of
the CMS `ins2165916` payload** (CMS HIN-21-002, dijet v₂/v₃/v₄). That is the
wrong measurement: these three slots are meant to hold the **ATLAS** dijet
radius-dependence measurement (R_AA^pair, x_j, dijet yield), inspire **2811406**
(arXiv 2407.18796), which is **not yet curated**.

Action: delete these three stub dirs (and their `hepdata_database.yaml` entries)
and re-curate from the real ATLAS 2811406 record when available. The config in
jetscape-analysis no longer references them (its `inspire_hep` now points at
2811406 with `hepdata: N/A`).

Only `dijet_trigger_jet/v2_cms/HEPData-ins2165916-v1-yaml/` legitimately matches
`ins2165916`.

### Curated and correct, but unused (context — not a curation gap)

These have correct curated data; they are disabled in the analysis only because
the analyzer code isn't available yet (not a curation issue):
- `dijet_trigger_jet/v2_cms` — ins2165916 (CMS dijet v₂/v₃/v₄).
- `inclusive_jet/eec_cms` — ins2904406-v2.

### Step 5 split — new registry aliases (2026-06-03)

The analysis Step 5 split `mass_alice` → `mass_alice` (ungroomed) + `mg_alice` (groomed) and
`angularity_alice` → `angularity_alice` (ungroomed) + `angularity_groomed_alice` (groomed). Two
**alias** entries were added to `hepdata_database.yaml` so the new (groomed) observable names resolve:

| New key | `directory:` aliases (existing records, no new files) |
|---|---|
| `5020/inclusive_chjet/mg_alice` | `5020/inclusive_chjet/mass_alice/HEPData-ins2845788-v1-yaml` |
| `5020/inclusive_chjet/angularity_groomed_alice` | `5020/inclusive_chjet/angularity_alice/HEPData-ins1891385-v1-yaml` (pp) + `.../HEPData-ins2845788-v1-yaml` (AA) |

These reuse the sibling observable's HEPData payload (the same paper holds both the ungroomed and
groomed tables); the analysis config selects the SD z_cut=0.2 groomed tables. No new HEPData files
were added. **If these records are ever re-curated into per-observable directories, update both the
ungroomed and the groomed alias together.** Note: ALICE jet mass/angularity report no PbPb/pp *ratio*
in HEPData, so the analysis computes R_AA itself from the spectra (config comment in STAT_5020.yaml).

### Higher harmonics — new registry aliases (2026-12-07)

The analysis added `v3_sp_atlas` and `v4_sp_atlas` (one config block per harmonic). Their keys alias the
existing `v2_sp_atlas` record, which already holds every harmonic (no new HEPData files):

| New key | `directory:` aliases (existing records, no new files) |
|---|---|
| `5020/hadron_correlation/v3_sp_atlas` | `5020/hadron_correlation/v2_sp_atlas/HEPData-ins1686834-v1-yaml` |
| `5020/hadron_correlation/v4_sp_atlas` | `5020/hadron_correlation/v2_sp_atlas/HEPData-ins1686834-v1-yaml` |

The config selects v3(SP) Tables 14-19 and v4(SP) Tables 25-30 (0-5% to 40-50%). Their `hepdata_pp`
tables (22 and 33) are the 70-80% PbPb bin, used as the peripheral reference in place of pp.

The same applies to ALICE (ins1666817, JHEP 07 (2018) 103). `v3_sp_alice` and `v4_sp_alice` alias the
existing `v2_sp_alice` record:

| New key | `directory:` aliases (existing records, no new files) |
|---|---|
| `5020/hadron_correlation/v3_sp_alice` | `5020/hadron_correlation/v2_sp_alice/HEPData-ins1666817-v1-yaml` |
| `5020/hadron_correlation/v4_sp_alice` | `5020/hadron_correlation/v2_sp_alice/HEPData-ins1666817-v1-yaml` |

The config selects the 5.02 TeV v3{2,|Δη|>2} Tables 91/97/103/109/115/121 and v4 Tables
93/99/105/111/117/123 (0-5% to 40-50%). Their `hepdata_pp` tables (133 and 135) are the 60-70% bin.
In this record odd table numbers are 5.02 TeV and even ones 2.76 TeV. In `submission.yaml` each table's
`data_file:` comes before its `name:`, so pairing a name with the following file shifts every table by one.

At 2.76 TeV, `2760/hadron_correlation/v3_sp_alice` and `v4_sp_alice` alias
`2760/hadron_correlation/v2_sp_alice/HEPData-ins1666817-v1-yaml`. The config selects v3 Tables
92/98/104/110/116/122 and v4 Tables 94/100/106/112/118/124, with 134 (v3, 60-70%) as the peripheral table.
The record has no 2.76 TeV 60-70% v4 table, so `v4_sp_alice` at 2.76 TeV has no peripheral table.

### 2.76 TeV event-plane records (2026-12-07)

Four records were downloaded from HEPData (`https://www.hepdata.net/record/ins<ID>?format=yaml`, unmodified)
into one directory each; the other observable names alias them:

| Record | Directory | Keys |
|---|---|---|
| ins1116150, ALICE PLB 719 (2013) 18 | `2760/hadron_correlation/v2_ep_alice/HEPData-ins1116150-v1-yaml` | `v2_ep_alice`, `v3_ep_alice`, `v4_ep_alice` |
| ins1107659, CMS PRC 87 (2013) 014902 | `2760/hadron_correlation/v2_ep_cms/HEPData-ins1107659-v1-yaml` | `v2_ep_cms`, `v2_four_particle_cumulants_cms` |
| ins1093733, ATLAS PRC 86 (2012) 014907 | `2760/hadron_correlation/v2_ep_atlas/HEPData-ins1093733-v1-yaml` | `v2_ep_atlas`, `v3_ep_atlas`, `v4_ep_atlas` |
| ins925720, ATLAS PLB 707 (2012) 330 | `2760/hadron_correlation/v2_ep_atlas_eta_0_1/HEPData-ins925720-v1-yaml` | `v2_ep_atlas_eta_0_1`, `_1_2`, `_2_2p5` |

Layout differences from the other records:
- ALICE ins1116150 puts the six centralities (0-5% to 40-50%) in the columns of one table: v2{EP} Table 1,
  v3 Table 3, v4/Psi4 Table 4. The config selects the column with `index` 1-6 per centrality.
- ATLAS ins1093733 Tables 46-53 (0-5% to 60-70%) hold v2-v6 as columns 1-5; the config uses `index` n - 1.
- ATLAS ins925720: Tables 1-8 are |eta| < 1, 9-16 are 1 < |eta| < 2, 17-24 are 2 < |eta| < 2.5 (0-10% to 70-80%).
- CMS ins1107659 gives each bin's mean pT, without bin edges (as the 5.02 TeV CMS record ins1511868 does).
  v2{EP} Tables 1-12, v2{4} Tables 25-34. The analysis configs set inferred edges (`bins`), not confirmed by
  CMS: 2.76 TeV 5-6-8-10-12-16-22 GeV, 5.02 TeV 5-6-7-8-10-12-14-20-26-35-45-60-80-100 GeV. Each point is
  the mean of a pT^-5 spectrum over its bin to within the 0.1 GeV rounding. The tables here are unchanged.
- None of the four records has a pp or peripheral reference table.

### 5.02 TeV ATLAS v3/v4 event plane (2026-12-07)

`5020/hadron_correlation/v3_ep_atlas` and `v4_ep_atlas` alias
`5020/hadron_correlation/v2_ep_atlas/HEPData-ins1686834-v1-yaml` (no new files). The config selects
v3(EP) Tables 301-306 and v4(EP) Tables 312-317 (0-5% to 40-50%), with 309 and 320 (70-80%) as the
peripheral tables. At 2.76 TeV the same names point to ins1093733 (full-FCal EP, see above).

### 200 GeV high-pT v2 records (2026-12-07)

| Record | Directory | Key |
|---|---|---|
| ins858845, PHENIX PRL 105 (2010) 142301 | `200/hadron_correlation/v2_ep_pi0_phenix/HEPData-ins858845-v1-yaml` | `v2_ep_pi0_phenix` |
| ins654226, STAR PRL 93 (2004) 252301 | `200/hadron_correlation/v2_four_particle_cumulants_star/HEPData-ins654226-v1-yaml` | `v2_four_particle_cumulants_star` |

Both are unmodified HEPData downloads. Their tables are named "Figure ..." rather than "Table N".
- PHENIX Figure 1a: pi0 v2 for 0-10% to 50-60%, one column per centrality (config `index` 1-6). Statistical errors only.
- STAR Figure 2: the 20-60% class (stated in the paper, not in the table). Column 1 is v2{2}, column 2 is v2{4}, and column 3 is v2{2} minus the p+p correlation; the config uses `index` 2. Statistical errors only.
