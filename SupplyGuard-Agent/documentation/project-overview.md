# Project Overview

## Problem
Checking shipments and following up with suppliers by hand is slow, so delays and inventory shortages can be noticed late.

## Aim
Detect shipment delays, assess inventory risk and prepare supplier follow-ups using workflow automation.

## Tools
n8n, n8n Data Tables, JavaScript (Code nodes), CSV.

## Data tables
| Table | Stores |
|---|---|
| `sc_test_shipments` | Shipment dates, status, attempts and stock figures |
| `sc_test_audit_log` | Delays, invalid dates, failures and follow-ups |
| `sc_test_supplier_messages` | Simulated supplier messages |

## Future scope
- AI/LLM-based investigation and risk prediction
- Live shipment tracking APIs
- Real email notifications and supplier response tracking
