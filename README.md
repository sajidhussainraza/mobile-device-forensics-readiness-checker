<p align="center">
  <img src="assets/banner.svg" alt="Mobile Device Forensics Readiness Checker banner" width="1280">
</p>

<h1 align="center">Mobile Device Forensics Readiness Checker</h1>

<p align="center"><strong>Check declared mobile-forensics readiness: acquisition methods, encryption handling, cloud-data scope, legal authority, tool validation and evidence storage. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Phones hold the timeline. Be ready before you need it. This tool turns a declared forensic program posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: digital forensics.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 mobile_device_forensics_readiness_checker.py examples/sample-hardened.json
python3 mobile_device_forensics_readiness_checker.py examples/sample-exposed.json --format json
python3 mobile_device_forensics_readiness_checker.py examples/sample-critical.json --format csv --output report.csv
python3 mobile_device_forensics_readiness_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "forensic_programs": [
    {"id": "forensic-program-1", "criticality": "critical",
     "acquisition_methods_defined": true, "encryption_handling_planned": false}
  ]
}
```

Each forensic program declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `acquisition_methods_defined` | critical | 20 | Acquisition methods not defined |
| `encryption_handling_planned` | critical | 18 | Device encryption not planned for |
| `legal_authority_checked` | high | 14 | Legal authority not checked |
| `cloud_data_scope_defined` | high | 12 | Cloud-data scope not defined |
| `tools_validated` | high | 12 | Forensic tools not validated |
| `evidence_storage_secure` | medium | 10 | Evidence storage not secure |
| `app_artifact_coverage` | medium | 8 | App artifact coverage unknown |
| `readiness_drilled` | low | 6 | Mobile readiness never drilled |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
