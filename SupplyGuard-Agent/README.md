# SupplyGuard Agent

A supply chain disruption detection and supplier follow-up system built with n8n. It finds delayed shipments, estimates inventory risk and prepares follow-up messages in **simulation mode** (no real emails are sent).

![n8n workflow](screenshots/n8n-workflow.png)

## Features
- Detects delayed shipments and invalid ETA dates
- Estimates inventory shortage and risk level with fixed rules
- Saves simulated supplier messages
- Records events in an audit log
- Retries a failed investigation on a later run, then flags it for human review

## Workflows
| File | Purpose |
|---|---|
| `workflows/shipment-monitoring.json` | Reads shipments, detects delays, starts investigations |
| `workflows/disruption-investigation.json` | Estimates shortage and risk |
| `workflows/supplier-follow-up.json` | Drafts and saves a simulated message |

## Setup
You need an n8n version that supports Data Tables.

1. Create a data table `sc_test_shipments` by importing `sample-data/sample-shipments.csv`. Keep every column as text, except `investigation_attempts`, `current_stock` and `daily_demand`, which are numbers.
2. Create `sc_test_audit_log` with text columns: `shipment_id`, `event_type`, `actor`, `recipient`, `status`, `details`, `event_timestamp`.
3. Create `sc_test_supplier_messages` with text columns: `shipment_id`, `recipient`, `message`, `status`, `created_at`.
4. Import the three workflow files. In each Data Table node, check that the correct table is selected.
5. In **Disruption Investigation**, open `Start Supplier Follow-up` and select the follow-up workflow.
6. In **Shipment Monitoring**, open `Start Investigation` and select the investigation workflow.
7. Publish the two sub-workflows if your n8n version asks for it, then run **Shipment Monitoring** with `Manual Test`.

## Expected result with the sample data
As of the test date 2026-10-29: SHP-1001 (8 days) and SHP-1003 (9 days) are delayed, and SHP-1004 has an invalid date. To use today's date, set `AS_OF_DATE` to `''` in the `Detect Delays` node.

## Screenshots
| Shipment monitoring output | Execution results |
|---|---|
| ![Monitoring](screenshots/shipment-monitoring.png) | ![Results](screenshots/execution-results.png) |

## Limitations
- Test workflows and sample data only
- Investigation uses fixed rules; no LLM node is included in these files
- No live shipment tracking and no real email sending

## Author
Kanagala Pravallika, B.Tech CSE, KKR & KSR Institute of Technology and Sciences

## License
MIT. See [LICENSE](LICENSE).
