# KPI dictionary (proposed)
Use UTC timestamps, site timezone for reports, defined shifts and explicit missing-data counters. Report denominators and stratify by dock, loading mode and pack weight. Avoid employee ranking without approved purpose.
| KPI | Definition |
|---|---|
| Loading duration | end_loading − start_loading; report median/p90, distinguish pauses |
| Waiting time | start_loading − arrival; unavailable until arrival captured |
| Turnaround | departure − arrival; missing arrivals excluded and counted |
| Bags/min | net verified bags / active loading minutes |
| Tonnes/hour | sum verified bags × SKU package kg / 1000 / active hours; theoretical packaged mass, not scale reading |
| Exact shipment rate | independently confirmed correct shipments / independently checked shipments |
| Discrepancy rate | shipments with ≥1 discrepancy / assessed shipments |
| False clearance | incorrect shipments marked clear / independently verified incorrect shipments |
| False hold | correct shipments marked blocked / independently verified correct shipments |
| Unknown rate | unresolved observations / relevant observations |
| Dock utilization | occupied time / scheduled available time, defined shifts |
| Claims | count and rate by shipped cohort; resolution time and evidence availability |
| Overrides | manual releases / release decisions; record reasons |
| System availability | healthy monitoring time / scheduled monitoring time |
| Evidence completeness | cases with retrievable required evidence / cases requiring evidence |

Never report estimated gains as measured results. Baseline and target TBD. For zero denominators report N/A. Exclude duplicates, track cancelled sessions, version metric definitions, reconcile clocks and report unknowns.
