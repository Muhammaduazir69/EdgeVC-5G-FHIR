# EdgeVC-5G-FHIR

Simulation code, 5G scenario configurations, adversary suite, run summaries and analysis scripts for the manuscript

> **Edge-Verified Credentials for FHIR Access over 5G New Radio: Break-Glass Auditing and an Adversarial Evaluation**
> Muhammad Uzair and Bassma G. Aldahlan. Submitted to *Computers & Security* (Elsevier).

Clinicians on handheld devices fetch FHIR health records over a private 5G standalone cell. An edge server in the local data network behind the UPF verifies each request's W3C Verifiable Credential and `did:self` identifier, checks a replicated, issuer-signed status list, and re-encrypts the cached record for the requester with single-hop proxy re-encryption, so the decision never leaves the site. An emergency (break-glass) rule lets a clinician outside the normal policy read a record; every such grant is signed by the edge and reported to the issuer's audit log. Six adversary classes run as live traffic over the radio. The design is compared with a central policy decision point reached over the core (C-ABAC, with decision caching, pushed invalidation, and a variant that fetches the record while the decision is pending), a validator quorum (BC-AC) and plain NDN, all with the same OpenSSL cryptography and calibrated CPU costs.

## Contents

| Path | What it holds |
|---|---|
| `src/`, `ned/` | The NDN modules written for this study (forwarder, consumer and adversary client, producer, issuer, PDP and validators, enforcement engine, status list, proxy re-encryption, break-glass audit, metrics) and the UDP face that carries NDN over INET/Simu5G |
| `simulations/nr5g/` | The 5G network (`HospitalNr.ned`), every experiment (`omnetpp.ini`), IP configuration (`demo.xml`), the calibrated CPU cost table (`cost_model.txt`) |
| `simulations/nr5g/results/` | One summary per run, 435 runs (`<Config>-<run>_summary.csv`) |
| `fhir_corpus/` | Synthea 10-patient sample bulk FHIR export used as record content (synthetic patients) |
| `paper_analysis/` | Scripts that regenerate every number, table and result figure of the paper |
| `docs/screenshots/` | Unedited OMNeT++ Qtenv screenshots of every scenario |
| `docs/DATA_DICTIONARY.md` | Every column of every output file, variant labels, verdict and status codes |

## Full dataset (Figshare)

Per-request logs (Interests with attack labels, decisions, status applies, credential lifecycle), the OMNeT++ scalar files with the Simu5G radio statistics, console logs and the screenshots are archived as a separate dataset on Figshare (EdgeVC-5G-FHIR dataset; the DOI is listed here once the record is public). Each archive keeps the repository paths, so unzipping it at the repository root places every file where the scripts expect it.

| Archive | Contents |
|---|---|
| `EdgeVC-5G-FHIR_run_summaries.zip` | 435 run summaries |
| `EdgeVC-5G-FHIR_per_request_logs.zip` | `_interests`, `_decisions`, `_applies`, `_lifecycle` logs of the 90 detailed runs |
| `EdgeVC-5G-FHIR_scalar_results.zip` | 435 OMNeT++ `.sca` files (gNB MAC/PHY and edge-server statistics) |
| `EdgeVC-5G-FHIR_run_console_logs.zip` | Cmdenv console output of every run |
| `EdgeVC-5G-FHIR_scenario_configuration.zip` | `omnetpp.ini`, `HospitalNr.ned`, `demo.xml`, `cost_model.txt` |
| `EdgeVC-5G-FHIR_simulator_screenshots.zip` | The 7 screenshots shown below |

## Scenario

One 3GPP NR standalone cell (Simu5G): a gNB at the center of the area (40 dBm, 50 resource blocks, proportional-fair scheduling in both directions, target BLER 0.01) and clinician UEs (26 dBm) placed uniformly in a 500 m square centered on the gNB. The UPF connects through a router to the edge server (`mecHost`, the NDN forwarder and enforcement point), to the data center (`dcHost`: producer, issuer, PDP, validator 0) over a link of delay `dcDelay` (5 ms unless swept), and to three site hosts that run validators 1 to 3. Clinicians have roles, units and clearances, and each sends 2 Interests per second over a catalog of 10,000 records with Zipf popularity (alpha = 0.8). Adversary UEs (`ueAtk`, red icons) run one attack class each at 2 Interests per second against clinician 0's credentials. Runs last 300 s of simulated time with a 20 s warm-up; seeds are fixed per repetition, and all designs run in lockstep on the same seeds.

| Configuration | Purpose | Swept factor | Runs |
|---|---|---|---|
| `NrScale` | All designs as the cell fills | 10, 20, 40, 60 clinician UEs | 140 |
| `NrAttack` | Adversary suite: replay, forged, stolen and tampered credentials, identifier spoofing, credential-free probing; plain NDN shows the suite is live | design, 20 UEs plus 6 adversary UEs | 40 |
| `NrBreakGlass` | Emergency access under each design, with edge-signed audit records | design, 40 UEs, break-glass rate 0.05 | 30 |
| `NrRevocationBurst` | Five clinicians revoked between 100 s and 110 s; revoked holders keep requesting | design, 30 UEs | 50 |
| `NrDevice` | Clinician device class | UE CPU slow-down 1, 4, 10 | 60 |
| `NrDistance` | Distance to the data center, including the PEP that fetches the record while the decision is pending | `dcDelay` 0.5, 1, 2, 5 ms | 100 |
| `NrPad` | Latency attribution: plain NDN padded to the size of signed Interests (+212 B) and protected Data (+289 B) | padding | 15 |

Total: 435 runs. `Smoke5g` is a one-run build check and is not used in the paper.

## Screenshots (OMNeT++ 6.0.3 Qtenv with Simu5G, unedited)

Each image is a full-screen capture of the running simulation, taken from run 0 of the configuration after several simulated seconds, with no editing. The status bar shows the configuration name, the simulated time and the next event. Clinician UEs are blue handsets, adversary UEs red.

| | |
|---|---|
| **NrScale** ![NrScale](docs/screenshots/nr5g_NrScale.png) | **NrAttack** ![NrAttack](docs/screenshots/nr5g_NrAttack.png) |
| **NrBreakGlass** ![NrBreakGlass](docs/screenshots/nr5g_NrBreakGlass.png) | **NrRevocationBurst** ![NrRevocationBurst](docs/screenshots/nr5g_NrRevocationBurst.png) |
| **NrDevice** ![NrDevice](docs/screenshots/nr5g_NrDevice.png) | **NrDistance** ![NrDistance](docs/screenshots/nr5g_NrDistance.png) |
| **NrPad** ![NrPad](docs/screenshots/nr5g_NrPad.png) | |

## Requirements

| Component | Version |
|---|---|
| OMNeT++ | 6.0.3 |
| INET | 4.5 |
| Simu5G | 1.2.2 |
| OpenSSL | 3.x (`libssl`, `libcrypto`), plus `zlib` |
| Python | 3.10+ with pandas, numpy, scipy, matplotlib (analysis only) |

Expected layout:

```
omnetpp-6.0.3/
  <any folder>/
    inet4.5/
    simu5G/
    EdgeVC-5G-FHIR/    <- this repository
```

Set `OMNETPP_ROOT` if the repository is not two levels below the OMNeT++ root.

## Build and run

```bash
./build.sh                                   # message classes, then a release build of ./NDNPreEncryption
./run_5g.sh NrAttack 0                       # one run in Cmdenv
./run_5g.sh NrAttack 0 -u Qtenv              # the same run in the graphical runtime
JOBS=8 ./run_experiments.py NrScale NrAttack NrBreakGlass NrRevocationBurst NrDevice NrDistance NrPad
```

Each run writes `simulations/nr5g/results/<Config>-<run>_summary.csv`; detailed configurations also write the per-request logs. `run_experiments.py` skips runs whose summary already exists.

Seeds are fixed per run number, so a rerun reproduces the published summary. Checked before release: `NrAttack` run 0, rebuilt and rerun from this repository, matches the published summary in 117 of 118 columns. The exception is `decision_cpu_measured_mean`, the wall-clock time of the real OpenSSL call on the machine that runs the simulation. It is a diagnostic: simulated processing time comes from the calibrated cost table, and the column is not used in the paper.

## Reproduce the paper's numbers, tables and figures

```bash
# unzip the Figshare archives at the repository root first (per-request logs are needed)
cd paper_analysis
python3 make_macros.py            # every number quoted in the paper -> out/numbers.tex
python3 figsB.py                  # result figures -> out/figs/, attack table -> out/tab_attacks.tex
python3 figB_architecture.py out/fig_architecture.pdf
```

Checked before release: with the Figshare data in place, `numbers.tex` and the attack table come out byte-identical to the manuscript's, and every result figure is pixel-identical.

## Data

The FHIR records in `fhir_corpus/extracted/` are the 10-patient sample bulk export distributed by the Synthea project (synthetic patients, no real health data).

## Citation

See `CITATION.cff`. Please cite the paper above once it is published.

## Author

Code and data: Muhammad Uzair, Department of Computer Science, COMSATS University Islamabad, Islamabad 45550, Pakistan. ORCID [0009-0002-4104-2680](https://orcid.org/0009-0002-4104-2680), muhammaduzairr69@gmail.com.

Co-author of the manuscript: Bassma G. Aldahlan, Department of Computer Science and Information Technology, Jubail Industrial College, Royal Commission for Jubail and Yanbu, Jubail 31961, Saudi Arabia.

## License

MIT, see `LICENSE`. The Synthea sample records in `fhir_corpus/` are distributed by the Synthea project under its own terms.
