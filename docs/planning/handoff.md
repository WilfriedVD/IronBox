# Project Handoff

**Last updated:** 2026-12-02

## Current status

- The initial project folder structure has been created.
- The product vision was drafted in `docs/analyses/product-vision.md` and the
  user confirmed that it is accurate.
- Feature analysis and implementation have not started.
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
  capacity. Reservations are not planned initially.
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
- An item-and-price list will be used; its contents and acceptance rules are
  undecided.
- Pay-as-you-go and prepaid customer balance are both possibilities. The
  payment flow and launch choice are undecided.
- Government subsidies are intended to support employing specific workers in
  the ironing atelier, not to subsidize customer payments.
- Desired success signals include repeat customers, healthy use of box and
  ironing capacity, service quality and reliability, and smooth operations.
  No measurable targets have been chosen.

## Next step

Start the first feature analysis: the **customer order journey**, from starting
an order through dropping off, tracking, and collecting it. Capture the agreed
workflow and identify launch-critical decisions before moving on to employee
and administrator workflows.

## Questions still to resolve

- Does a customer need an account, and how do they identify themselves and
  retrieve an order?
- Does the customer declare garment types and quantities before drop-off? When
  is the price confirmed?
- What does available box capacity mean, and how is a specific compartment
  assigned?
- When are access codes issued, and what happens if a code or assigned box
  does not work?
- Which order statuses and customer notifications are needed?
- When does payment happen, and which payment methods are required at launch?
- What turnaround and pickup window should customers expect?
- How should the service handle delayed, damaged, missing, or uncollected
  orders?
- What tasks do employees and the administrator need to perform in the
  application?
- Which capabilities are essential for the first release, and what measurable
  targets define a successful launch?

An earlier questionnaire about these details was cancelled before answers were
provided. Do not treat any of these questions as decided; resume by asking them
in manageable steps.
