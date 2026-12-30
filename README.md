# BizFlow ERP

<!-- DS9-discovery -->
**ERP software in Node.js — source code and local demo.**

Enterprise resource planning demo, purchase orders, supplier management, goods receipt and stock control. Explore the documented setup, workflow and scope before adapting it; local portfolio MVP, not a hosted production service.
<!-- /DS9-discovery -->

<!-- DS9-visitor-intro -->
**Follow the stock, not just the spreadsheet.**

Walk a purchase order from supplier through goods receipt to inventory. Inspect the transaction handling that keeps stock changes consistent.

[Explore the demo instructions](#local-development) · [Source ZIP](https://github.com/shakaleita/bizflow-erp/archive/refs/heads/main.zip) · [DS9 engineering portfolio](https://github.com/shakaleita)

**Start with synthetic data on your own machine.** Read the setup and security limitations below before running or adapting the software. If the project is useful, star the repository and share a reproducible suggestion for improvement.
<!-- /DS9-visitor-intro -->


**Procurement / Operations** · Python · Flask · SQLite · Portfolio case study

> Procurement and inventory mini-ERP with suppliers, catalogue, purchase orders and stock receipts.

### At a glance

| | |
| --- | --- |
| **Core workflow** | Suppliers → products → purchase orders → stock receipt |
| **Highlights** | Purchase order lines, one-time goods receipt, stock ledger updates |
| **Persistence** | Local SQLite database |
| **Maturity** | Functional portfolio MVP — not production hardened |


## Engineering edition: measurable behaviour

- **Live read-only reporting:** `GET /api/insights` derives aggregates from stored business data (not hard-coded numbers).
- **Review path:** [Five-minute walkthrough](docs/DEMO.md) · [API reference](docs/API.md) · [Engineering decisions](docs/ENGINEERING.md).
- **License:** MIT. **Operational maturity:** local educational MVP, not an internet-facing production service.
- **Container:** `docker compose up --build` binds the demo to `127.0.0.1` and stores its SQLite file in a persistent named volume.

## Product capabilities

- Maintain supplier and product catalogue
- Create purchase orders with quantities and unit costs
- Receive purchase orders into stock once
- View stock-on-hand and inventory value

## Architecture

```mermaid
flowchart LR
  UI[Responsive web UI] --> API[Domain-specific routes]
  API --> VAL[Validation & workflows]
  VAL --> DB[Relational database]
```

### Design decisions

- **Domain-specific modelling:** the entities and routes reflect a real procurement / operations workflow rather than generic records.
- **Portable setup:** the application can be run locally with documented tooling; no paid external API keys are required.
- **Explicit boundaries:** this is a demonstrable MVP. Auth, tenancy, logging, scalability and operational security need additional engineering before production use.

## Local development

```bash
python -m venv .venv
# Activate it, then:
pip install -r requirements.txt
python app.py
```
Open http://localhost:5000. Database is created on first run.

## Tests

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

The GitHub Actions workflow runs integration tests of real API behaviour. These tests cover representative workflows and validations; they do not imply comprehensive security or load testing.

## API and UX

The project provides a browser-based demo with JSON API endpoints. See the application source for concrete endpoints. No hosted demo is claimed.

## Roadmap

- Multi-warehouse support; purchase approval workflow.
- Authentication, authorisation, secure secrets management, and deployment configuration.
- Database migrations and backups where not already available, along with comprehensive accessibility and end-to-end testing.

## Security and scope

Local demonstration only; do not deploy publicly with real customer data as-is. The `.env.example` documents configuration; do not commit `.env`, credential files, database files, or third-party API keys. See [SECURITY.md](SECURITY.md).

## Project maintenance

- [CONTRIBUTING.md](CONTRIBUTING.md) — development conventions and review expectations
- [.github/workflows/checks.yml](.github/workflows/checks.yml) — automated checks
- [CHANGELOG.md](CHANGELOG.md) — release notes
