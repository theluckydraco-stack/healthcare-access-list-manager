# Healthcare Access List Manager (hACL)

hACL is a Python tool that automates the management of IP allow lists used to restrict network access.

It processes approved additions and removals, validates IP addresses and records changes for auditing. The tool also handles interrupted updates to maintain consistency between the allow list and its audit records.

Developed using a simulated healthcare environment, hACL can support routine access reviews and incident response workflows.

## Features

- Add and remove IP addresses from an allow list.
- Validate IPv4 addresses and remove duplicate entries.
- Reject conflicting addition and removal requests.
- Record changes and validation results in JSON Lines (JSONL) audit logs.
- Use atomic file replacement to prevent partially written allow lists.
- Recover interrupted updates using SHA-256 hashes.
- Support command-line execution and integration through a Python API.

## How It Works

hACL validates the input files and calculates the required changes before modifying the allow list.

When a transaction requires auditing, hACL first writes a `prepared` audit record containing the proposed changes and the SHA-256 hashes of the original and intended allow-list states. It replaces the allow list if changes are needed, then marks the transaction as `committed`.

If execution is interrupted, hACL compares the current allow-list hash against the recorded hashes on the next run. A match with the updated state marks the transaction as `committed_recovered`; a match with the original state alone marks it as `aborted_recovered`. If neither matches, processing stops for manual review.

```mermaid
flowchart TD
    A[Recover any pending transaction] --> B[Read and validate input files]
    B --> C[Remove duplicate entries]
    C --> D{Conflicting requests?}
    D -->|Yes| E[Reject transaction]
    D -->|No| F[Calculate changes]
    F --> G{Audit activity?}
    G -->|No| H[Return result without writing]
    G -->|Yes| I[Write prepared audit record]
    I --> J{Allow list changed?}
    J -->|Yes| K[Atomically replace allow list]
    J -->|No| L[Mark audit record committed]
    K --> L
    L --> M[Return result]
```

In the following test, a simulated audit write failure occurred after the allow list was replaced. Recovery identified the completed update and reconciled the audit record.

![Simulated audit write failure and successful transaction recovery](assets/images/transaction-recovery.png)

## Installation

hACL requires Python 3.12 or later and has no external runtime dependencies. No installation is required to run the script directly.

From the project directory:

```bash
python3 hACL.py
```

This modifies the supplied allow-list file in place. Use a working copy of the sample data to repeat the original example.

## Usage

hACL processes three input files:

| File | Description |
|---|---|
| `allow_list.txt` | Currently authorised IP addresses. |
| `remove_list.txt` | IP addresses approved for removal. |
| `add_list.txt` | IP addresses approved for addition. |

Sample inputs are provided in the `data/` directory. Each file contains whitespace-separated IPv4 addresses, typically one per line.

To specify custom file paths:

```bash
python3 hACL.py \
  --allow data/allow_list.txt \
  --remove data/remove_list.txt \
  --add data/add_list.txt \
  --audit data/audit_log.jsonl
```

To return results in JSON format:

```bash
python3 hACL.py --json
```

For available command-line options:

```bash
python3 hACL.py --help
```

### Python API

hACL can also be imported into other Python applications.

```python
from hACL import update_allow_list

result = update_allow_list(
    allow_file="data/allow_list.txt",
    remove_file="data/remove_list.txt",
    add_file="data/add_list.txt",
    audit_file="data/audit_log.jsonl",
)

print(result.to_dict())
```

## Example

Running hACL against the supplied healthcare access review data removed 14 addresses and added 10, reducing the allow list from 90 to 86 addresses.

![hACL execution results using the sample healthcare access review data](assets/images/example-output.png)

Invalid addresses and duplicate requests were excluded from processing. Requests to remove absent addresses or add existing addresses were recorded in the audit log alongside the applied changes, timestamps, transaction status and state hashes.

## Testing

Install the development dependencies in a virtual environment and run the test suite from the project directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -e ".[dev]"
python3 -m pytest
```

The test suite covers input validation, access-list updates, file handling failures and transaction recovery. All 20 tests passed on Python 3.13.5, with 93% statement coverage and 91.11% combined statement and branch coverage.

![Pytest results showing 20 passing tests and 91.11% combined coverage](assets/images/test-results.png)

Continuous integration in the [original repository](https://github.com/theluckydraco-stack/python-security-engineering-portfolio/actions/runs/30162813258) covers Python 3.12 and 3.13.

## Limitations

- Supports IPv4 addresses only; CIDR ranges are not supported.
- Manages local allow-list files without directly configuring firewalls or other network security systems.
- Assumes access requests have been approved before processing; subnet policy and requester authorisation are not checked.
- Designed for sequential execution; concurrent updates are not supported.
- SHA-256 hashes support transaction recovery but do not protect audit records against tampering.

## Acknowledgements

hACL builds on an IP allow-list management exercise from the Google Cybersecurity Professional Certificate, extending it to support access additions, stricter input validation, transaction recovery and structured audit logging.

See the [changelog](CHANGELOG.md) for development history. The project is distributed under the MIT licence.
