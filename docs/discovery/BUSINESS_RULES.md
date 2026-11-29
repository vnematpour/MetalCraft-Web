# Business Rules

## 1. Purpose and Status

This document records business rules explicitly confirmed by the Product
Owner for the MetalCraft web edition. Legacy implementation details are
evidence only and do not automatically become target requirements.

Only rules marked **Confirmed** are binding requirements. These rules
describe business behavior; implementation details such as database
technology, table design, and application architecture remain separate
decisions.

## 2. Order Ownership and Project Membership

### BR-001 --- Customer-Owned Orders

A customer may own an order directly.

**Status:** Confirmed

### BR-002 --- Project Membership

A project may contain multiple customers. A customer may belong to zero,
one, or multiple projects at the same time.

**Status:** Confirmed

### BR-003 --- Project-Owned Orders

An order may be owned by a project.

**Status:** Confirmed

### BR-004 --- Project Order Ownership

A project-owned order belongs to the project as a whole, not to an
individual member customer. The system does not need to record which
member customer requested a project order.

**Status:** Confirmed

### BR-005 --- Exclusive Order Ownership

Every order must have exactly one owner:

- One customer, or
- One project.

An order cannot belong to both a customer and a project, and cannot have
no owner.

**Status:** Confirmed

### BR-006 --- Customer and Project Order Types

A customer who is a member of a project may have both:

- Orders owned directly by that customer.
- Orders owned by the project.

The ownership of a project order remains with the project.

**Status:** Confirmed

## 3. Project Order Lifecycle

### BR-007 --- One Active Project Order

A project may have no more than one active project-owned order at a time.

The approved status catalogue is `InProduction`, `Paused`,
`ReadyForShipment`, `CompletedAndShipped`, and `Cancelled`.
`InProduction`, `Paused`, and `ReadyForShipment` are active.
`CompletedAndShipped` and `Cancelled` are not active.

A reopened order becomes active again. This constraint applies only to
project-owned orders; customer-owned orders have no equivalent
one-active-order limit.

**Status:** Confirmed

### BR-008 --- New Order After Completion

A new order may be created for a project after its previous order
reaches `CompletedAndShipped` or `Cancelled`.

A project may therefore have multiple completed/shipped and cancelled historical orders.

**Status:** Confirmed

### BR-009 --- Reactivating a Cancelled Project Order

A cancelled project order may be reactivated only when the project has
no other active order. Reactivation makes the order active again and
subjects it to BR-007.

**Status:** Confirmed

### BR-010 --- Cancellation Before Production

An order may be cancelled through the normal cancellation workflow only
before the first production operation has started.

Once the first production operation has started, normal cancellation is
not permitted.

**Status:** Confirmed

### BR-011 --- Meaning of Production Started

An order is considered to have entered production when the first
production operation is recorded as started.

Creating the order or planning/scheduling its production does not, by
itself, mean production has started.

**Status:** Confirmed

### BR-012 --- Pausing and Resuming Production

Production may be paused and later resumed. A paused order remains
active; pausing does not mean cancellation or completion.

Both pausing and resuming production require the System Administrator or
a user who has been granted the relevant permission.

**Status:** Confirmed

### BR-013 --- Mandatory Pause Reason and History

A reason is required whenever production is paused.

The system must retain the history of every pause and resume event,
including:

- Pause reason.
- Pause date and time.
- User who recorded the pause.
- Resume date and time.
- User who resumed production.

Multiple pause/resume cycles must be retained; a later cycle must not
overwrite an earlier one.

**Status:** Confirmed

### BR-014 --- Completing an Order

Only the System Administrator or a user with the specific completion
permission may complete production and move the order to
`ReadyForShipment`, provided all required production operations have
completed. Actual shipment is a separate event.

**Status:** Confirmed

### BR-015 --- Order Lifecycle Rules Apply to Both Ownership Types

The confirmed lifecycle rules for cancellation, production pause/resume,
completion, and controlled changes apply to both customer-owned orders
and project-owned orders.

The one-active-order limit in BR-007 is specifically a project-level
rule. No equivalent one-active-order limit has been approved for
customer-owned orders.

**Status:** Confirmed

## 4. Order Changes and Traceability

### BR-016 --- Non-Operational Order Information

After production has started, non-operational information such as
descriptions may still be edited, subject to the applicable user
permissions.

**Status:** Confirmed

### BR-017 --- Technical Changes After Production Starts

After production has started, technical order specifications may be
changed only by a user with the special permission for that change, and
only if the production operation related to the affected specification
has not yet started.

A technical specification associated with an operation that has already
started cannot be changed through the normal order-editing workflow.

**Status:** Confirmed

### BR-018 --- Technical Change History

Every permitted technical specification change must retain:

- Previous value.
- New value.
- Reason for the change.
- Date and time.
- User who made the change.

**Status:** Confirmed

## 5. Project Order Permissions and Visibility

### BR-019 --- Creating Project Orders

Only the System Administrator and users granted the specific
project-order creation permission may create project-owned orders.

**Status:** Confirmed

### BR-020 --- Project Order Visibility

Project orders are visible only to internal system users who have the
relevant permissions. Project-member customers do not receive direct
access by default.

A customer portal and external customer access are outside the currently
approved scope.

**Status:** Confirmed

## 6. Customer Lifecycle

### BR-021 --- Customer Membership

A customer may belong to multiple projects simultaneously. The same
customer may be a member of a given project only once at a time.

**Status:** Confirmed

### BR-022 --- Rejoining a Project

A customer whose membership has ended may be added to the same project
again. The new membership is a new historical membership period; the
previous membership history must be retained.

**Status:** Confirmed

### BR-023 --- Membership Changes During Active Project Orders

Customers may be added to or removed from a project even while that
project has an active order. Membership changes must be recorded in
project history.

Removing a customer from a project must not delete or alter the
project's historical orders.

**Status:** Confirmed

### BR-024 --- Membership Transfer

A transfer from one project to another ends the membership in the source
project and creates a new membership in the destination project. The
previous membership history is retained.

A transfer is not mandatory: a customer may remain a member of both
projects if that is the intended business relationship.

**Status:** Confirmed

### BR-025 --- Customer Archiving

A customer with orders or operational history cannot be physically
deleted; the customer must be archived instead.

A customer with historical project membership cannot be physically
deleted, even if the customer has no orders.

A customer who is currently a member of an active project cannot be
archived until that project membership has been resolved.

An archived customer cannot be selected for new orders unless
reactivated.

**Status:** Confirmed

### BR-026 --- Customer Reactivation

An archived customer may be reactivated using the same record and the
same permanent customer code. Historical orders, memberships, and change
history remain intact.

**Status:** Confirmed

### BR-027 --- Physical Customer Deletion

A customer may be physically deleted only if the customer has no orders,
no operational history, no historical project membership, and no
unresolved dependencies.

**Status:** Confirmed

### BR-028 --- Customer Information Changes

Customer information may be edited. Changes to information used by
historical records must not silently rewrite or corrupt those historical
records.

Changes requiring traceability must retain the previous value, new
value, date/time, and responsible user.

**Status:** Confirmed

## 7. Project Lifecycle

### BR-029 --- Project Archiving

A project may be archived only when it has no active orders.

Archiving preserves the project's orders, customer membership history,
and other historical records. An archived project cannot receive new
orders.

**Status:** Confirmed

### BR-030 --- Project Reactivation

An archived project may be reactivated using the same record and
permanent project code. Its previous members and history remain
associated with it. New orders may be created after reactivation,
subject to the project-order lifecycle rules.

**Status:** Confirmed

### BR-031 --- Project Archiving Does Not Archive Customers

Archiving a project does not archive its member customers. Project
membership records are retained. When the project is reactivated, its
previous membership relationships remain in place.

**Status:** Confirmed

### BR-032 --- Physical Project Deletion

A project may be physically deleted only if it has no orders and no
operational history.

If the project has active membership rows but no order or operational
history, deletion of the project and those dependent active membership
rows must occur atomically: either all changes succeed or none do.

**Status:** Confirmed

## 8. Customer and Project Identifiers

### BR-033 --- Permanent Unique Codes

Every customer and every project receives a unique code generated
automatically by the system.

Customer codes and project codes are separate identifier
sequences/domains. Codes are permanent, cannot be changed by any user
(including the System Administrator), and must never be reused after
deletion or archiving.

**Status:** Confirmed

### BR-034 --- Non-Unique Display Names

Customer names and project names do not need to be unique. The permanent
code is the unique business identifier.

**Status:** Confirmed

## 9. Project Notes

### BR-035 --- Internal Project Notes

A project may have internal notes and descriptions for operational
context, agreements, and execution details.

These notes are for internal users only. Access to view and manage them
is permission-controlled. Changes to notes must be traceable.

**Status:** Confirmed

## 10. Rule Enforcement Expectations

For each confirmed rule, the implementation design must identify:

- Domain-level validation.
- Application/use-case validation.
- Database constraints or transaction/concurrency protections where appropriate.
- User-facing validation behavior.
- Automated tests covering valid and invalid cases.

In particular:

- BR-005 must be protected at the persistence boundary, not only in the UI.
- BR-007 must be protected against concurrent project-order creation and reactivation.
- Membership uniqueness must be protected against duplicate membership creation.
- Atomic project deletion must be implemented as one transaction.
- Permanent codes must be protected against modification and reuse.
- Permission checks must be enforced server-side.

## 11. Still Open

The rules above do not settle:

- The complete allowed status-transition matrix and exceptional transition workflows.
- Detailed commercial refund rules and document consequences of cancellation.
- Detailed validation rules for reopening and the complete transition matrix.
- The exact definition and scope of every technical specification and its related production operation.
- The full customer/project field catalogue and validation requirements.
- The exact code format and numbering sequence.
- Whether historical membership records alone prevent physical deletion of a project.
- Complete role definitions and the full permission catalogue.

These matters remain in `OPEN_QUESTIONS.md` until explicitly decided.


## 12. Order Lifecycle, Cancellation, and Related Orders

### BR-036 --- Approved Order Status Catalogue

The web edition uses the following order statuses:

- `InProduction`
- `Paused`
- `ReadyForShipment`
- `CompletedAndShipped`
- `Cancelled`

`CompletedAndShipped` is one combined final status. Production completion
and actual shipment are nevertheless separate business events.

**Status:** Confirmed

### BR-037 --- Registration Status and Physical Production Start

A newly registered order receives `InProduction` status immediately.
This status does not mean that a production operation has physically
started. The production-start boundary remains the first operation
recorded as started.

**Status:** Confirmed

### BR-038 --- Ready for Shipment and Shipment Registration

When all required production operations are complete, an authorized
user may complete production and move the order to `ReadyForShipment`.
The actual shipment is recorded separately. Shipment registration
requires the `Shipment Registration` permission; the System
Administrator has this permission by default. Successful shipment
registration changes the order status to `CompletedAndShipped`.

**Status:** Confirmed

### BR-039 --- Reopening a Completed and Shipped Order

A completed and shipped order may be reopened only by the System
Administrator or a user with the `Reopen Completed Order` permission.
The user must provide a reason and select a valid destination status
consistent with the actual work required, such as `InProduction` for
rework or `ReadyForShipment` for reshipment. Previous completion and
shipment history must remain intact.

**Status:** Confirmed

### BR-040 --- Cancellation After Production Starts

After the first production operation has started, cancellation requires
the System Administrator or the dedicated `Cancel Order After
Production Start` permission. A cancellation reason, responsible user,
and approving user (where approval is distinct) must be recorded.
Production, financial, material, and document history must be preserved.

**Status:** Confirmed

### BR-041 --- Cancellation While Paused Before Production Start

An order in `Paused` status may still be normally cancelled if no
production operation has started. Pausing alone does not remove normal
cancellation eligibility.

**Status:** Confirmed

### BR-042 --- Reopening a Cancelled Order

A cancelled order may be reopened only by the System Administrator or a
user with the `Reopen Cancelled Order` permission. A reason and valid
destination status are required. Previous cancellation history must be
preserved. Reopening a project-owned order is subject to the
one-active-order-per-project constraint.

**Status:** Confirmed

### BR-043 --- Order Status History and Controlled Transitions

Every status transition must retain the previous status, new status,
timestamp, responsible user, and a reason when required by the
transition. Arbitrary direct status changes are not allowed; transitions
must use explicitly permitted workflows and permissions.

The exact complete transition matrix remains deferred to architecture
and workflow design.

**Status:** Confirmed principle; detailed matrix deferred

### BR-044 --- Cancellation Does Not Automatically Refund or Forfeit Payment

Cancellation does not automatically trigger a refund or forfeiture.
The financial outcome depends on the circumstances and commercial
agreement. Payment, refund, and customer-credit records are distinct.
Financial actions require authorization and must retain reason,
timestamp, and responsible user. Existing payment history must not be
deleted or rewritten.

**Status:** Confirmed

### BR-045 --- Material Consumption and Returns on Cancellation

Actual material consumption remains recorded and is not automatically
reversed. Unused, recoverable, or reusable materials and eligible
semi-finished goods may be returned to inventory according to physical
condition. A return records material/item, quantity, condition, reason,
timestamp, and responsible user.

**Status:** Confirmed

### BR-046 --- Scrap and Defective Semi-Finished Goods

Non-reusable semi-finished goods must be classified following technical
or quality assessment as `Scrap` or `Defective Semi-Finished Good`.
These categories remain distinguishable in reporting and costing.
Material-return approval and scrap/defective classification require
the System Administrator or users with their respective dedicated
permissions.

**Status:** Confirmed

### BR-047 --- Cancellation Cost Settlement

Actual costs incurred are preserved and itemized, including materials,
labor, production operations, and overhead/ancillary costs. Recoverable
inventory value is identified separately and only genuinely recoverable
items may be adjusted. Original costs and adjustment history must not
be overwritten. Final cancellation cost settlement requires the System
Administrator or `Cancelled Order Cost Settlement` permission.

**Status:** Confirmed

### BR-048 --- Post-Settlement Adjustments

Post-settlement adjustments are separate records and require the
`Post-Settlement Adjustment` permission. Each adjustment records amount,
reason, timestamp, creator, and approver. The original settlement remains
unchanged.

**Status:** Confirmed

### BR-049 --- Related Orders

A completed order may be followed by a new related order or reopened,
depending on the circumstances. Current related-order types are
`Repair`, `Modification`, and `Replacement`. A related order is an
independent order with its own identifier, lifecycle, operations, costs,
and history, linked to the original order.

**Status:** Confirmed

### BR-050 --- Related Order Authorization and Approval

Creating a related order requires the System Administrator or
`Create Related Order` permission. The record must identify the creator,
creation time, reason, and original order. Required approval depends on
type, cause, and cost responsibility. Customer-paid related orders
require commercial/financial approval before production; company-paid
orders follow internal approval policies. No related order may enter
production before its required approvals are complete.

**Status:** Confirmed principle; detailed approval policy deferred

### BR-051 --- Related Order Cost Responsibility

The cost bearer (customer or company) is determined by the cause and
commercial decision. Related-order costs are recorded separately and
must not be transferred to or overwrite the original order's costs.
Cause, cost bearer, costs, and approver are recorded.

**Status:** Confirmed

### BR-052 --- Related Orders for Project-Owned Orders

If the original order is project-owned, its related order must belong to
the same project. The related order retains its own identity, costs,
operations, and history.

**Status:** Confirmed

### BR-053 --- Related Orders for Cancelled Orders

A related order may be created for a cancelled original order only after
technical/commercial justification and special approval. The original
cancellation history remains unchanged. The related record must capture
the cancellation reason and actual product condition.

**Status:** Confirmed

### BR-054 --- Independent Related-Order Lifecycle

Cancelling an original order does not automatically cancel an in-
progress related order. The related order continues independently and
its relationship and history are preserved.

**Status:** Confirmed

## 13. Production Routing and Execution

### BR-055 --- Order-Specific Production Routing

Each order may have its own production route tailored to its product
and requirements. Predefined production templates may be selected when
creating an order. An authorized user may adapt a selected template or
define a custom route.

**Status:** Confirmed

### BR-056 --- Production Template Versioning

Changes to a production template apply by default to future orders.
An authorized user may update the route of an existing order with a
reason. The previous route version and change history must be retained.

**Status:** Confirmed

### BR-057 --- Editing an Existing Route After Production Starts

After production starts, unstarted operations may be changed, removed
from the active route, or reordered; started or completed operations
must not be changed or removed. New operations may be added to the
remaining route. Each change records reason, timestamp, and user.
Actual operation and cost history must be preserved.

**Status:** Confirmed

### BR-058 --- Additional Production Operations

An operation outside the original route may be added to the same
order's route only by an authorized user, with a reason. Its position
and dependencies must be defined. The previous route and its history
remain available.

**Status:** Confirmed

### BR-059 --- Skipping an Unstarted Operation

An operation that has not started is not physically deleted from the
production history when no longer required. It is recorded as `Skipped`
through an authorized action with a reason, timestamp, and responsible
user. Dependencies of downstream operations must be re-evaluated.
Started or completed operations cannot be skipped.

**Status:** Confirmed

### BR-060 --- Returning to a Previous Operation

A product may be returned to any previous operation when rework is
required, subject to dedicated authorization and a recorded reason.
The repeated operation is a new execution; previous executions,
quantities, and costs remain intact. The affected quantity, requester,
approver, and timestamp are recorded. Downstream dependencies and
quality requirements must be re-evaluated.

**Status:** Confirmed

### BR-061 --- Production Operation Dependencies

Production operations may have predecessor/dependency relationships.
An operation may start only after all mandatory predecessors are
complete. Independent operations may run in parallel. Dependency
changes are permission-controlled and traceable.

**Status:** Confirmed

### BR-062 --- Operation Stop and Order Pause

Stopping or pausing one operation does not automatically pause the
entire order. Independent operations may continue. An authorized user
decides whether to pause an individual operation or the whole order.
Pausing the whole order changes the order status to `Paused`. Operation
pause events retain reason, timestamps, and responsible user.

**Status:** Confirmed

### BR-063 --- Workstation Authorization

Operators assigned/authorized for a workstation may start, pause,
resume, and complete operations at that workstation, subject to
required qualifications and special permissions. Users must not perform
unauthorized operations at other workstations. Each operation event
records time, user, and workstation. The System Administrator and
specifically authorized users may perform permitted exceptional actions.

**Status:** Confirmed

### BR-064 --- Optional Operator Assignment

An operation may be assigned to one or more operators, but assignment
is optional. An unassigned operation may be performed by any operator
authorized for the relevant workstation. Assignment does not make the
assignee the only person allowed to perform the operation. Actual
performers and assignment history are retained.

**Status:** Confirmed

### BR-065 --- Operation Output Reporting

Each production report may record input quantity, good output, scrap,
and defective quantities separately, using units appropriate to the
product and operation. Multiple reports may be recorded for one
operation. Each report records creator, time, and workstation. Edits
require permission and an audit trail. Reconciliation must follow
operation-specific transformation/yield rules; a universal equality
between input and output quantities must not be assumed.

**Status:** Confirmed

### BR-066 --- Material Consumption Records

Material consumption is recorded at operation level, and order-level
totals are derived from those records. Direct order-level consumption
is allowed for materials not attributable to a specific operation.
The system must prevent double counting. Records include material,
quantity, unit of measure, time, and user. Corrections require
authorization and traceability.

**Status:** Confirmed

### BR-067 --- Excess Material Consumption

Consumption above the expected quantity is allowed with a reason.
Within a configured limit, a reason is sufficient. Exceeding the limit
requires approval by the System Administrator or a dedicated
permission-holder. Expected quantity, actual quantity, and variance
must be retained. Limits may be configured per order, material,
product, or operation, with defaults from templates. Changes after
production starts require permission, reason, and audit history.

**Status:** Confirmed

### BR-068 --- Production Time Tracking

Operation events automatically record start, pause, resume, and
completion timestamps. Active and paused durations are derived from
the event history. Multiple pause/resume cycles are supported; pauses
require a reason. Events identify the user and workstation. Corrections
require permission and must preserve the original record.

**Status:** Confirmed

### BR-069 --- Standardized Stop Reasons

Operation stop reasons use a manageable, extendable list with optional
free-text detail. Initial categories are `MachineBreakdown`,
`MaterialShortage`, `LaborShortage`, `WaitingForPreviousOperation`,
`QualityInspection`, `TechnicalIssue`, `UtilityFailure`,
`PlannedDowntime`, and `Other`.

**Status:** Confirmed initial categories; list remains extensible

### BR-070 --- Planned Workstation Downtime

Planned downtime may be scheduled with expected start and end times.
Changes preserve history. Actual start and end are recorded separately
to compare planned and actual downtime, including reason, workstation,
and responsible user.

**Status:** Confirmed

### BR-071 --- Workstation Capacity and Staffing

Workstation capacity planning considers shifts, working days, holidays,
available operators, and planned downtime. Different workstations may
have different shift schedules. Multiple operators may work at one
workstation simultaneously; staffing varies by shift, operation, and
work schedule. Actual staffing assignments are recorded and schedule
history is preserved.

**Status:** Confirmed

### BR-072 --- Operator Skills and Qualifications

Operators may have skills and qualifications. Operations may require
specific skills/qualifications. Qualification validity and expiry are
tracked. An expired or missing qualification blocks the operation by
default. The System Administrator or an authorized user may issue a
time-limited exception with reason, scope, validity period, and
approver. Qualification changes, renewals, and exceptions are retained.

**Status:** Confirmed

## 14. Quality Control

### BR-073 --- Quality Inspection Stages

Quality control may occur at intermediate stages, at the final stage,
and through optional in-process sampling. Acceptance/rejection criteria
are defined for the relevant inspection. Quality inspection may be a
prerequisite for starting or completing downstream operations.

**Status:** Confirmed

### BR-074 --- Quality Inspection Dispositions

A failed inspection may result in `Rework`, `Scrap`, or
`Conditional Acceptance`. Conditional acceptance requires special
approval and records conditions/restrictions. Each disposition records
reason, quantity, decision-maker, and timestamp. Previous inspections
remain intact.

**Status:** Confirmed

### BR-075 --- Quality Inspector Authorization

Inspectors assigned to the relevant quality workstation may record
inspection results, subject to valid required qualifications. The
System Administrator and specifically authorized users may also
perform permitted inspection actions. Results identify inspector,
time, quantities, and supporting documents. Editing results requires
permission and an audit trail.

**Status:** Confirmed

### BR-076 --- Quality Criteria and Templates

Quality criteria may be defined by product, order, and production
stage. Templates may be selected and adapted when an order is created.
Criteria may include limits, units, test methods, and expected results.
Changes after inspection begins require permission and history.
The criteria/version used by each previous inspection must be retained.

**Status:** Confirmed

### BR-077 --- Quality Inspection Results

An inspection records measured values per criterion, pass/fail per
criterion, inspector notes, evidence, and an overall result. Multiple
inspection attempts are allowed. Previous results are not overwritten;
corrections create an auditable history.

**Status:** Confirmed

### BR-078 --- Quality Sampling Plans

Sampling methods and sample sizes are determined by configurable
templates based on product type, production volume, and quality
sensitivity. An authorized inspector may change the sampling method or
size with a reason and required approval. Samples are identifiable and
linked to a production batch or serial. Sampling outcomes follow the
plan's acceptance/rejection rules.

**Status:** Confirmed

### BR-079 --- Sampling Failure and Quarantine

A sampling failure may lead, according to risk and sampling-plan rules,
to quarantine of the entire batch/lot, 100% inspection, or rejection of
the entire batch/lot. The decision records reason, inspected quantity,
defective count, and final disposition. Quarantined products cannot
proceed to downstream operations or shipment until disposition.

**Status:** Confirmed principle; detailed approval thresholds deferred

## 15. Product Traceability

### BR-080 --- Batch and Serial Traceability

The system supports both batch-number and serial-number traceability,
selected according to product requirements. Traceability links
production output to its order, operations, material consumption, and
quality inspections. Both forward and backward traceability are
required. Batch/serial identifiers and their history must not be
silently deleted or overwritten.

**Status:** Confirmed

## 16. Deferred Discovery and Design Boundaries

The following details are intentionally deferred and must be resolved
only when needed by architecture, implementation, or QA:

- Complete order status-transition matrix and exact exceptional paths.
- Detailed commercial approval policy for related orders.
- Detailed thresholds/approval rules for sampling failures and
  conditional acceptance.
- Product-specific quantity conversion and yield/reconciliation rules.
- Detailed production route and quality-template administration.
- Full role/permission catalogue and full audit retention policy.
- Exact product, material, workstation, and operator field catalogues.
- Exact batch/serial numbering formats and regulatory constraints.

These deferrals do not invalidate the confirmed business rules above.
