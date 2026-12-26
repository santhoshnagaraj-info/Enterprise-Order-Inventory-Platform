# Acceptance Criteria — Enterprise Order & Inventory Platform

## 1. Introduction

Acceptance criteria define the conditions that must be satisfied before a feature can be considered complete.

A feature should not be marked as finished simply because it works in a normal situation.

It must also behave correctly when users make mistakes, requests are repeated, the network fails, or external services become unavailable.

We will use Given, When, Then scenarios to describe expected behaviour.

# 2. Product Management

## AC-001 — Create Product

Given an authorized catalogue manager is logged in,

When they submit a product with valid information and a unique SKU,

Then the system should create the product successfully.

Additional conditions:

- Duplicate SKUs must be rejected.
- Negative prices must be rejected.
- Required fields must be validated.
- Unauthorized users must not create products.
- The created product must be retrievable through the API.

## AC-002 — Archive Product

Given a product exists and may already be referenced by historical orders,

When an authorized manager archives the product,

Then it must become unavailable for new purchases.

Additional conditions:

- Existing orders must remain accessible.
- Historical order-item information must not change.
- The archived product must not be added to new carts.

# 3. Inventory Management

## AC-010 — Calculate Available Stock

Given a warehouse has 100 units on hand,

And 20 units are reserved,

When the system calculates available inventory,

Then available stock must equal 80 units.

Formula:

Available = On-hand - Reserved

## AC-011 — Reserve Stock

Given a product has 5 available units,

When a customer attempts to reserve 3 units,

Then the reservation must succeed.

Additional conditions:

- Reserved quantity increases by 3.
- Available quantity decreases by 3.
- On-hand quantity does not decrease merely because of reservation.
- The reservation must be associated with the appropriate order or checkout.
- The operation must be transactionally safe.

## AC-012 — Prevent Overselling

Given only one unit remains available,

When two customers simultaneously attempt to reserve that unit,

Then no more than one reservation may succeed.

Additional conditions:

- Inventory must never become negative.
- The losing request must receive an appropriate out-of-stock response.
- A concurrency integration test must demonstrate this behaviour.

## AC-013 — Release Reservation

Given a reservation is active,

When a valid cancellation or expiry operation releases it,

Then the reserved quantity must decrease exactly once.

Additional conditions:

- Repeating the same release request must not release stock twice.
- A released reservation cannot be released again.
- Reservation history must be maintained.

## AC-014 — Stock Adjustment

Given a warehouse manager has stock adjustment permission,

When they submit a valid adjustment with a reason,

Then the system must record the stock change.

Additional conditions:

- Actor information must be stored.
- Timestamp must be stored.
- Adjustment reason must be stored.
- Unauthorized adjustments must be rejected.
- Invalid adjustments must not modify inventory.

# 4. Cart and Checkout

## AC-020 — Add Product to Cart

Given a product is active and available for purchase,

When a customer adds a valid quantity,

Then the product must be added to the cart.

Additional conditions:

- Quantity must be greater than zero.
- Archived products cannot be added.
- Invalid quantities must be rejected.
- Stock must be revalidated during checkout.

## AC-021 — Calculate Order Total

Given a customer has added products to the cart,

When checkout is submitted,

Then the backend must calculate the authoritative order total.

Additional conditions:

- The backend must not trust the frontend's total.
- Current applicable prices must be validated.
- Invalid quantities must be rejected.
- The agreed product name, SKU, and unit price must be saved in the order-item snapshot.

## AC-022 — Prevent Duplicate Checkout

Given a customer submits checkout with an idempotency key,

When the same request is submitted again using that key,

Then the system must return the original logical result without creating another order.

Additional conditions:

- The same key with a different request payload must be rejected.
- Idempotency must be scoped to the correct customer or operation.
- The behaviour must be covered by automated tests.

# 5. Order Management

## AC-030 — Validate Order Status

Given an order has a current status,

When a permitted transition is requested,

Then the system must update the order and record its status history.

Additional conditions:

- Invalid transitions must be rejected.
- Directly changing CREATED to DELIVERED must not be allowed.
- Actor or system process must be recorded.
- Timestamp must be recorded.
- Concurrent status changes must not silently overwrite each other.

## AC-031 — Customer Order Access

Given a customer is authenticated,

When they request an order,

Then they must only be able to access orders they are authorized to view.

Additional conditions:

- Changing the order ID must not expose another customer's order.
- Unauthorized requests must be rejected.
- Access checks must happen on the backend.

# 6. Payment Management

## AC-040 — Verify Payment

Given a customer completes a payment-provider flow,

When the backend receives a payment result,

Then the backend must verify the payment through a trusted server-side mechanism.

Additional conditions:

- A frontend success message alone must not mark payment as successful.
- Invalid webhook signatures must be rejected.
- Payment credentials must never be logged.
- The payment record must be associated with the correct order.

## AC-041 — Duplicate Webhook

Given a valid payment webhook has already been processed,

When the same webhook arrives again,

Then the system must not apply the payment effect twice.

Additional conditions:

- Provider event identifiers should have a uniqueness constraint where applicable.
- Duplicate events must be handled safely.
- The processing outcome must be observable.
- The provider must receive an appropriate acknowledgement when processing is safely complete.

## AC-042 — Payment Succeeds but Order Update Fails

Given the payment provider confirms payment,

And the application fails before updating the order,

When the webhook is retried or reconciliation is performed,

Then the system must safely identify and complete the missing order update.

Additional conditions:

- The customer must not be charged again because of an internal retry.
- Existing payment records must be checked.
- The order must not be confirmed multiple times.
- Unresolved inconsistencies must be visible to authorized staff.

# 7. Fulfilment and Shipping

## AC-050 — Pick and Pack

Given an order is eligible for fulfilment,

When authorized warehouse staff complete picking and packing,

Then the fulfilment records must reflect the completed operations.

Additional conditions:

- Ineligible orders must not be fulfilled.
- Staff permissions must be checked.
- Status changes must be recorded.
- Duplicate requests must not duplicate stock consumption.

## AC-051 — Dispatch Shipment

Given an order has completed packing,

When authorized staff dispatch it with a valid shipment reference,

Then the shipment must be recorded as dispatched.

Additional conditions:

- Duplicate dispatch requests must be handled safely.
- Tracking information must be associated with the correct shipment.
- Customers must be able to view permitted tracking information.

# 8. Audit and Reporting

## AC-060 — Record Sensitive Actions

Given a user performs a sensitive operation,

When the operation succeeds,

Then the system must record the action in the audit history.

The record should include:

- Actor.
- Action.
- Affected resource.
- Timestamp.
- Relevant context.

Additional conditions:

- Passwords and secrets must never be included.
- Sensitive payment information must not be exposed.
- Normal application users must not be able to modify audit records.

## AC-061 — Business Dashboard

Given a manager has reporting permission,

When they open the dashboard,

Then the system must display the agreed order and inventory summaries.

Additional conditions:

- Unauthorized users must not access restricted reports.
- Empty periods must be handled clearly.
- Calculation rules must be documented.
- Reporting queries must not unnecessarily interfere with critical order processing.

# 9. Critical Failure Scenarios

The following scenarios must be tested before considering the initial application complete.

### Inventory
- Two customers attempt to purchase the final unit.
- A reservation expires during payment processing.
- Stock adjustment is submitted twice.
- Warehouse transfer fails part-way through.

### Orders
- Checkout request is submitted multiple times.
- Database commit succeeds but HTTP response is lost.
- Customer cancels an order while fulfilment is beginning.
- Two support agents update the same order.

### Payments
- Payment succeeds but order confirmation fails.
- Duplicate webhook is received.
- Payment provider is temporarily unavailable.
- Refund succeeds externally but internal update fails.

### Fulfilment
- Product is missing during picking.
- Shipment creation fails.
- Duplicate dispatch request is received.
- Tracking updates arrive out of order.

### Security
- Customer accesses another customer's order.
- Warehouse staff attempts an administrator-only operation.
- Disabled user attempts to reuse an existing session.

For every failure scenario, define:

1. What the user sees.
2. What the backend does.
3. What happens to database records.
4. Whether the operation can be retried.
5. How duplicate processing is prevented.
6. How an administrator investigates the issue.

# 10. Definition of Done

A feature is complete only when:

- Required functionality is implemented.
- Backend validation is present.
- Authorization is enforced.
- Important edge cases are handled.
- Database changes preserve required consistency.
- Automated tests pass.
- Errors are understandable.
- Sensitive information is protected.
- Relevant documentation is updated.

---

**Final acceptance principle:** The application must demonstrate correct behaviour not only when everything works, but also when requests are repeated, services fail, users make mistakes, and multiple operations happen simultaneously.