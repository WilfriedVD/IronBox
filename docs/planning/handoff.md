# Project Handoff

**Last updated:** 2026-12-03

## Current status

- The initial project folder structure has been created.
- The product vision was drafted in `docs/analyses/product-vision.md` and the
  user confirmed that it is accurate.
- First feature analysis has started: the **customer order journey**.
- Customer journey decisions have been confirmed:
  - A customer account is required.
  - E-mail is the identification method.
  - Existing orders are retrieved through secure e-mail links.
- The analysis was paused before employee and administrator workflow analysis.
- `git diff --check` passed after the product vision was drafted. No application
  tests or builds have been run.

## Product summary

IronBox is an online service for arranging ironing drop-off and collection
through boxes at convenient locations in Belgium. The initial customer focus is
paying customers, particularly busy families and young couples with children.
Convenient drop-off and collection hours are the primary value proposition.

## Confirmed direction

- Launch with ironing only; other services may be considered later.
- Customers choose a location based on their location and available box
  capacity.
- Available capacity means the number of free compartments.
- The system assigns a compartment when an order is started.
- A compartment is reserved only after customer confirmation.
- Location hours vary: some locations may be open 24/7, while others follow the
  host location's opening hours. Hours need to be configurable per location.
- An order is returned to the same location where it was dropped off.
- The application should support customer identification, location selection,
  access instructions/codes, order tracking, customer balances, box capacity,
  and notifications.
- Customers should be told when an order is ready, including its pickup
  location, box number, and access information. The system should notify them
  about delays.
- The company's own employees collect orders and transport them to an external
  ironing service, then return completed orders to the original location.
- The service should provide good-quality ironing and reliable, timely service.
- Customers do not declare garment types or quantities before physical
  inspection.
- The price is confirmed after inspection and before processing.
- No fixed item acceptance rules are required for the initial launch.
- Pay-as-you-go and a prepaid customer balance are both available at launch.
- Payment can occur after inspection before processing, or after processing
  before pickup details are disclosed.
- Bancontact is the launch payment method.
- Government subsidies are intended to support employing specific workers in
  the ironing atelier, not to subsidize customer payments.
- Desired success signals include repeat customers, healthy use of box and
  ironing capacity, service quality and reliability, and smooth operations.
  No measurable targets have been chosen.

## Next step

Resume at employee and administrator workflow analysis. The customer order
journey analysis is recorded in
`docs/analyses/features/customer-order-journey.md`.

Recommended first workflow:

- Employee collection and transport: order collection, external ironing
  handoff, status updates, external partner coordination, return, and
  ready-for-pickup handling.

## Questions still to resolve

- How and when are customers notified and authenticated during account setup?
- What tasks do employees and the administrator need to perform in the
  application?
- Which capabilities are essential for the first release, and what measurable
  targets define a successful launch?
