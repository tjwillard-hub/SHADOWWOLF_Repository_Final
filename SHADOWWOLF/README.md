# SHADOWWOLF
**Automated Cryptographic Discovery and Risk Assessment**

TJ Willard | M.S. Computer Science capstone | Fall 2026

## Overview

SHADOWWOLF is a Python research prototype for discovering cryptographic dependencies from network captures and controlled system artifacts, recording observations in SQLite, classifying evidence of quantum-vulnerable public-key cryptography, and estimating migration-priority risk.

**Research question:** Can automated analysis of network and system data accurately identify cryptographic dependencies and prioritize systems according to their risk from quantum-vulnerable cryptography?

| Module | Version | Role |
|---|---|---|
| THANETOWER | 0.2 | Stream packet captures and summarize metadata |
| AEGISNET | 0.4 | Extract TLS handshake evidence with TShark; normalize by TCP stream |
| LUCKYAPPLE | 0.2 | Discover OpenSSL configuration settings and X.509 public-key metadata |
| NIGHTSTAR | 0.3 | Construct and integrate a SQLite cryptographic inventory |
| QUANTUMSENTINEL | 0.3 | Rule-based classification and legacy cipher warnings |
| SPECTRUMGUARD | 0.3 | Compute bounded risk and controlled migration priorities (0.2/0.3) |
| DATAMIRAGE | 0.4 | Report observations, controlled metrics and risk analytics |
| SHADOWWOLF-GT | 0.3 | Controlled ground-truth validation |

## Installation

### Google Colab (recommended)

1. Download or clone this repository.
2. Upload the repository folder to Google Drive as `MyDrive/SHADOWWOLF` for full-data reproduction, or upload only `code/SHADOWWOLF_Final.ipynb` for controlled validation.
3. Open `code/SHADOWWOLF_Final.ipynb` in Colab. Section 1 installs missing Python packages and, in capture mode, can install TShark.
4. Select the execution mode as described below and choose **Runtime > Run all**.

### Local Jupyter

Install Python 3.10 or newer, then from the repository root:

```bash
python -m venv .venv
# Activate .venv for your operating system (see below)
python -m pip install -r requirements.txt
jupyter notebook code/SHADOWWOLF_Final.ipynb
```

Activate the virtual environment before installing packages (Windows PowerShell: `.venv\Scripts\Activate.ps1`; Linux/macOS: `source .venv/bin/activate`). In capture mode, separately install Wireshark/TShark and put `tshark` on PATH. SQLite is included with Python. In Section 1, set `PROJECT_ROOT` to your extracted repository root and `MOUNT_GOOGLE_DRIVE = False`. The notebook records actual dependency versions in `results/environment.json` each run.

## Execution

Set `INPUT_MODE` in Section 1 of the final notebook:

| Mode | Requirements | Scope |
|---|---|---|
| `controlled` (default) | No external input | Generates controlled system artifacts; runs discovery, classification, risk and evaluation tests |
| `capture` | `data/CIC-IDS2017/FRIDAY-SHADOWWOLF-TLS-Complete.pcapng` | Runs all seven modules from the original experiment capture |
| `normalized_csv` | `output/csv/aegisnet_tls_normalized_v04.csv` | Rebuilds inventory and downstream results using original normalized AEGISNET observations; skips packet ingestion/extraction |

Run all cells from a fresh runtime. The full-data modes are intended for the exact original 52,546-network-observation experiment; count assertions are not universal dataset requirements. The controlled mode requires no Drive mount. All modes create a timestamped directory beneath `RUN_PARENT`, protecting source files and the original database from modification. Colab's default output directory is temporary; copy the completed run to Drive before disconnecting or set `RUN_PARENT` to a persistent location.

`code/SHADOWWOLF_Development.ipynb` preserves historical development source and intermediate implementations. Its saved outputs are stripped for publication. It is not designed for uninterrupted fresh-runtime execution; use the final notebook instead.

## Data and provenance

The original experiment uses a project-selected TLS packet capture derived from Friday CIC-IDS2017 traffic. See [data/README.md](data/README.md) for input filenames and attribution. Controlled fixtures are generated locally by LUCKYAPPLE and SHADOWWOLF-GT, including intentionally malformed certificate inputs. No private keys are written to disk by the fixture generation code. The included controlled fixtures are the actual artifacts from the December 7, 2026 final capture-mode execution, including their public test certificates. New runs regenerate the fixtures and certificates, so certificate serial numbers and timestamps can differ.

This repository includes the exact capture used by the final run, the extracted and normalized AEGISNET CSVs, the rebuilt SQLite inventory, the controlled test manifests and predictions, and the final result exports. All three execution modes have their required project inputs. The capture is the SHADOWWOLF-specific subset of the public CIC-IDS2017 dataset, not the entire upstream Friday capture. The archive includes a dataset attribution and SHA-256 checksums in [data/README.md](data/README.md).

## Major results

The final notebook was successfully run in Google Colab on December 7, 2026 in both controlled mode and full capture mode. The full run rebuilt 52,551 inventory records, stored 52,551 assessments, and generated 52,551 observational risk rows. The archived SQLite database passed its integrity check, all assessment records linked to inventory observations, and the normalized CSV matched the stored network fields. A separate normalized-CSV execution of the final notebook reproduced the archived aggregate tables, controlled tests, synthetic priorities and all 52,551 observational risk rows by evidence and bounds.

| Original experiment metric | Result |
|---|---:|
| Network stream observations | 52,546 |
| System observations (controlled files) | 5 |
| Total inventory and stored assessment records | 52,551 |
| Network observations with quantum-vulnerable public-key classification | 52,166 |
| Network observations with insufficient evidence | 380 |
| Network quantum-vulnerable classification share | 99.28% |
| Network observations with RC4/3DES legacy warning | 543 |
| Fully specified observational risk scores | 0 |

The original capture contains 108,369 TCP/IPv4 packets and the raw AEGISNET extraction contains 104,714 handshake rows. These are different units from the 52,546 normalized network stream observations.

| Observational risk bounds (0–100) | Records |
|---|---:|
| 0–100 | 384 |
| 30–100 | 51,624 |
| 50–100 | 543 |

### Controlled evaluation (SHADOWWOLF-GT v0.3)

| Test group | Passed | Total |
|---|---:|---:|
| TLS configuration discovery | 8 | 8 |
| Certificate discovery (including error handling) | 7 | 7 |
| Quantum-vulnerability classification | 4 | 4 |
| Total | 19 | 19 |

The 15 discovery cases produce TP=10, TN=5, FP=0, FN=0, precision=1.00, recall=1.00 and F1=1.00. QUANTUMSENTINEL also passed 35 implementation checks; those checks overlap the four classifier cases and should not be added as independent validation. SPECTRUMGUARD reproduced synthetic risk scores of 100, 93, 66, 58, and 24 (descending priority).

### Limitations

- The network results describe observed TLS streams, not confirmed unique assets or independently verified network certificates.
- The 22-suite mapping is a limited registry, not a universal TLS or post-quantum scanner. Insufficient evidence remains explicitly identified.
- The finite project-designed controlled fixtures do not establish held-out network discovery accuracy, generalization, or enterprise-scale performance. The 99.28% classification share is not detection accuracy.
- Observational migration risk uses bounds because exposure, sensitivity and criticality information is unavailable; the five complete rankings are synthetic.
- Test certificates regenerated in later runs have different identities and timestamps, while retaining the intended cryptographic properties.
- No active network scanning or exploitation is necessary; analysis is offline.

## Repository layout

- `code/`: consolidated execution notebook and historical development source.
- `data/`: original experiment capture, final controlled system fixtures, portable ground-truth manifest and predictions, final SQLite inventory, and dataset provenance.
- `output/csv/`: final THANETOWER capture summary, AEGISNET raw handshake and normalized discovery CSVs, and LUCKYAPPLE discovery CSVs.
- `output/ground_truth/`: preliminary seven-case validation export.
- `results/`: verified final controlled metrics, classification and risk exports, visualization, and execution environment information.
- `requirements.txt`: Python dependencies.
- `.gitignore`: runtime artifacts, private-key patterns and backup exclusions.

## AI use disclosure

OpenAI ChatGPT was used during the project to assist with Python code drafting, debugging, troubleshooting Google Colab and SQLite, developing and checking controlled test cases, interpreting results, improving report language and figures, and consolidating the final execution notebook and repository documentation. Assistance included prompts requesting implementation steps, fixes for specific execution errors, validation procedures, and revisions to technical documentation. I ran the notebook and tests, examined the actual outputs, corrected implementation and reporting issues during the iterative development process, and verified the final controlled and full-capture runs in Google Colab. The results and conclusions reported are based on observed program outputs and the stated experimental design, not invented AI-generated measurements. I am responsible for the final work and its limitations.

Course AI-use policy: https://angelo.campusconcourse.com/view_syllabus?course_id=23653

## Dataset attribution

Canadian Institute for Cybersecurity, University of New Brunswick, *Intrusion Detection Evaluation Dataset (CIC-IDS2017)*, 2017. https://www.unb.ca/cic/datasets/ids-2017.html

I. Sharafaldin, A. H. Lashkari, and A. A. Ghorbani, “Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization,” in *Proceedings of the 4th International Conference on Information Systems Security and Privacy (ICISSP)*, Portugal, 2018.

CIC dataset redistribution guidance: https://www.unb.ca/cic/datasets/ (redistribution permitted with dataset and paper attribution).
