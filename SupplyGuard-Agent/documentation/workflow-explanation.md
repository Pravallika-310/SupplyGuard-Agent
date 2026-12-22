# Workflow Explanation

## 1. Shipment monitoring
1. `Manual Test` starts the run.
2. `Read Test Shipments` loads all rows.
3. `Detect Delays` validates dates and calculates delay days. With a revised ETA, delay = revised minus original. Without one, delay = test date minus original. Delivered shipments are ignored.
4. New invalid dates are logged and marked `invalid_date`.
5. Delayed shipments are processed one at a time: marked `investigating`, logged, then sent to the investigation workflow.
6. On failure the shipment is marked `retry`. On the third failed attempt it is marked `needs_review`.

## 2. Disruption investigation
- Shortage = daily demand x delay days - current stock (never below 0).
- Risk is HIGH if there is a shortage, MEDIUM if the delay is 7 days or more, otherwise LOW.
- The result is logged, the shipment is marked `investigated`, and the follow-up workflow is called.

## 3. Supplier follow-up
Drafts a message, saves it with status `SIMULATED` and logs it. No email is sent.
