# multiBrain

A list of brain imaging databases with multiple (e.g., more than 3) scans per subject — dense single-subject sampling, traveling-subjects harmonization resources, multi-subject test-retest, longitudinal developmental/aging cohorts, longitudinal clinical cohorts, and post-treatment neuro-oncology follow-up. Feel free to update the list via pull requests.

**Sorting:** within each table, entries are ordered chronologically (newest first) by primary publication or data release year. **Access** column flags how to obtain the data: *Open* = direct download, *BIDS/OpenNeuro* = BIDS-formatted on a public archive, *Application* = DUA/credentialed access, *Restricted* = no public link.

---

## 1. Single-subject dense sampling (N = 1)

| Year | Dataset | Subject | Sessions | Modalities | Scanner | Access | Reference |
|---|---|---|---|---|---|---|---|
| 2019 | [28andMe / Menstrual cycle](https://doi.org/10.1101/866913) | F, 23 | 30 daily | MRI, fMRI, behavioral, endocrine | Siemens 3T Prisma | Open (on publication) | Pritschet et al., bioRxiv 2019 |
| 2019 | [Naturalistic stimuli, single subject](https://doi.org/10.1101/687681) | M, 27.5 | 22 (Apr–Dec 2017) | MRI, fMRI | Siemens 3T Prisma | Open | bioRxiv 2019 |
| 2019 | [SIMON](http://fcon_1000.projects.nitrc.org/indi/retro/SIMON.html) ([CONP BIDS mirror](https://github.com/conpdatasets/SIMON-dataset)) | M, 29–46 | 73, multi-site | sMRI, rsfMRI, dMRI, ASL, etc. | Various | Open (S3) | NITRC INDI |
| 2019 | [Quantified Scientist](https://www.evernote.com/l/ALvoejuj8OdPpos0YVuCKS9iIaiAUIupnn0) | M, PhD student | ~1.5 yr, 11 h/wk | MRI, EEG | — | Personal log | Pint of Science NL |
| 2018 | Canadian subject (Csub) — [bioRxiv](https://doi.org/10.1101/497743) | M, 42 | 25 (2.5 yr, 13 sites) | sMRI, rsfMRI | 3T Philips/Siemens/GE | Restricted | bioRxiv 2018 |
| 2017 | [MASSIVE](http://www.massive-data.org/) | F, 25 | 18 | sMRI, dMRI | 3T Philips Achieva | Open | Froeling et al., MRM 2017 |
| 2016 | Migraine cycle | F, 1 patient | 30 days continuous + 3 attacks | fMRI, T1 | 3T | Restricted | Schulte & May, Brain 2016 |
| 2015 | [MyConnectome](http://myconnectome.org/wp/) | M, 45 | 104 | sMRI, rsfMRI, task fMRI, T2 | 3T Siemens | Open | Poldrack et al., Nat Commun 2015 |
| 2015 | [Kirby Weekly](http://www.nitrc.org/projects/kirbyweekly) | M, 40 | 158 (3.5 yr) | sMRI, rsfMRI | 3T Philips | Open (NITRC) | Choe et al., PLoS One 2015 |
| 2015+ | [Taylor Hanayik brain scans](https://github.com/hanayik/Taylor-Hanayik-Brain-Scans) | M, 24+ | ≥1/month | sMRI | — | Open (GitHub) | — |

---

## 2. Traveling subjects / multi-site harmonization

| Year | Dataset | N | Sites / Scanners | Modalities | Access | Reference |
|---|---|---|---|---|---|---|
| 2025 | [ON-Harmony](https://www.nature.com/articles/s41597-025-04822-2) | 20 | 6 scanners × 3 vendors (GE/Siemens/Philips) | T1w, T2w, SWI, fMRI, dMRI | BIDS [OpenNeuro ds004712](https://openneuro.org/datasets/ds004712) | Nat Sci Data 2025 |
| 2020 | Multi-shell dMRI traveling adults — [PMC7253426](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7253426/) | — | Multi-center, identical settings | dMRI | Open | Tong et al. 2020 |
| 2019 | [DecNef Travelling Subjects](https://bicr-resource.atr.jp/decnefpro/) | 9 M | 12 sites (GE/Siemens/Philips) | MRI, rsfMRI | Application | Yamashita et al., PLoS Biol 2019 |
| 2018 | [Cao 2018 (8-site)](https://doi.org/10.1093/cercor/bhy032) | 8 (M+F, ~26.9 yr) | 8× 3T, 3 models (Emory, Harvard, Calgary, UCLA, UCSD, UNC, Yale, ZHH) | sMRI, rsfMRI | Restricted | Cao et al., Cereb Cortex 2018 |
| 2018 | Hawco 2018 — Psychiatry Res Neuroimaging 282 | 4 M (34–59) | 5 scanners, 3 yr (3/6/6/9 scans) | MRI, dMRI, rsfMRI | Restricted | Hawco et al. 2018 |
| 2018 | Long 2018 (4-site Canada) — HBM | 8 | UA, QU, UM, UBC (1.5T/3T, Siemens/Philips) | sMRI, rsfMRI | Restricted | Long et al., HBM 2018 |
| — | [FTHP (Frequently Traveling Human Phantom)](https://www.nitrc.org/projects/fthp) | — | Multi-site | sMRI | Open (NITRC) | — |

---

## 3. Multi-subject test-retest

| Year | Dataset | N | Age | Sessions | Modalities | Scanner | Access | Reference |
|---|---|---|---|---|---|---|---|---|
| 2018 | [Individual Brain Charting (IBC)](https://project.inria.fr/IBC/) | 12 (10M/2F) | 26–40 | Multi-task | T1, T2, dMRI, task fMRI | 3T Siemens | [OpenfMRI ds000244](https://openfmri.org/dataset/ds000244/) | Pinho et al., Sci Data 2018 |
| 2018 | [BOLD5000](https://bold5000.github.io/) | 4 | — | 15 fMRI + 1 T1/dMRI | T1, fMRI (5,254 images) | 3T Siemens | Open | Chang et al., arXiv 2018 |
| 2018 | [100 runs at 3T](https://openneuro.org/datasets/ds001553/versions/1.0.0) | 3 (1M/2F, ~27) | — | 100 functional runs | task + rsfMRI | 3T GE | OpenNeuro | Gonzalez-Castillo et al., PNAS 2012 |
| 2017 | [Midnight Scan Club (MSC)](https://openfmri.org/dataset/ds000224/) | 10 (5F/5M) | 24–34 | 4–10 | sMRI, T2, MRA, MRV, rsfMRI, task | 3T Siemens | OpenfMRI | Gordon et al., Neuron 2017 |
| 2017 | [HBN-SSI](http://fcon_1000.projects.nitrc.org/indi/hbn_ssi/index.html) | 13 (8F/5M) | 21–42 | ~14 | sMRI, rsfMRI, task fMRI, DKI | 1.5T Siemens | Open | O'Connor et al., GigaScience 2017 |
| 2017 | Reproducibility (McGuire) — Brain Behav | 25 (5F/20M) | 18–41 | 3 | sMRI, dMRI, T2, ASL, MRS | 3T Siemens | Restricted | McGuire et al. 2017 |
| 2017 | Day2day — BMC Neurosci | 8 (6F/2M) | 24–32 | 11–50 | sMRI, rsfMRI, T2 hippo, DTI, MRS | 3T Siemens | Email authors | Filevich et al. 2017 |
| 2017 | [Yale Test-Retest](http://fcon_1000.projects.nitrc.org/indi/retro/yale_trt.html) | 12 | — | 4 sess × 6 runs | T1, rsfMRI | — | Open | Noble et al., Cereb Cortex 2017 |
| 2017 | [DWI test-retest (Boekel)](http://www.nitrc.org/projects/dwi_test-retest/) | 34 (18F) | 19–36 | 2 (+ subsample 4) | T1, DWI | 3T | Open | Boekel et al., Psychophysiology 2017 |
| 2016 | NTUH — PLoS One | 34 (19F/15M) | 34–85 | 10–24 | sMRI | 1.5T/3T GE & Siemens | Restricted | Yang et al. 2016 |
| 2015 | [CCBD](https://doi.org/10.6084/m9.figshare.2007483) | 30 (15F/15M) | 20–30 | 10 | sMRI, rsfMRI | 3T GE | Open (figshare) | Chen et al., PLoS One 2015 |
| 2015 | [Yale Hi-Res Controls](http://fcon_1000.projects.nitrc.org/indi/retro/yale_hires.html) | 120 | — | 2 anat + 6 runs | T1, rsfMRI | — | Open | Finn et al., Nat Neurosci 2015 |
| 2015 | [7T test-retest (MPI)](http://openscience.cbs.mpg.de/7t_trt/) | 22 (12M/10F) | 21–30 | 2 sess, multi | T1, rsfMRI, submm rsfMRI | 7T | Open | Gorgolewski et al., Sci Data 2015 |
| 2015 | [High-angular dMRI (Rokem)](https://purl.stanford.edu/ng782rw8378) | 2 M (27, 36) | — | 2 × b=1000/2000/4000 | dMRI | 3T GE | Open | Rokem et al., PLoS One 2015 |
| 2014 | [Maclaren test-retest](https://openfmri.org/dataset/ds000239/) | 3 (1F/2M) | 26–31 | 20 | sMRI | 3T GE | OpenfMRI | Maclaren et al., Sci Data 2014 |
| 2013 | Gorgolewski 2013 — NeuroImage | 10 | 50–58 | 2 sess (T1 + 4 tasks) | T1, task fMRI | 1.5T GE | Restricted | Gorgolewski et al. 2013 |
| 2011 | Multi-parametric (Landman) — NeuroImage | 21 (11M/10F) | 22–61 | Multi | T1, DTI, rsfMRI, ASL, qT1/qT2 | 3T | Restricted | Landman et al. 2011 |
| 2010 | Duke ScanRescan — HBM | 23 (9F) | ~23 | 4 (7–9 d apart) | T1 | 3T | Restricted | Morey et al. 2010 |
| — | [Yale Low-Res Controls](http://fcon_1000.projects.nitrc.org/indi/retro/yale_lowres.html) | 100 | — | 2 anat + 8 runs | T1, rsfMRI | Open | — |
| — | [EEG/ERP test-retest](https://figshare.com/articles/_/2068626) | 4 | — | 10 sessions / 10 days | EEG (128ch, 512 Hz) | Open (figshare) | — |

### Related: meta-resources for reliability

| Dataset | N | Note |
|---|---|---|
| [CoRR](http://fcon_1000.projects.nitrc.org/indi/CoRR/html/) | 1629 across 32 sites | Aggregates many retest cohorts (HBN-SSI, NYU, BNU, IPCAS, etc.) |
| [Open BHB](https://baobablab.github.io/bhb/) | 5330 + 661 retest | Brain-age benchmark, multi-site healthy |
| HCP Test-Retest | 45 from HCP-YA | Gold-standard reliability ([humanconnectome.org](https://www.humanconnectome.org/)) |
| HCP 7T Retest | 33 | 7T rsfMRI/dMRI repeat |

---

## 4. Longitudinal developmental / aging cohorts

| Year | Dataset | N | Age | Schedule | Modalities | Access |
|---|---|---|---|---|---|---|
| 2019 | [OASIS-3](https://www.oasis-brains.org/) | 1098 | 42–95 | ~2000 sessions | T1, DTI, rsfMRI, ASL, PET | Application |
| 2019 | Infants longitudinal — [PNAS](https://doi.org/10.1073/pnas.1821523116) | 43 | 1–24 mo | 7 (1/3/6/9/12/18/24 mo) | MRI | Restricted |
| 2018+ | [ABCD](https://nda.nih.gov/abcd) | 11800+ | 9–10 baseline | 2-yearly, 10 yr planned | sMRI, fMRI, dMRI | Application (NDA) |
| 2018+ | [HCP-Aging](https://www.humanconnectome.org/study/hcp-lifespan-aging) | 1200 | 36–100 | + 200 retest | Full HCP protocol | Application |
| 2018+ | [HCP-Development](https://www.humanconnectome.org/study/hcp-lifespan-development) | 1300 | 5–21 | + retest subset | Full HCP protocol | Application |
| 2018 | BrainTime (Leiden) — [bioRxiv](https://www.biorxiv.org/content/early/2018/08/06/278358) | 240+ | — | 3 (~2 yr intervals) | T1 | Restricted | Klapwijk et al. |
| 2017+ | [UK Biobank Imaging](https://www.ukbiobank.ac.uk/) | 100000 target | 40–80 | Baseline + repeat visit (~10000) | T1, T2 FLAIR, SWI, dMRI, rsfMRI, tfMRI | Application |
| 2015 | [NCANDA](https://www.niaaa.nih.gov/research/major-initiatives/national-consortium-alcohol-and-neurodevelopment-adolescence) | 800+ | 12–21 baseline | Annual ≥5 yr, 5 sites | sMRI, dMRI, fMRI | Application |
| 2014 | [PNC](https://www.med.upenn.edu/bbl/philadelphianeurodevelopmentalcohort.html) | 1445 + 340 retest | 8–21 | Mostly cross-sec + retest subset | sMRI, dMRI, fMRI, ASL | dbGaP |
| 2014+ | [Cam-CAN](https://www.cam-can.mrc-cbu.cam.ac.uk/) | 700 (~280 with 2nd visit) | 18–88 | + follow-up subset | Multi-modal | Application |
| 2010 | OASIS Longitudinal — [oasis-brains.org](https://www.oasis-brains.org/) | 150 | 60–96 | ≥2 (183–1707 d) | T1 | Open | Marcus et al., JoCN 2010 |
| 2010 | [IMAGEN](https://imagen-project.org/) | 2000+ | 14 baseline | 14/16/19/22 yr | sMRI, fMRI | Application |
| 2007 | OASIS cross-sectional — [oasis-brains.org](https://www.oasis-brains.org/) | 416 (20 rescans ≤90 d) | 18–96 | 3–4 per session | T1 | Open | Marcus et al., JoCN 2007 |
| — | [BLSA imaging](https://www.blsa.nih.gov/) | 1500+ | Adult | Multi-year | T1, fMRI, PET | Application |
| — | [Generation R](https://generationr.nl/) | 9000+ | Pediatric | Multi-wave | MRI | Restricted |
| — | [Dallas Lifespan Brain Study](https://labs.utdallas.edu/dallaslifespanbrainstudy/) | 500+ | 20–89 | ~4 yr intervals | sMRI, fMRI, PET | Restricted |
| — | [NSPN (Cambridge)](https://www.nspn.org.uk/) | 300+ | 14–24 | 2 timepoints | sMRI, fMRI | Application |
| — | [MACS](https://for2107.de/) | 2000+ | Adult | 2 timepoints, 2 sites | Multi-modal | Restricted |
| — | [MPI-Leipzig Mind-Brain-Body](https://openneuro.org/datasets/ds000221) | 318 | 20–75 | 2 sessions | Multi-modal | OpenNeuro |
| — | NKI-RS / eNKI longitudinal — [INDI](http://fcon_1000.projects.nitrc.org/indi/enhanced/) | — | Lifespan | Multi-visit subset | Multi-modal | Application |
| — | SLIM (Southwest Longitudinal) | ~600 students | College | 3 timepoints | Multi-modal | Restricted |

---

## 5. Longitudinal clinical cohorts

### Alzheimer's disease / dementia

| Year | Dataset | N | Schedule | Modalities | Access |
|---|---|---|---|---|---|
| 2019+ | [OASIS-4](https://www.oasis-brains.org/) | 663 | Clinical referrals | Multi | Application |
| 2017+ | [PREVENT-AD](https://openpreventad.loris.ca/) | 400+ | Annual ≥3 yr | T1, FLAIR, ASL, DTI, rsfMRI | Open subset |
| 2014+ | [A4 / LEARN](https://a4study.org/) | 1000+ | Multi-year | T1, amyloid PET | Application |
| 2012+ | [DIAN](https://dian.wustl.edu/) | 500+ | Multi-year | T1, DTI, fMRI, PET, CSF | Application |
| 2010 | [MIRIAD](https://www.ucl.ac.uk/drc/research/methods/minimal-interval-resonance-imaging-alzheimers-disease-miriad) | 69 (46 AD, 23 ctrl) | Up to 9 scans over 2 yr | T1 | Open (registration) |
| 2009+ | [AIBL](https://aibl.csiro.au/) | 1100+ | 18 mo intervals | T1, FLAIR, PET | Application |
| 2004+ | [ADNI](https://adni.loni.usc.edu/) (1/GO/2/3/4) | 2400+ | 6–12 mo, up to 10+ timepoints | T1, T2, FLAIR, DTI, fMRI, ASL, PET | Application |
| — | [WRAP](https://wrap.wisc.edu/) | 1500+ | 2–4 yr cycle | T1, DTI, PET | Application |
| — | [NACC](https://naccdata.org/) | 40000+ | Annual | T1 + clinical | Application |

### Parkinson's & Huntington's

| Year | Dataset | N | Schedule | Modalities | Access |
|---|---|---|---|---|---|
| 2010+ | [PPMI](https://www.ppmi-info.org/) | 1400+ | Annual, multi-site | T1, DTI, rsfMRI, DAT-SPECT | Application |
| 2009+ | [Enroll-HD / PREDICT-HD / TRACK-HD](https://enroll-hd.org/) | 360 + 240 + 1000 | Annual ≥3 yr | T1, DTI, fMRI | Application |
| — | TRACK-PD | 350+ | Annual | T1, DTI, fMRI | Restricted |

### Multiple sclerosis

| Year | Dataset | N | Note | Access |
|---|---|---|---|---|
| 2021 | [MSSEG-2](https://portal.fli-iam.irisa.fr/msseg-2/) | 100 | 2 timepoints, lesion seg | Open (challenge) |
| 2017 | [ISBI2015 MS Lesion](https://smart-stats-tools.org/lesion-challenge) | 9 (5 with ROI) | 4–6 timepoints; T1/T2/FLAIR/PD | Open | Carass et al., NeuroImage 2017 |
| 2016 | [MSSEG-1](https://portal.fli-iam.irisa.fr/msseg-challenge/overview) | 53 | Multi-scanner | Open (challenge) |
| — | [OFSEP](https://www.ofsep.org/en/) | 70000+ | Multi-year French MS cohort | Restricted |

### Psychosis / schizophrenia

| Dataset | N | Note | Access |
|---|---|---|---|
| [FBIRN Phase II/III](https://coins.trendscenter.org/) | 5 traveling + patients | Multi-site (3T, 4 vendors); classic harmonization | Application |
| [B-SNIP](https://www.b-snip.org/) | 2400+ | Multi-site psychosis | NDA |
| [COBRE longitudinal](https://coins.trendscenter.org/) | 200+ | 2–3 timepoints | Application |

### Epilepsy

| Dataset | Note | Access |
|---|---|---|
| [MELD Project](https://meldproject.github.io/) | Multi-site FCD detection | Open |

---

## 6. Neuro-oncology — pre/post-treatment & longitudinal follow-up

All on [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/) unless noted.

| Year | Dataset | N | Timepoints | Tumor type | Modalities |
|---|---|---|---|---|---|
| 2024 | [BraTS 2024 post-treatment](https://www.synapse.org/brats2024) | 2200+ | Pre + post-treatment | GBM | Multi-parametric MRI |
| 2024 | [ReMIND (Brigham)](https://www.cancerimagingarchive.net/collection/remind/) | 114 | Pre + intra-op + post-op (incl. iUS) | Brain tumors (mixed) | MRI + intraoperative US |
| 2023 | [Burdenko-GBM-Progression](https://www.cancerimagingarchive.net/collection/burdenko-gbm-progression/) | 180 | Multi-timepoint progression | GBM | Multi-parametric MRI |
| 2023 | [RHUH-GBM](https://www.cancerimagingarchive.net/collection/rhuh-gbm/) | 40 | Pre + 3 post-op | GBM | Multi-parametric MRI |
| 2022 | [LUMIERE](https://www.cancerimagingarchive.net/collection/lumiere/) | 91 | Pre-op + ~4 follow-ups | GBM | Multi-parametric MRI |
| 2022 | [UCSF-PDGM](https://www.cancerimagingarchive.net/collection/ucsf-pdgm/) | 501 | Pre-op + follow-up subset | Glioma | Multi-parametric MRI |
| 2022 | [Brain-TR-GammaKnife](https://www.cancerimagingarchive.net/collection/brain-tr-gammaknife/) | 47 | Pre + multi follow-up post-SRS | Metastases | T1c MRI |
| 2021 | [UPENN-GBM](https://www.cancerimagingarchive.net/collection/upenn-gbm/) | 630 | Pre + post-op | GBM | Multi-parametric MRI |
| 2020 | [GLIS-RT](https://www.cancerimagingarchive.net/collection/glis-rt/) | 230 | Pre + radiotherapy planning | Glioma | MRI + RT structures |
| 2016 | [Ivy GAP](https://www.cancerimagingarchive.net/collection/ivygap/) | 39 | Multi-modal + follow-up | GBM | Multi-parametric MRI |

---

## Contributing

PRs adding new datasets, fixing broken links, or updating access status are welcome. Please keep entries within the existing table format and sort chronologically (newest first) within the appropriate section. For datasets that don't fit existing categories, add a new section rather than forcing them into an unrelated one.
