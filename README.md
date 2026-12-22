# Ads Operations Automation

**English** | [Español](README.es.md)

**Public edition of a broader, privately maintained SEM automation system.**
It shows how direct integrations replace selected daily Supermetrics queries
and keep spend reports and client workbooks up to date. The code and rules
are published selectively; client data, credentials, deployment settings and
live infrastructure remain private. This is not a production installation guide.

### What The Private Workspace Supports

I use Codex as a single point of entry for day-to-day paid media operations.
The private workspace combines advertising APIs (Google Ads, Microsoft
Advertising and Meta Ads), Google Workspace (Sheets, Drive, Gmail and
Calendar), Apps Script, Python and GitHub Actions.

- **Monitor and analyze:** review spend, campaign performance and tracking;
  investigate discrepancies or failed updates.
- **Plan and manage campaigns:** use account data to prepare campaign
  structures and ad copy, and verify changes after they go live. Where
  permissions allow, I can create or edit campaigns in Google Ads after
  explicitly approving the specific action.
- **Automate recurring work:** refresh reports and client workbooks, send
  alerts and keep backups without starting each task by hand.

Automatic jobs do not modify ads or campaigns. Live changes are separate,
manual operations; this public repository does not include that access.

### Start Here

- **Understand the architecture.** Follow the [architecture guide](docs/ARCHITECTURE.md)
  from a spreadsheet button or scheduled trigger to GitHub Actions, Python,
  the advertising APIs and the resulting Google Sheets update.
- **Evaluate the engineering decisions.** Start with the cases below and the
  [reliability boundaries](docs/RELIABILITY.md). They explain what is protected
  when a data source is missing, a write fails or an operation is retried.

| Operational risk | Design decision | Where to look |
| --- | --- | --- |
| An account disappears or a daily worksheet is missing | Preserve recorded spend when access is lost; stop rather than replace the monthly amount when the source sheet is missing. | [Spend refresh](scripts/actualizar_consumos.py) |
| A monthly renewal is retried after a lost response | Write the date, any carried budget and the renewal marker in one batch; check the marker before renewing again. | [Reliability boundaries](docs/RELIABILITY.md) |
| A report needs a new campaign row, but operators control the sheet layout | Update the reporting blocks without resizing existing rows or columns. | [SEM workbook update](scripts/actualizar_fichas_sem.py) |

The advertising integrations read campaign data; the workbook routines are
designed to write to Sheets when configured. The operational workflow examples are inert,
and isolated checks do not verify live provider access or production schedules.
The spend script's dry-run flag is not a guarantee of zero writes.

## The Problem

SEM operations require two types of control to be updated every day:

1. Daily and accumulated advertising spend by account.
2. Client workbooks containing campaign performance, balances, budgets and
   historical reporting blocks.

Previously, much of this data depended on Supermetrics. This solution queries
the advertising APIs directly and writes the results to Google Sheets using
custom business rules. This provides:

- precise control over accounts, periods and statuses;
- idempotent updates without duplicate rows;
- fewer API writes through batch operations;
- support for retrospective spend adjustments;
- automated month and year transitions;
- operational checks beyond the original reporting query.

## Features

### Spend control

`scripts/actualizar_consumos.py`:

- discovers final advertising accounts under one or more manager accounts;
- includes accounts with spend even when paused or suspended;
- queries daily and monthly spend;
- refreshes the current and previous month to capture later adjustments;
- creates new monthly or yearly worksheets from existing templates;
- preserves historical data and prevents duplicates using the account ID;
- writes complete matrices to Google Sheets instead of updating cell by cell.

Monthly layouts stop at the actual last day (including leap years), and totals
span every valid day. When an account disappears from a manager or cannot be
read, recorded spending is preserved; missing access is not interpreted as zero.

### SEM client workbooks

`scripts/actualizar_fichas_sem.py`:

- queries campaign metrics from Google Ads and Microsoft Advertising;
- updates clicks, CTR, CPC, cost, conversions, cost per conversion,
  impressions, impression share and daily budget;
- maintains the live reporting block for the current period;
- archives previous periods and adjusts the required number of rows;
- renders periods as `Month YYYY` and metrics with up to two decimals, without
  dangling decimal separators;
- sorts campaigns by active status and then by descending cost;
- updates account status, actual spend and the active period;
- supports multiple advertising accounts aggregated into one client workbook;
- applies exceptional rules through configuration rather than embedding
  client names in public source code.

Existing row heights and column widths remain operator-controlled. The balance
block refreshes the current and immediately preceding period, rather than
silently recalculating every older month.

### SEM action verification

`scripts/verificar_acciones_calendario_sem.py`:

- interprets Calendar events that request a client pause or reactivation;
- compares the expected action with the real campaign state;
- groups incidents into a single notification;
- prevents duplicate alerts;
- uses read-only access to advertising platforms.

### Apps Script

The examples under `apps-script/projects/` demonstrate how Google Apps Script
acts as the interaction and orchestration layer:

- time-driven triggers that request scheduled updates;
- refresh buttons embedded in Google Sheets;
- protection against double clicks and duplicate executions;
- GitHub Actions dispatch through `workflow_dispatch`;
- balance alerts generated from spreadsheet data.
- end-date alerts sent ahead of fixed-term campaigns, with weekend adjustment
  and duplicate suppression.

In production, Apps Script communicates exclusively with private
infrastructure. The published files use configurable properties and contain no
real repository, spreadsheet, recipient or token values.

## Architecture

```mermaid
flowchart LR
    A["Google Ads API"] --> P["Python services"]
    M["Microsoft Advertising API"] --> P
    C["Google Calendar API"] --> P
    P --> S["Google Sheets"]
    P --> E["Email alerts"]
    G["Google Apps Script<br/>schedules and buttons"] -. "workflow_dispatch" .-> H["Private GitHub Actions"]
    H --> P
```

Dashed arrows represent the orchestration demonstrated by the source code.
This public repository does not have that connection enabled.

See [Architecture](docs/ARCHITECTURE.md) for the complete workflow, technical
decisions and limitations of the public version.

## Repository Structure

```text
apps-script/projects/      Examples of buttons, triggers and alerts
examples/workflows/        Production workflows as non-executable examples
scripts/                   Generic Python domain logic
scripts/microsoft_ads/     Isolated Microsoft Advertising provider
tests/                     Public package contracts
config_*.example.json      Fully fictitious configuration
docs/                      Architecture and reliability boundaries
AGENTS.md, pytest.ini       Agent entry point and isolated test discovery
```

The public package is generated by `scripts/build_public_repository.py` from
an explicit allowlist. `scripts/audit_public_repository.py` then rejects real
identities, emails, account IDs, Sheet IDs, credentials, local user paths and
values known to private configuration before publication. It also recognizes
high-confidence Google, Meta, GitHub and JWT credential formats.

See [reliability boundaries](docs/RELIABILITY.md) for missing-source protection,
atomic renewal markers and the limits of the example. [AGENTS.md](AGENTS.md) is
the entry point for coding agents.

## Running The Tests

CI is the only active GitHub automation. To validate locally:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest -q
```

The example configurations validate the code contract without contacting
external services.

## Security And Privacy

- No real client names or identifiers are published.
- No real manager account, advertising account or Google Sheets IDs exist.
- No internal emails, tokens, credentials or private keys are included.
- Operational workflows use the `.yml.example` extension and cannot run on
  GitHub.
- The package is generated from an allowlist and audited against known private
  data before publication.

Read [SECURITY.md](SECURITY.md) before opening an issue or proposing a change.
