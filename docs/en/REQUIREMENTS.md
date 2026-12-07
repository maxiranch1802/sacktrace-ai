# Requirements / planned, not implemented
| ID | Requirement | Verification |
|---|---|---|
| F01 | Receive ERP order, SKU, unit, pack weight, quantity and dock assignment/revision | Synthetic integration and staging ERP tests |
| F02 | Acknowledge assignment; reject stale/conflicting orders | Replay, revision, reassignment tests |
| F03 | Operator display and print order; labeled duplicate/reprint | Operator walkthrough; printer failure |
| F04 | Record start, pause, resume, finish, departure separately | Event sequence audit |
| F05 | Local detect/track/count SKU and net movement per line | Independent ground truth, bag-level tracking |
| F06 | Support distinct weights, packaging and loading modes; no weight-only SKU assumption | Mixed-SKU, pallet and conveyor scenarios |
| F07 | Warn unknown SKU, excess, shortage, duplicate, reverse movement or low confidence | Inject discrepancies and occlusion |
| F08 | Reconcile quantities per SKU and order revision; never treat unknown as matched | Negative tests and audit |
| F09 | Digital release plus future controlled gate interface; manual exceptions with role, reason, timestamp and audit | Interlock and authorization tests in simulator; no live actuation |
| F10 | Retain authorized evidence for configurable period defined by an approved retention policy | Expiry, restricted access, approved claims hold |
| F11 | External status display: dock, public alias, start time and status | Privacy approval; stale indicator |
| F12 | Operational events, dashboard and KPIs | Recalculate from fixtures |
| F13 | Offline buffering, idempotent sync, recovery and health alerts | Network/power interruption |
| F14 | Operator correction workflow, append-only audit and exception reporting | Role and audit tests |

**Non-functional:** local inference; measurable accuracy/latency/throughput, maintainability and total cost; industrial durability and secure credentials; role-based least privilege; authenticated communication, logs without sensitive fields, encryption and backups; documented failure handling, observability and reproducible installation. Quantitative targets TBD after baseline. Odoo writes limited to approved sandbox until explicitly authorized. Gate remains under independent safety control; no prototype is a safety-rated system.
