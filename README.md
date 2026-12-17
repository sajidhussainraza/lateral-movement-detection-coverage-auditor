<p align="center">
  <img src="assets/banner.svg" alt="Lateral Movement Detection Coverage Auditor banner" width="1280">
</p>

<h1 align="center">Lateral Movement Detection Coverage Auditor</h1>

<p align="center"><strong>Audit declared detection coverage for lateral movement: admin-share access, remote services, pass-the-hash indicators, RDP anomalies and tiering violations. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Attackers move sideways. Your detections should look sideways too. This tool turns a declared detection program posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: offensive security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 lateral_movement_detection_coverage_auditor.py examples/sample-hardened.json
python3 lateral_movement_detection_coverage_auditor.py examples/sample-exposed.json --format json
python3 lateral_movement_detection_coverage_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 lateral_movement_detection_coverage_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "detection_programs": [
    {"id": "detection-program-1", "criticality": "critical",
     "admin_share_monitoring": true, "remote_service_creation_alerts": false}
  ]
}
```

Each detection program declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `admin_share_monitoring` | critical | 18 | Admin-share access not monitored |
| `remote_service_creation_alerts` | critical | 16 | Remote service creation not alerted |
| `pass_the_hash_indicators` | high | 14 | Pass-the-hash indicators not detected |
| `rdp_anomaly_detection` | high | 12 | RDP anomalies not detected |
| `tiering_violation_alerts` | high | 14 | Tiering violations not alerted |
| `wmi_psexec_tooling_signals` | medium | 10 | Remote execution tooling not signalled |
| `east_west_traffic_baselined` | medium | 10 | East-west traffic not baselined |
| `purple_team_validated` | low | 6 | Coverage not purple-team validated |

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
