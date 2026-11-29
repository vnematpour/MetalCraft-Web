# Decision Log

## 1. Purpose

This document records Product Owner decisions approved for the MetalCraft web edition during discovery.

A decision recorded here is authoritative within its stated scope. It does not resolve broader questions that are explicitly left open in `OPEN_QUESTIONS.md`.

## 2. Decision Records

### DEC-001 — Project order recurrence

- **Status:** Approved
- **Decision:** A project may receive a new order after its previous order reaches `CompletedAndShipped` or `Cancelled`.
- **Related questions:** OQ-001

### DEC-002 — Active project-order definition

- **Status:** Approved
- **Decision:** For project-owned orders, `InProduction`, `Paused`, and `ReadyForShipment` are active; `CompletedAndShipped` and `Cancelled` are inactive. Reopened orders become active again.
- **Related questions:** OQ-002, OQ-003

### DEC-003 — Project membership changes

- **Status:** Approved
- **Decision:** Customers may be added to or removed from a project after orders have been created, including while the project has an active order.
- **Decision:** Membership history must be retained. Ending and later restarting membership creates a new membership period.
- **Decision:** A customer may belong to multiple projects simultaneously.
- **Decision:** The same customer cannot have duplicate current membership in the same project.
- **Related questions:** OQ-004, OQ-005, OQ-006, OQ-046
- **Open boundary:** The exact behavior of a project with no current members remains unresolved. The historical customer snapshot/current-membership interpretation for existing project orders also remains unresolved under OQ-046.

### DEC-004 — Customer and project archival

- **Status:** Approved, with residual deletion question open
- **Decision:** Customers and projects support archival and reactivation while preserving their records, identifiers, and history.
- **Decision:** A customer currently belonging to an active project cannot be archived until that membership is resolved.
- **Decision:** A project may be archived only when it has no active orders. An archived project cannot receive new orders; its memberships and history remain, and it may be reactivated.
- **Decision:** Archiving a project does not archive its customers.
- **Decision:** A customer with orders, operational history, or historical project membership must not be physically deleted.
- **Decision:** A customer may be physically deleted only when it has no orders, operational history, historical membership, or unresolved dependencies.
- **Decision:** A project may be physically deleted only when it has no orders and no operational history; current memberships must be removed atomically with the project.
- **Related questions:** OQ-006, OQ-007
- **Open boundary:** Whether historical membership records alone prevent physical project deletion remains unresolved.

### DEC-005 — Customer and project identifiers

- **Status:** Approved
- **Decision:** Customer and project codes are generated automatically, unique, immutable, and never reused, including after archival or deletion.
- **Decision:** Customer and project names do not need to be unique.
- **Related questions:** OQ-007
- **Open boundary:** Exact code format and numbering sequence remain unresolved.

### DEC-006 — Project-owned orders

- **Status:** Approved
- **Decision:** A project-owned order belongs to the project as a whole. The requesting member customer is not recorded as the owner/requester of that order.
- **Decision:** Customers may have both direct customer-owned orders and project-owned orders.
- **Decision:** Customer-owned and project-owned orders follow the same approved lifecycle rules.
- **Decision:** The one-active-order constraint applies to project-owned orders only. No equivalent one-active-order-per-customer constraint has been approved.
- **Related questions:** OQ-001, OQ-002, OQ-003, OQ-045, OQ-046

### DEC-007 — Production start boundary

- **Status:** Approved
- **Decision:** Production starts when the first production operation is recorded as started.
- **Clarification:** Order creation and production planning alone do not count as production start.
- **Related questions:** OQ-009, OQ-010

### DEC-008 — Production pause and resume

- **Status:** Approved
- **Decision:** A production pause requires a reason.
- **Decision:** Every pause and resume event must be retained with its timestamp and responsible user.
- **Clarification:** A paused order remains active for the project-order constraint.
- **Related questions:** OQ-002, OQ-003, OQ-009, OQ-028

### DEC-009 — Order cancellation

- **Status:** Approved; context-dependent refund outcomes and document-specific effects deferred
- **Decision:** Normal cancellation is allowed only before the first production operation starts. A paused order remains normally cancellable if no operation has started. After production starts, cancellation requires the System Administrator or `Cancel Order After Production Start` permission. Cancellation reason, responsible/approving user, and history must be retained.
- **Related questions:** OQ-009, OQ-010, OQ-011
- **Open boundary:** Financial, material, inventory, cost-settlement, and post-settlement adjustment principles are approved in DEC-019. Exact commercial refund outcomes and document-specific effects remain context-dependent or deferred.

### DEC-010 — Reactivating a cancelled project order

- **Status:** Approved; complete transition matrix deferred
- **Decision:** A cancelled project-owned order may be reactivated only if the project has no other active order.
- **Related questions:** OQ-002, OQ-009, OQ-011
- **Open boundary:** Reopening a completed and shipped order is approved under DEC-018. The complete order status-transition matrix remains deferred.

### DEC-011 — Order completion authorization

- **Status:** Approved
- **Decision:** Completing an order requires the System Administrator role or a user with the dedicated completion permission.
- **Decision:** Completion is allowed only after all required production operations have completed.
- **Related questions:** OQ-009, OQ-026, OQ-027

### DEC-012 — Editing orders after production starts

- **Status:** Approved
- **Decision:** After production starts, non-operational order information may be edited subject to the user's permissions.
- **Decision:** Technical specifications may be changed only with a dedicated permission and only if the related production operation has not started.
- **Decision:** Technical changes must retain the previous value, new value, reason, timestamp, and responsible user.
- **Related questions:** OQ-009, OQ-027, OQ-028

### DEC-013 — Project-order creation authorization

- **Status:** Approved
- **Decision:** Creating a project-owned order requires the System Administrator role or a dedicated project-order creation permission.
- **Related questions:** OQ-026, OQ-027

### DEC-014 — Project-order visibility

- **Status:** Approved
- **Decision:** Project-owned orders are available to internal users who have the relevant permissions.
- **Decision:** Direct customer access and a customer portal are outside the currently approved scope.
- **Related questions:** OQ-026, OQ-027, OQ-029

### DEC-015 — Permission model

- **Status:** Approved, with catalogue open
- **Decision:** Fine-grained permissions are required. Create, edit, archive, and delete permissions may be granted independently.
- **Decision:** The System Administrator can grant granular permissions.
- **Related questions:** OQ-026, OQ-027
- **Open boundary:** The complete role catalogue and permission catalogue remain unresolved.

### DEC-016 — Traceability for selected business changes

- **Status:** Approved, with audit scope open
- **Decision:** Preserve traceability for project membership changes, production pause/resume events, technical order changes, customer/project changes requiring history, and project notes.
- **Decision:** Project notes are internal-only; access is permission-controlled and changes are traceable.
- **Related questions:** OQ-028
- **Open boundary:** The complete audit-trail scope, retention requirements, and event details remain unresolved.

### DEC-017 — Customer and project information changes

- **Status:** Approved
- **Decision:** Customer information may be edited. Changes affecting historical records must not silently rewrite historical information; relevant previous/new values, timestamp, and responsible user must be traceable.
- **Related questions:** OQ-027, OQ-028
- **Open boundary:** Exact customer/project fields and validation rules remain unresolved.

### DEC-018 — Order lifecycle status model and exceptional transitions

- **Status:** Approved; complete transition matrix deferred
- **Decision:** The status catalogue is `InProduction`, `Paused`,
  `ReadyForShipment`, `CompletedAndShipped`, and `Cancelled`.
- **Decision:** New orders receive `InProduction` on registration, but
  physical production start is still the first operation-start event.
- **Decision:** Production completion moves the order to
  `ReadyForShipment`; actual shipment is a separate event and requires
  `Shipment Registration`, after which status becomes
  `CompletedAndShipped`.
- **Decision:** Reopening a completed/shipped order requires
  `Reopen Completed Order`, a reason, and an explicitly selected valid
  destination status. Prior completion/shipment history is preserved.
- **Decision:** Reopening a cancelled order requires
  `Reopen Cancelled Order`, a reason, and a valid destination status.
  The project active-order constraint must be enforced.
- **Decision:** After production start, cancellation requires the
  System Administrator or `Cancel Order After Production Start`.
  A paused order may still be normally cancelled if no operation has
  started.
- **Decision:** Every status transition records previous/new status,
  timestamp, responsible user, and required reason. Arbitrary direct
  status changes are prohibited.
- **Related questions:** OQ-002, OQ-009, OQ-010, OQ-011

### DEC-019 — Cancellation financial, material, and cost consequences

- **Status:** Approved
- **Decision:** Cancellation does not automatically refund or forfeit
  payments. Payment, refund, and customer credit are distinct records;
  financial actions are authorized, reasoned, timestamped, and
  attributable. Payment history is immutable.
- **Decision:** Actual material consumption remains recorded. Unused
  recoverable materials and eligible semi-finished goods may be returned
  to inventory with quantity, condition, reason, time, and responsible
  user recorded.
- **Decision:** Non-reusable semi-finished goods are classified as
  `Scrap` or `Defective Semi-Finished Good`; approval requires the
  relevant dedicated permission or System Administrator.
- **Decision:** Actual costs remain itemized and preserved. Recoverable
  inventory value is separately identified. Final settlement requires
  `Cancelled Order Cost Settlement`; subsequent adjustments require
  `Post-Settlement Adjustment` and are separate immutable records.
- **Related questions:** OQ-010, OQ-017, OQ-025, OQ-028

### DEC-020 — Related orders after completion or cancellation

- **Status:** Approved; detailed approval policy deferred
- **Decision:** A completed order may be reopened or followed by an
  independent related order according to the circumstances.
- **Decision:** Current related-order types are `Repair`,
  `Modification`, and `Replacement`.
- **Decision:** A related order has its own ID, lifecycle, operations,
  costs, and history, and links to its original order.
- **Decision:** Creation requires `Create Related Order` or System
  Administrator authority. Cause, creator, timestamp, reason, cost
  bearer, costs, and approval decision are recorded.
- **Decision:** No related order enters production before required
  approvals. Customer-paid related orders require commercial/financial
  approval. Company-paid orders follow internal approval policies.
- **Decision:** If the original is project-owned, the related order
  belongs to the same project. A related order created for a cancelled
  original requires special technical/commercial justification and
  approval. Cancelling the original does not automatically cancel an
  in-progress related order.
- **Related questions:** OQ-008, OQ-011, OQ-026, OQ-027

### DEC-021 — Order-specific production routing and route history

- **Status:** Approved
- **Decision:** Every order may have its own route. Predefined templates
  may be selected and adapted, or an authorized user may create a
  custom route.
- **Decision:** Template changes apply to future orders by default.
  Updating an existing order route requires authorization and reason,
  and preserves prior route versions.
- **Decision:** After production starts, unstarted operations may be
  changed, removed from the active route, or reordered; started or
  completed operations cannot be changed or removed. New operations
  may be added to the remaining route.
- **Decision:** Additional operations require authorization, reason,
  route placement, and dependency definition.
- **Decision:** An unstarted operation no longer required is retained
  as `Skipped`, not erased. Skipping requires authorization and reason.
- **Decision:** A product may return to any previous operation for
  rework with authorization and reason; the repeated execution is new
  and previous execution history remains.
- **Related questions:** OQ-020, OQ-021, OQ-022, OQ-028

### DEC-022 — Production dependencies and operation execution

- **Status:** Approved
- **Decision:** Operations may have predecessor dependencies. All
  mandatory predecessors must be complete before an operation starts;
  independent operations may run in parallel.
- **Decision:** Pausing one operation does not automatically pause the
  order. Authorized users determine whether to pause an operation or
  the whole order. Whole-order pause changes order status to `Paused`.
- **Decision:** Operation start/pause/resume/completion events record
  timestamp, user, and workstation. Operation pauses require reasons.
- **Related questions:** OQ-020, OQ-021, OQ-022, OQ-024, OQ-028

### DEC-023 — Workstation authorization, operator assignment, and skills

- **Status:** Approved
- **Decision:** Operators may execute operations only at workstations
  for which they are authorized, subject to required qualifications.
- **Decision:** Operation assignment to one or more operators is
  optional. Unassigned work may be performed by any authorized
  workstation operator. Actual performers and assignment history are
  retained.
- **Decision:** Operator skills/qualifications and validity/expiry are
  tracked. Missing or expired required qualifications block work by
  default. A time-limited exception requires authority, reason, scope,
  validity, and approver.
- **Related questions:** OQ-022, OQ-026, OQ-027, OQ-028

### DEC-024 — Production reporting, material consumption, and time

- **Status:** Approved
- **Decision:** Multiple production reports may be recorded per
  operation, including input quantity, good output, scrap, and
  defective quantity. Each report records creator, time, and
  workstation. Corrections require permission and history.
- **Decision:** Quantity reconciliation follows operation-specific
  conversion/yield rules; universal equality is not assumed.
- **Decision:** Material consumption is recorded per operation; direct
  order-level consumption is allowed for non-operation-specific
  materials. Order totals derive from these records without
  double-counting. Excess consumption requires reason and, above a
  configured limit, approval.
- **Decision:** Operation time is derived from start/pause/resume/
  completion events. Multiple pause cycles and reasoned pauses are
  supported; corrections preserve original history.
- **Related questions:** OQ-023, OQ-025, OQ-028

### DEC-025 — Stop reasons, planned downtime, and workstation capacity

- **Status:** Approved
- **Decision:** A configurable stop-reason catalogue starts with
  `MachineBreakdown`, `MaterialShortage`, `LaborShortage`,
  `WaitingForPreviousOperation`, `QualityInspection`,
  `TechnicalIssue`, `UtilityFailure`, `PlannedDowntime`, and `Other`.
- **Decision:** Planned downtime stores expected start/end separately
  from actual start/end and preserves schedule changes.
- **Decision:** Workstation capacity considers shifts, working days,
  holidays, available operators, and planned downtime. Workstations
  may have different shift schedules and multiple simultaneous
  operators; actual staffing and schedule history are retained.
- **Related questions:** OQ-022, OQ-034, OQ-036, OQ-039

### DEC-026 — Quality inspection and disposition

- **Status:** Approved; detailed approval thresholds deferred
- **Decision:** Quality checks may occur at intermediate/final stages
  and through in-process sampling. Inspection criteria may be
  product-, order-, and stage-specific, selected/adapted from templates,
  and versioned so historical inspections retain the criteria used.
- **Decision:** Results include measured values, per-criterion
  pass/fail, notes, evidence, inspector, time, quantities, and overall
  result. Multiple attempts are allowed; prior results are not
  overwritten.
- **Decision:** Failed inspection disposition may be `Rework`, `Scrap`,
  or `Conditional Acceptance`; conditional acceptance requires special
  approval and recorded restrictions.
- **Decision:** Sampling plans determine methods and sample sizes.
  Authorized changes require reason and applicable approval. Samples
  link to batch/serial identifiers.
- **Decision:** Sampling failure may trigger batch/lot quarantine,
  100% inspection, or batch/lot rejection. Quarantined output cannot
  proceed to downstream operations or shipment until disposition.
- **Related questions:** OQ-021, OQ-022, OQ-023, OQ-025, OQ-028

### DEC-027 — Batch and serial traceability

- **Status:** Approved
- **Decision:** Both batch-number and serial-number traceability are
  supported, selected according to product requirements.
- **Decision:** Traceability connects outputs to orders, production
  operations, material consumption, and quality inspections, and
  supports forward and backward traceability.
- **Related questions:** OQ-023, OQ-025, OQ-028

## 3. Questions Still Open or Deferred

The following areas must not be treated as fully resolved by the
decisions above:

- OQ-006: Exact behavior when a project has no current member customers.
- OQ-007: Whether historical membership records alone prevent physical
  project deletion.
- OQ-008: Complete order types beyond the currently approved related
  order types, and any additional distinct workflows.
- OQ-009: Complete order status-transition matrix and detailed
  exceptional transition validation.
- OQ-011: Detailed approval policies for related orders and all
  reopening edge cases.
- OQ-012 to OQ-019 and OQ-047: Commercial pricing, tax, payment,
  allocation, numbering, and document financial rules.
- OQ-020 to OQ-025: Detailed production configuration, route-empty
  behavior, station/product fields, conversion/yield rules, and
  remaining materials/production-performance details.
- OQ-026 to OQ-030: Complete roles, permissions, audit retention,
  tenancy, and authentication.
- OQ-031 to OQ-036: Documents, attachments, reporting, notifications,
  backup, and operational ownership.
- OQ-037 to OQ-044 and OQ-048: Database, hosting, workload, migration,
  schema governance, browser support, integrations, deployment, and
  measurable service/recovery targets.
- OQ-045 and OQ-046: Empty-project order eligibility and historical
  member snapshot semantics.
- Exact field catalogues, validation rules, numbering formats, and
  detailed authorization thresholds not explicitly approved above.

## 4. Change Control
