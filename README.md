# SackTrace AI

**Open-source edge AI for industrial shipment verification and traceability.**

[Español](README.es.md) · [Architecture](docs/en/ARCHITECTURE.md) · [Roadmap](docs/en/ROADMAP.md) · [Contributing](CONTRIBUTING.md)

## Why this project exists
SackTrace AI aims to bridge the gap between digital dispatch orders and physical loading of bagged goods. Smaller industrial facilities need affordable, reproducible verification without dependence on cloud video processing or proprietary industrial vision platforms.

A future pilot would assess a single industrial loading dock using authorized data. The generic design considers manual, conveyor and forklift loading, multiple package weights and variable visibility across bagged-goods industries.

## Status: design and planning
The project owner reports initial Odoo integration testing. Results have not yet been published or independently verified. Computer vision, counting accuracy, evidence retention, release control and full pilot operation are not validated. This repository initially contains design and planning documents, not a working application. No external users, downloads or measured improvements are claimed.

## Planned capabilities
- Receive a versioned dispatch order and dock assignment from an ERP; proposed initial adapter: Odoo; version and contracts to be validated.
- Show the order and print a dispatch slip; offer a privacy-aware external loading status display.
- Detect, identify and count bagged goods locally; reconcile SKU and quantity with the order.
- Support manual, conveyor and forklift workflows; treat occlusion and uncertainty explicitly.
- Flag discrepancies, keep a human-supervised release workflow, and store restricted evidence for a configurable retention period (subject to an approved retention policy).
- Record events and KPIs, including loading time, throughput, waiting time and discrepancies.
- Continue local processing during network interruptions where possible; never release on missing or stale authorization.

## Design and contribution
Hardware, central hosting, recognition methods and quantitative acceptance thresholds are open decisions. See [requirements](docs/en/REQUIREMENTS.md), [testing](docs/en/TESTING.md), [privacy](docs/en/PRIVACY.md) and [KPIs](docs/en/KPIS.md). No camera footage, business records or production credentials belong in this repository. Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## License
Apache-2.0. See [LICENSE](LICENSE). Third-party components, models and datasets require separate license review. No affiliation with or endorsement by Odoo or any AI vendor is implied.
