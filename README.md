# CIPHER — Linux Security Log Analysis and Detection

**CIPHER** is a Python-based Linux security log analysis tool developed to identify potentially suspicious SSH authentication activity and misuse of privileged system operations in a controlled Linux environment.

The project uses a modular architecture that integrates two independent security detection modules into a single application:

- **SSH Detection Module:** Analyzes SSH authentication logs to identify suspicious login patterns.
- **Linux Audit Detection Module:** Analyzes Linux Audit (`auditd`) records to identify potentially unauthorized privileged file access and file deletion.

CIPHER was developed as an educational security monitoring prototype to demonstrate log analysis, rule-based threat detection, Python development, and the integration of independent security modules.

## Architecture

The application uses `main.py` as its central entry point. Users can execute the SSH module, the Linux Audit module, or both modules together.

```text
CIPHER/
├── main.py
├── config/
│   └── settings.json
├── ssh/
│   ├── ssh_parser.py
│   └── test_logs/
│       ├── negative_test_logs.txt
│       ├── positive_test_logs.txt
│       ├── ssh04_negative.txt
│       ├── ssh04_positive.txt
│       ├── ssh04_sequence_reset_test.txt
│       ├── ssh05_negative_test.txt
│       ├── ssh05_positive_test.txt
│       └── test_logs.txt
├── audit/
│   ├── audit_detector.py
│   ├── data/
│   │   ├── payroll-audit-raw.log
│   │   └── payroll-delete-raw.log
│   └── test_logs/
│       ├── audit01_negative.txt
│       └── audit02_negative.txt
├── README.md
└── .gitignore
```

## Detection Capabilities

### 1. SSH Detection Module

The SSH module analyzes authentication log entries using five detection signatures designed to identify potentially suspicious login behavior.

| Signature | Detection | Default threshold |
|---|---|---|
| SSH-01 | Repeated authentication failures from the same source IP | 5 failed attempts |
| SSH-02 | Attempts using distinct invalid usernames from the same source IP | 3 usernames |
| SSH-03 | One source IP targeting multiple different usernames | 5 usernames |
| SSH-04 | Repeated failed logins followed by a successful login for the same username and source IP | 5 failed attempts |
| SSH-05 | Multiple source IPs attempting to access the same username | 5 distinct IPs |

Each signature uses a configurable time window, with a default of 60 minutes.

The module supports:

- **Offline analysis:** Processes prepared SSH log files for testing and evaluation.
- **Live analysis:** Retrieves SSH authentication events from the Ubuntu system journal using `journalctl`.

### 2. Linux Audit Detection Module

The Linux Audit module analyzes audit records and currently implements two detection rules.

| Rule | Detection |
|---|---|
| AUDIT-01 | Unexpected privileged access to a protected payroll file |
| AUDIT-02 | Deletion of a protected payroll file |

The module examines audit event information, including user IDs, effective user IDs, system calls, and protected file paths.

Audit events are generated in a controlled Ubuntu environment using `auditd`. The project includes saved audit log captures, allowing the detection rules to be evaluated without reproducing the original laboratory environment.

The module can analyze supplied audit log files, including freshly generated captures.

## Requirements

- Linux environment (Ubuntu recommended).
- Python 3.
- Linux Audit (`auditd`) when generating your own audit events.
- Access to SSH authentication logs for live SSH analysis.

CIPHER was developed and tested in an Ubuntu virtual machine using Python.

## Running CIPHER

Run all commands from the root directory of the project.

### Run both modules

```bash
python3 main.py --module all
```

Runs SSH detection using its configured live log source and analyzes the available audit datasets.

### Run only the SSH module

```bash
python3 main.py --module ssh
```

### Run SSH detection with a test dataset

Positive test:

```bash
python3 main.py --module ssh --log-file ssh/test_logs/positive_test_logs.txt
```

Negative test:

```bash
python3 main.py --module ssh --log-file ssh/test_logs/negative_test_logs.txt
```

### Run only the Linux Audit module

Run both audit rules:

```bash
python3 main.py --module audit
```

Run AUDIT-01:

```bash
python3 main.py --module audit --audit-rule audit01
```

Run AUDIT-02:

```bash
python3 main.py --module audit --audit-rule audit02
```

### Run audit detection using negative test datasets

AUDIT-01:

```bash
python3 audit/audit_detector.py --rule audit01 --log audit/test_logs/audit01_negative.txt
```

AUDIT-02:

```bash
python3 audit/audit_detector.py --rule audit02 --log audit/test_logs/audit02_negative.txt
```

Both negative test datasets are expected to generate zero alerts.

## Configuration

SSH detection thresholds and time windows are stored in:

```text
config/settings.json
```

Example configuration:

```json
{
    "ssh": {
        "SSH-01": {
            "threshold": 5,
            "window_minutes": 60
        },
        "SSH-02": {
            "threshold": 3,
            "window_minutes": 60
        },
        "SSH-03": {
            "threshold": 5,
            "window_minutes": 60
        },
        "SSH-04": {
            "threshold": 5,
            "window_minutes": 60
        },
        "SSH-05": {
            "threshold": 5,
            "window_minutes": 60
        }
    }
}
```

Thresholds and time windows can be adjusted to change detection sensitivity. The main application also supports command-line overrides for SSH detection settings.

## Testing and Evaluation

The SSH module includes positive and negative test datasets to evaluate the behavior of its five detection signatures.

Testing covers:

- Repeated failed login attempts.
- Invalid username probing.
- Multiple account targeting.
- Failed logins followed by successful authentication.
- Distributed login attempts from multiple source IP addresses.
- Negative scenarios where detection thresholds or required conditions are not met.

The Linux Audit module uses positive and negative datasets derived from audit records captured in a controlled Ubuntu environment.

**Positive testing:**

- `payroll-audit-raw.log` — unexpected privileged file access.
- `payroll-delete-raw.log` — deletion of a protected file.

**Negative testing:**

- `audit01_negative.txt` — legitimate privileged file access by an approved administrator.
- `audit02_negative.txt` — normal audit rule configuration without file deletion.

The negative datasets were extracted from the original audit logs without modifying the recorded event values.

Integration testing was also performed to verify that both modules could execute through the main application and return their findings in a combined output.

## Limitations

- CIPHER is an educational security monitoring prototype, not a replacement for a full SIEM platform.
- The SSH module supports live authentication log retrieval and offline log analysis.
- The Linux Audit module analyzes saved or supplied audit logs but does not currently provide continuous real-time monitoring.
- Detection thresholds are configurable and may require adjustment for different environments.
- Alerts represent potentially suspicious behavior and should not be treated as definitive proof of an attack.
- SSH-05 is evaluated using simulated datasets containing multiple source IP addresses.

## Contributors

CIPHER was developed collaboratively as part of a cybersecurity project.

- **Krishna Kunwar** — SSH Detection Module and application integration.
- **Kehinde Adebimpe Adeyinminu** — Linux Audit Detection Module and application integration.

Both contributors were involved in developing and testing their respective modules as part of the integrated application.

This repository is a personal showcase fork of the original collaborative project.
