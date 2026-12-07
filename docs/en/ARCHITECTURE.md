# Proposed architecture
Status: design, not deployed. ADRs must precede irreversible stack decisions.

```mermaid
flowchart TD
  ERP[ERP / Odoo adapter] -->|Versioned order and dock assignment| API[Coordinator and event store]
  API <-->|Authenticated sync and acknowledgments| EDGE[Dock edge node]
  EDGE --> UI[Operator UI and printer]
  CAM[Camera or other sensor] --> EDGE
  EDGE --> EV[Restricted evidence storage]
  API --> KPI[Dashboard and public status display]
  API --> AUTH[Release workflow and human review]
  AUTH --> CTRL[Independent authorized gate controller]
```

**Boundaries:** ERP owns orders, SKUs and inventory; coordinator owns dispatch sessions, event ledger and release requests; edge owns local sensing, durable queue and operator interaction; evidence storage is access-controlled; release controller owns physical actuation and independent safety interlocks. AI never directly drives the barrier. External display reads a minimal redacted projection.

**Lifecycle:** assigned → acknowledged → loading → review or reconciled → authorized → departed. Separate canceled and suspended states. Any order revision, additional load/unload, loss of critical sensor confidence or stale authorization invalidates pending release; use immutable events and explicit correction events, not destructive edits. An ERP update must target the correct shipment revision and never double-decrement inventory. Physical departure is confirmed separately from authorization.

**Contracts:** versioned order/assignment, acknowledgment, observation, discrepancy, correction, authorization, departure and device heartbeat. Include unique event ID, shipment ID, revision, dock, session, device, event time UTC and receive time, sequence, schema version; observations also include model/version, SKU or unknown, direction, confidence and evidence reference. Deduplicate by stable IDs; detect sequence gaps; use transactional outbox/retries, replay and reconciliation. See [synthetic contract](../../examples/assignment.json). It is illustrative only, not an actual Odoo payload.

**Offline:** use an outbound authenticated connection or private network, durable local storage and bounded queue. During a disconnect, finish observations for already acknowledged orders if safe; show stale status, block release until fresh authoritative reconciliation and authorized decision. Define a documented supervised contingency procedure, independent of the AI. Recover by replaying events without duplicate effects.

**Open decisions:** compare Jetson-class systems, mini PCs with GPU/iGPU and SBC+accelerator; benchmark model latency, sustained FPS, power, dust/thermal tolerance, supply, cost, support. Compare local server, cloud and hybrid with data residency, connectivity, backup and total cost. Compare packaging features, OCR/barcodes, tracking and auxiliary sensors; forklift stacks may need scan/verified pallet count rather than guessed hidden bags. Survey existing CCTV stream access and resolution, lighting, mounting and blind spots; don't assume surveillance cameras are adequate. Record decisions with rationale and measurements.
