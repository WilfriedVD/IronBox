# Customer Order Journey

## Status

Feature analysis started 2026-12-03. This document captures confirmed decisions
and lists remaining questions before implementation begins.

## Confirmed Decisions

### Customer Identity

- A customer account is required.
- The customer's e-mail address is the identification method.
- Existing orders are retrieved through a secure link sent by e-mail.

### Item Declaration and Pricing

- Customers do not declare garment types or quantities before physical
  inspection.
- The price is confirmed after physical inspection and before processing
  starts.
- No fixed item acceptance rules are required for the initial launch.

### Location and Box Capacity

- Available capacity is represented as the number of free compartments.
- The system assigns a specific compartment when an order is started.
- A compartment is reserved only after customer confirmation.

### Access and Failure Handling

- A drop-off code is needed to open the compartment assigned by the system.
- A pickup code is issued when the order is ready.
- If a code or assigned box does not work, the customer can use a helpline or
  help button to report an incident.

### Order Lifecycle and Notifications

- Initial order statuses are: created, dropped off, in processing, ready,
  and collected.
- The customer is notified for successful receipt, readiness, delay, pickup
  readiness, and problems or exceptions.
- Notification channels are e-mail, app push, and SMS, with the customer's
  SMS preference configurable.
- A delay notification is sent when a new ready-time is confirmed.

### Payment

- Pay-as-you-go and a prepaid customer balance are both available at launch.
- Payment happens after inspection before processing, or after processing
  when the order is marked ready.
- In both cases, payment must be completed before the compartment and pickup
  code are disclosed.
- Bancontact is the launch payment method.

### Turnaround and Exceptional Cases

- A fixed standard turnaround term applies.
- Damage is handled through an insurance or complaints process.
- A missing order is handled as a complaint with location checks and customer
  updates.
- At launch, a completed order remains in the box for 5 days.
- It is then retained outside the box for another 30 days.
- After that retention period, the clothing is donated to a charity.
- During the 30-day retention period, the customer can request a new pickup
  in the application. This restarts the ready-for-pickup procedure and sends
  the compartment and access code again.

## Journey Scope

The initial journey covers:

1. Starting an order.
2. Selecting a location.
3. Reviewing available box capacity.
4. Placing the laundry in an assigned box.
5. Tracking the order.
6. Receiving notification when the order is ready.
7. Retrieving the order from the original drop-off location.

## Remaining Questions

- How and when are customers notified and authenticated during account setup?
- What tasks do employees and the administrator need to perform in the
  application?
- Which measurable targets define a successful launch?
