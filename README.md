# SupplyGuard Agent
### An AI-Powered Supply Chain Disruption Detection and Supplier Follow-up System

## Project Overview

SupplyGuard Agent is an AI-powered supply chain operations assistant designed to monitor shipments, identify delivery delays, investigate potential disruptions, assess inventory risks, and support supplier follow-up through workflow automation.

The project uses **n8n** to connect shipment monitoring, disruption investigation, audit logging, and simulated supplier communication into a modular automated workflow.

It aims to reduce manual shipment monitoring efforts, improve visibility into supply chain disruptions, and support timely operational decisions.

## Problem Statement

Manual shipment monitoring and supplier follow-up can lead to delays in identifying shipment disruptions, assessing inventory shortages, and responding to supply chain risks.

Supply chain teams need an automated system that can identify delayed shipments, investigate possible causes, record important events, and support supplier communication.

## Proposed Solution

SupplyGuard Agent provides an automated workflow that:

- Reads shipment information from data tables.
- Identifies delayed shipments using predefined conditions.
- Initiates disruption investigation workflows.
- Tracks workflow activities through audit logging.
- Handles invalid shipment dates and investigation failures.
- Supports retry tracking and human-review flags.
- Prepares supplier follow-up messages in simulation mode.

## Key Features

### 1. Automated Shipment Monitoring
Reads shipment records from the `sc_test_shipments` data table and identifies shipments that meet predefined delay conditions.

### 2. AI-Powered Disruption Investigation
Connects shipment monitoring with a separate investigation workflow to support the analysis of potential supply chain disruptions.

### 3. Inventory Risk Assessment
Designed to support the assessment of potential inventory shortages caused by shipment delays.

### 4. Supplier Follow-up Automation
Prepares supplier follow-up messages through an automated workflow. Communication is tested using simulation mode without sending actual emails.

### 5. Audit Logging
Records important workflow events, including shipment delays, invalid dates, and investigation failures.

### 6. Error Handling
Includes handling for invalid shipment dates, failed investigations, retry tracking, and human-review flags.

### 7. Modular Workflow Design
Separates shipment monitoring, disruption investigation, and supplier follow-up into individual workflows.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| AI / LLM Integration | Disruption investigation support |
| Data Tables | Shipment and audit data storage |
| CSV | Sample shipment data |
| Email Workflow Simulation | Supplier follow-up testing |

## System Architecture

```text
         Shipment Data
               |
               v
       Shipment Monitoring
               |
               v
        Delay Detection
               |
               v
     Disruption Investigation
               |
               v
       Inventory Risk Review
               |
               v
       Supplier Follow-up
               |
               v
      Simulated Communication
               |
               v
          Audit Logging
```

## Data Tables

| Data Table | Purpose |
|---|---|
| sc_test_shipments | Stores shipment details, delivery dates, status, and investigation fields. |
| sc_test_audit_log | Records delays, investigation failures, and workflow events. |
| sc_test_supplier_messages | Intended for simulated supplier-message records; not directly referenced in the documented monitoring workflow. |

## Workflow Execution

The shipment-monitoring workflow can be initiated using the Manual Test trigger in n8n.

Execution process:

1. Read shipment records from `sc_test_shipments`.
2. Validate shipment dates.
3. Identify delayed shipments based on predefined conditions.
4. Update relevant shipment information.
5. Record workflow events in `sc_test_audit_log`.
6. Trigger the disruption-investigation workflow.
7. Use simulation mode for supplier follow-up testing.
8. Review execution results and audit records.

## Error Handling

The system includes provisions for:

- Invalid shipment dates.
- Failed disruption investigations.
- Retry tracking.
- Human-review flags.
- Workflow execution troubleshooting.

## Project Limitations

- Uses sample shipment data and test workflows.
- Real-time shipment tracking APIs are not yet integrated.
- Actual supplier email communication is not yet verified.
- Production readiness requires further validation.
- AI investigation results and inventory-risk calculations require validation against real operational data.

## Future Enhancements

- Integrate real-time shipment tracking APIs.
- Implement AI-based supply chain risk prediction.
- Introduce automated supplier notifications.
- Track supplier responses.
- Integrate inventory management systems.
- Add dashboards for shipment and disruption analytics.

## Learning Outcomes

- Workflow automation using n8n.
- AI/LLM integration concepts.
- Automated shipment monitoring.
- Supply chain disruption investigation.
- Data table management.
- Audit logging and error handling.
- Simulated email workflow automation.

## Author

**Kanagala Pravallika**

B.Tech – Computer Science and Engineering

GitHub: [Pravallika-310](https://github.com/Pravallika-310)

LinkedIn: [Pravallika Kanagala](https://www.linkedin.com/in/pravallika-kanagala/)

---

*SupplyGuard Agent demonstrates the application of AI-assisted workflows and automation concepts to supply chain disruption management. The current implementation focuses on test workflows and simulated supplier communication.*
