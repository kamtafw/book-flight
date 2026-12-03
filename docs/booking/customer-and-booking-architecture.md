# Customer and Booking Architecture

**Document status:** Approved conceptual contracts for CA-01 through CA-05  
**Last updated:** 3 December 2026  
**Scope:** Customer identity and persistent booking domain  
**Implementation status:** No implementation changes are included in this document.

This document records the decisions approved during the customer and booking architecture phase. It is intended to preserve the agreed domain boundaries and invariants as later milestones define transaction lifecycle, persistence, provider integration, and implementation details.

It records approved customer, booking, transaction, access, and persistence architecture contracts. It is not a final physical database schema, API specification, or provider-specific state machine. Where a detail is explicitly marked as pending, later milestones must settle it without silently changing the approved decisions.

## 1. Product and architecture context

Book Flight is a Nigeria-first, internationally capable flight-booking application. The product prioritizes functional completeness, transaction integrity, explainable outcomes, and a dependable customer journey over feature abundance.

The following established constraints apply to this document and subsequent architecture work:

- The mobile application must not call the Duffel REST API directly or contain a Duffel access token.
- Duffel API operations and business logic remain behind the Appwrite backend boundary.
- A narrowly scoped exception is approved for Duffel's official customer-card collection and 3DS React Native SDK components. Mobile may use those supported components and their restricted client key for card capture/3DS only. This does not authorize direct Duffel REST calls, access-token exposure, or moving order/payment business logic into the mobile application.
- The customer-card exception must not introduce a security regression or weaken the backend boundary. Provider eligibility, supported SDK/runtime compatibility, and relevant card/region restrictions must be verified before implementation.
- Long-running order processing will use asynchronous backend processing because Appwrite synchronous execution limits are unsuitable for potentially long airline order operations.
- Provider limitations must be translated into clear customer outcomes. Payment success alone is not booking success.
- A successful booking requires both a confirmed airline reservation and ticket issuance.
- Any proposed exception to an established architectural decision must be explicitly raised, assessed against alternatives and risks, and approved before the direction changes.

## 2. CA-01: Customer Identity

### 2.1 Core decision

Book Flight uses one customer identity model. It does not distinguish between guest customers and registered customers as separate domain types.

Account creation is deferred until a customer reaches the identity step during their first booking. The customer can search, select an offer, enter passenger information, and complete checkout preparation before being asked to establish an account.

Every established customer has an internal customer identity and an associated Appwrite Auth account. A customer may book for themselves or for other travellers. Customer identity and passenger identity are independent.

### 2.2 Customer-facing journeys

#### First booking by a new customer

1. The customer searches for flights, selects an offer, supplies passenger information, selects any optional services, and completes checkout validation/review.
2. At the identity step before payment, the customer supplies an email address.
3. The app may prefill this field from Passenger 1's email for convenience. The customer can change it.
4. The backend initiates email OTP verification.
5. The customer submits the OTP.
6. After successful verification, the system provisions the customer identity and associated Appwrite Auth account.
7. The customer is automatically authenticated and the current booking workflow is associated with that customer.
8. The customer proceeds to payment.

There is no separate registration screen required before the first booking. The identity step is the deferred account-creation point.

#### Existing customer authenticating during checkout

1. The customer supplies their email address at the identity step.
2. The backend resolves the existing identity without exposing whether the email is registered through distinguishable public responses.
3. An OTP is sent and verified.
4. Successful verification authenticates the existing customer.
5. The app loads the customer's booking history and associates the current booking workflow with the existing customer.
6. The customer proceeds to payment.

No second customer or Appwrite account is created.

#### Returning customer signing in

Customers may authenticate using either:
- Email and password, if they have configured a password.
- Email and OTP.

Both methods authenticate the same Appwrite account and resolve to the same internal customer identity and booking history. OTP is the passwordless authentication method and is also used when an existing customer has not yet configured a password.

A customer may configure a password after initially authenticating through OTP. Password configuration is an authentication capability, not a new customer-registration process.

### 2.3 OTP and session policy

- OTP verification is mandatory when establishing a new customer identity.
- OTP is also available to authenticate existing customers.
- Successful OTP verification must result in an authenticated customer session, not merely an email-verified flag.
- An already authenticated customer does not need another OTP simply because they reach payment.
- Reauthentication is required when the session is expired or invalid. Additional verification may be required for sensitive account operations or suspicious activity.
- OTP expiry, attempt limits, resend cooldowns, abuse protection, and enumeration resistance are required.
- The public response must not reveal whether an email address already has an account.
- The exact Appwrite Auth mechanism for OTP verification and session establishment must be verified against supported Appwrite capabilities before implementation. Do not assume that verifying an arbitrary OTP automatically creates the required Appwrite session.

### 2.4 Customer identity model

The following is a conceptual shape, not a final schema:

```ts
interface Customer {
  id: string;                  // Internal immutable customer ID
  accountId: string;            // Associated Appwrite Auth user ID
  email: string;                // Verified customer/account email
  emailVerifiedAt: string;
  phone: string | null;
  phoneVerifiedAt: string | null;
  status: "active" | "restricted";
  createdAt: string;
  updatedAt: string;
}
```

Important rules:

- `Customer.id` is the internal identity used by the booking domain. It is not replaced by the Appwrite user ID.
- Each established customer has exactly one associated Appwrite Auth account.
- An Appwrite user must not be associated with multiple internal customer records.
- Customer email uniqueness must be enforced using a normalized email value and a database uniqueness constraint. Uniqueness alone is not sufficient: provisioning and identity resolution must also handle concurrent requests, retries, and partial failures idempotently.
- New customer provisioning happens only after successful email verification.
- Existing identities are authenticated and reused, never duplicated.
- Customer email changes require verification of the new address. Historical booking records must not be silently rewritten as a side effect of changing the current customer email.
- Customer contact details are separate from passenger contact details.

### 2.5 Passenger email and customer email

The customer email identifies the account owner and is used for account access and booking ownership. A passenger email is passenger-specific travel/contact information.

Prefilling the customer email field from Passenger 1's email is only a convenience. It does not establish that the passenger and customer are the same person, and the customer must be able to provide a different email when booking for someone else.

Verifying the customer email proves control of the account email. It does not prove a passenger's identity or travel-document validity.

### 2.6 Customer identity invariants

| ID | Invariant |
| --- | --- |
| CUS-01 | Every established customer has a unique internal customer ID. |
| CUS-02 | Account creation is deferred until the identity step in the first booking journey. |
| CUS-03 | Email verification is required before establishing a new customer identity and before payment. |
| CUS-04 | Every established customer has exactly one associated Appwrite Auth account. |
| CUS-05 | Email + OTP is supported for both new and existing customers. |
| CUS-06 | Successful OTP verification automatically authenticates the customer. |
| CUS-07 | New customer provisioning occurs only after successful verification. |
| CUS-08 | Existing customers are authenticated against their existing identity; a duplicate account is not created. |
| CUS-09 | Email + password is an additional authentication method for customers who have configured a password. |
| CUS-10 | A customer can configure a password after initially authenticating through OTP. |
| CUS-11 | OTP and password authentication resolve to the same customer identity and booking history. |
| CUS-12 | Every booking belongs to exactly one customer. |
| CUS-13 | Customer identity and passenger identity remain independent. |
| CUS-14 | A booking reference or email address alone cannot authorize access to booking information. |
| CUS-15 | Provisioning, identity resolution, and authentication handle retries and partial failures safely. |
| CUS-16 | Customer email changes require verification of the new address. |
| CUS-17 | Authentication and OTP endpoints protect against enumeration, brute force, and abuse. |

## 3. CA-02: Booking Domain

### 3.1 Core decision: internal Booking is not a Duffel order

The internal Booking is Book Flight's primary business record. It represents the customer's intended purchase of a selected itinerary and preserves the relevant information and transaction history.

A Duffel order is an external provider resource created as part of fulfilling that booking. It is associated with the internal booking but is not the booking itself.

The internal booking may exist before any Duffel order has been created. This distinction is necessary because checkout may be abandoned, an offer may expire, payment may fail, an order request may have an uncertain outcome, a reservation may be confirmed while ticket issuance is pending, or recovery may be required.

The internal booking remains the durable record through these outcomes.

### 3.2 Booking creation point

Create the persistent booking after all of the following are true:

1. Required checkout validations have completed.
2. The customer has established an authenticated identity.
3. The customer has accepted the final checkout review.

Create it before initiating payment or Duffel order creation.

This ensures there is a durable internal record before any transaction-critical external operation begins. If payment, order creation, reservation confirmation, or ticket issuance fails, the booking and its history remain available for recovery and explanation.

The exact handling of a booking that is created but then abandoned or never submitted for payment will be defined with the transaction lifecycle and expiry policy. It must not be silently discarded.

### 3.3 Booking and checkout workflow are separate concepts

The existing `ActiveBookingSession` and `CheckoutReviewSession` are temporary client workflow concepts. They must not be treated as persistent bookings.

| Concept | Responsibility | Lifetime |
| --- | --- | --- |
| Active booking session | Holds the current booking preparation workflow | Temporary |
| Checkout review session | Tracks validated checkout information and customer acceptance | Temporary |
| Internal Booking | Persistent record of the intended purchase | Persistent |
| Duffel order | External airline reservation/order resource | Provider-controlled |

The transition from accepted checkout review to persistent booking must be explicit and safely repeatable. A retry must not create duplicate bookings for the same accepted checkout operation.

### 3.4 Conceptual Booking model

The following shape is illustrative. It does not prescribe whether snapshots are stored as nested fields, related tables, or another persistence representation.

```ts
interface Booking {
  id: string;                       // Immutable internal identifier
  reference: string;                // Unique, human-readable, non-secret reference
  customerId: string;                // Internal customer ID
  status: BookingStatus;             // State machine to be defined in CA-03
  itinerary: BookingItinerarySnapshot;
  passengers: BookingPassengerSnapshot[];
  pricing: BookingPricingSnapshot;
  createdAt: string;
  updatedAt: string;
  expiresAt: string | null;
}
```

The high-level booking outcomes are defined in CA-03. The final persistence schema and relationship mapping are deferred to CA-05.

### 3.5 Booking ownership

- Every booking belongs to exactly one internal customer.
- A customer may own multiple bookings.
- The customer is the account owner responsible for the booking within Book Flight; they do not have to be travelling.
- A customer may book for themselves, family, friends, colleagues, or a group.
- Passenger identity must never be used as a substitute for booking ownership.
- Booking ownership and transaction-critical fields are controlled by trusted backend operations.
- A booking reference is an identifier for support and customer recognition, not an authentication credential. Access requires an authenticated customer and an ownership check, or a separately designed secure recovery flow.

### 3.6 Passenger snapshots

A booking contains one or more booking-specific passenger snapshots.

The existing BR-04 passenger domain remains the source for passenger concepts and validation. CA-02 does not redesign it.

The booking snapshot preserves the passenger information submitted and validated for that specific transaction, including relevant passenger identity/travel information, provider passenger references, and passenger relationships such as infant-to-adult responsibility.

Passenger data must not be represented solely by a mutable customer or traveller profile. The same person may appear in multiple bookings, but each booking retains its own historical passenger snapshot. Later changes to a profile or to a future booking must not silently alter an existing booking's passenger information.

### 3.7 Itinerary snapshot

The booking preserves a snapshot of the itinerary selected by the customer, including relevant details such as:

- Origin and destination.
- Departure and arrival times.
- Flight segments, connections, and layovers.
- Marketing and operating carriers.
- Cabin and fare information.
- Baggage allowance and relevant fare conditions.
- Other material offer details needed to explain the selected journey.

The snapshot is historical evidence of what the customer selected and accepted. It is not evidence that the airline reservation was confirmed.

The booking must not depend entirely on retrieving a temporary Duffel offer later. Offers can expire or become unavailable.

### 3.8 Pricing snapshot and financial records

The booking preserves the pricing information associated with the selected offer and the validated checkout review.

The model must distinguish at least:
- The initially displayed offer price.
- The price validated during checkout and accepted by the customer.
- The amount actually charged.
- Any later refund, reversal, or adjustment.

The booking's current total is not an authoritative substitute for payment records. Payment attempts, provider references, amounts, statuses, and refunds/reversals require their own transaction records, as defined conceptually in CA-03 and specified against the provider contract in subsequent payment milestones.

Amount and currency representation must avoid floating-point monetary calculations. The final money representation and persistence contract remain to be specified.

### 3.9 Duffel order relationship and provider operations

- A booking may exist before a Duffel order exists.
- A Duffel order is an external resource associated with an internal booking.
- A booking may have multiple provider interaction/operation records, including attempts whose outcomes need reconciliation.
- A booking may have at most one successfully created Duffel order for the intended purchase.
- An uncertain or timed-out order-creation request must be reconciled before any retry that could create another order.
- Provider operation records should preserve the identifiers, request/response outcomes, timestamps, and reconciliation evidence needed to explain what happened.
- Provider-specific structures should not leak into or define the core Booking domain unnecessarily.

The internal operation-record requirements and safe-retry principles are defined in CA-03. Provider-specific operation mapping, idempotency keys, and order lifecycle are finalized in CA-06.

### 3.10 Failed, incomplete, and abandoned bookings

Persistent booking records must not be deleted merely because payment or order creation fails.

The system must distinguish successful, processing, unsuccessful, expired, and other relevant outcomes once the lifecycle is defined. Unsuccessful or abandoned attempts may be excluded from the default customer history view, but must remain available to trusted operational/recovery processes according to the retention policy.

A failed transaction must not erase the customer identity or the booking evidence needed to investigate, reconcile, or refund a collected payment.

### 3.11 Modifications and historical integrity

- Before Duffel order creation, controlled changes may be made through the checkout workflow. Any material change must trigger the necessary revalidation and renewed customer review/acceptance.
- After order creation, the original booking snapshots are not directly overwritten to represent a different journey or passenger set.
- Future cancellation or modification functionality must be implemented as a separate booking-management workflow with explicit provider operations and history.
- The exact amendment model and post-order management behaviour are outside CA-02 and remain deferred.

### 3.12 Booking domain invariants

| ID | Invariant |
| --- | --- |
| BKG-01 | Every booking has a unique internal identifier. |
| BKG-02 | Every booking has a unique, human-readable, non-secret customer-facing reference. |
| BKG-03 | Every booking belongs to exactly one customer. |
| BKG-04 | A customer can own multiple bookings. |
| BKG-05 | A booking contains one or more passengers. |
| BKG-06 | Passenger identity is independent of customer identity. |
| BKG-07 | Passenger information is preserved as a booking-specific snapshot. |
| BKG-08 | The selected itinerary is preserved independently of the temporary flight offer. |
| BKG-09 | Booking pricing is preserved independently of payment records. |
| BKG-10 | A booking can exist before a Duffel order is created. |
| BKG-11 | A Duffel order is an external resource associated with a booking, not the booking itself. |
| BKG-12 | Booking ownership and transaction-critical fields are modified only by trusted backend operations. |
| BKG-13 | Failed or incomplete transactions do not erase the booking's historical record. |
| BKG-14 | A booking reference alone cannot grant access to booking information. |

## 4. CA-03: Transaction Lifecycle

### 4.1 Core decision: independent transaction outcomes

A booking transaction coordinates several related but independently tracked outcomes:

1. Internal booking lifecycle.
2. Payment lifecycle.
3. Airline order/reservation lifecycle.
4. Ticket issuance lifecycle.

These must not be collapsed into one status. Payment success does not prove that an airline reservation exists, and reservation confirmation does not prove that tickets have been issued.

The internal booking is the coordinating business record. Its status is derived from authoritative outcomes across the relevant transaction dimensions, while the detailed records for each dimension remain independently available.

### 4.2 Booking outcome

The agreed conceptual booking outcomes are:

| Outcome | Meaning |
| --- | --- |
| `pending` | The persistent booking exists, but transaction processing has not begun. |
| `processing` | One or more transaction outcomes are still being resolved. |
| `confirmed` | The airline reservation is confirmed and required tickets have been issued for all passengers. |
| `unsuccessful` | The transaction has definitively failed to produce a successful booking. |

These are high-level business outcomes, not a complete transition specification. Expiry, abandonment, and other operational classifications must be reconciled with persistence and recovery requirements.

An unsuccessful booking may still have an unresolved financial reversal. Booking outcome and financial resolution are separate.

### 4.3 Independent lifecycle dimensions

#### Payment

Payment must be tracked independently from booking confirmation and airline reservation.

The internal model must be able to represent, at minimum, whether payment has not started, requires customer action, is processing, has succeeded, has definitively failed, has an uncertain outcome, or requires/has completed a reversal.

This is a set of required concepts, not an approved final payment enum or state machine. The exact states, transitions, provider events, and retry rules are deferred until CA-06 validates Duffel's customer-card integration contract.

#### Airline order and reservation

Provider order creation and airline reservation confirmation are related but distinct facts. The existence of a Duffel order resource must not automatically be treated as proof that the airline reservation is confirmed.

The internal model must distinguish an operation that has not started, is being submitted or processed, has been authoritatively confirmed, has definitively failed, or has an uncertain outcome.

The exact mapping of Duffel responses, order events, order-resource availability, and reservation states is deferred to CA-06.

#### Ticket issuance

Ticket issuance is independent of reservation confirmation and must be verified at passenger level.

The system must distinguish ticket issuance that has not started, is pending, is partially complete, is complete for all required passengers, has definitively failed, or has an uncertain outcome.

A booking is not ticketed merely because one document exists. Required ticket documents must be verified for every passenger who requires one. The precise document rules and Duffel document mapping are deferred to CA-06.

### 4.4 Booking confirmation rule

A booking may be marked `confirmed` only when both conditions are authoritatively established:

1. The airline reservation is confirmed.
2. Required ticket issuance is verified for every passenger.

Payment success alone is insufficient. Reservation confirmation alone is insufficient.

If a reservation is confirmed while ticket issuance is pending, the booking remains in a processing outcome and the customer must receive an accurate explanation rather than a premature confirmation.

### 4.5 Backend-owned orchestration

Transaction orchestration is owned by the backend, not by the mobile application.

The mobile application may:
- Initiate the booking transaction.
- Collect card details and handle 3DS through the specifically approved Duffel React Native SDK components.
- Present required customer actions.
- Display processing and final outcomes.
- Retrieve the authoritative booking state.

The backend is responsible for:
- Persisting transaction and provider-operation intent.
- Coordinating provider operations.
- Maintaining authoritative payment, reservation, ticket, and booking outcomes.
- Processing provider events.
- Preventing duplicate processing.
- Reconciling uncertain or missing outcomes.
- Determining when the booking is confirmed or unsuccessful.
- Initiating and tracking required financial reversals.

The backend may use asynchronous workers for long-running operations. The mobile app must not be required to remain open for a transaction to complete or reconcile.

### 4.6 Uncertain outcomes and safe retries

A timeout, dropped connection, or missing response does not prove that an external operation failed.

For any operation that could create a financial side effect or airline order:

1. Persist the operation intent and internal identifier before making the external request.
2. Submit the operation through the backend.
3. If the result is uncertain, preserve that uncertainty.
4. Do not blindly repeat the operation.
5. Reconcile using provider events and authoritative provider resources.
6. Retry only when the original operation's outcome and provider rules establish that retry is safe.

Provider events must be processed idempotently. Duplicate or out-of-order events must not cause duplicate financial/order operations or regress an already established booking outcome. Webhooks are important signals, but reconciliation must also recover missed or delayed events.

### 4.7 Required failure scenarios

The architecture must safely handle at least these scenarios:

- **Payment definitively fails:** establish whether any reservation or other side effect exists before concluding the booking is unsuccessful or permitting another attempt.
- **Payment succeeds but reservation creation definitively fails:** mark the booking unsuccessful, initiate the required reversal/refund, and track that financial resolution independently.
- **Order-creation request times out:** mark the outcome uncertain and reconcile the original operation before any potentially duplicative retry.
- **Reservation succeeds but ticket issuance is delayed:** retain a processing outcome until required tickets are verified for all passengers.
- **Ticket issuance succeeds but the event is missed:** reconcile against authoritative provider order/document data and update the booking from verified evidence.
- **Customer closes or loses connectivity:** backend processing and reconciliation continue independently of the device.

### 4.8 Transaction lifecycle invariants

| ID | Invariant |
| --- | --- |
| TXN-01 | Booking, payment, reservation, and ticket issuance outcomes are tracked independently. |
| TXN-02 | Payment success alone never means booking success. |
| TXN-03 | Reservation confirmation alone never means booking success. |
| TXN-04 | A booking is confirmed only when reservation confirmation and required ticket issuance for all passengers are established. |
| TXN-05 | Payment failure is not proof that no reservation or other side effect exists. |
| TXN-06 | An uncertain payment outcome is reconciled before another potentially duplicative payment operation. |
| TXN-07 | An uncertain order-creation outcome is reconciled before another order-creation operation. |
| TXN-08 | Every transaction-critical external operation has a persistent internal operation record. |
| TXN-09 | Provider events are handled idempotently and cannot cause duplicate financial or order operations. |
| TXN-10 | Older or out-of-order provider events cannot regress an authoritative booking outcome. |
| TXN-11 | Required ticket issuance is verified for every passenger who requires a ticket. |
| TXN-12 | Failed bookings remain available for operational investigation and financial reconciliation. |
| TXN-13 | Financial reversal is tracked independently of the booking outcome. |
| TXN-14 | Customers are not told a booking is confirmed until the confirmation criteria are satisfied. |
| TXN-15 | Transaction orchestration and authoritative state transitions are backend-owned. |

### 4.9 CA-03 boundaries and deferred provider decisions

CA-03 defines the internal business guarantees and lifecycle dimensions. It does not finalize Duffel-specific payment states, order-creation sequencing, response mapping, webhook mapping, or retry semantics.

Those details must be established in CA-06 against the actual approved Duffel customer-card integration and order API contract. Do not turn illustrative lifecycle concepts into final provider-specific enums or transitions before that validation.

---

## 5. CA-04: Booking Access and Account Recovery

### 5.1 Core decision

All booking retrieval requires an authenticated customer. There is no separate guest-booking retrieval mechanism.

Booking ownership is established by the internal customer relationship defined in CA-01 and CA-02. A customer can retrieve bookings across devices after authenticating to the same account.

### 5.2 Authorized booking retrieval

For every booking retrieval request:

1. The mobile application sends the request with its authenticated Appwrite session.
2. The backend validates the session.
3. The backend resolves the authenticated Appwrite user to the internal customer record.
4. The backend retrieves only bookings owned by that customer.
5. The backend returns only the information appropriate to the requested operation.

The backend must derive customer ownership from the authenticated identity. It must not trust a client-supplied `customerId` as authorization.

Booking retrieval should use persisted internal data and must not depend on Duffel being available. Provider reconciliation may update booking information separately, but a provider outage must not prevent access to information already stored internally.

### 5.3 Booking references and passenger identity

- A booking reference is a non-secret identifier, not an authentication credential.
- Knowing a booking reference, passenger name, itinerary, or travel date does not grant access to booking information.
- A passenger's inclusion in a booking does not make that passenger an owner or grant them access.
- Only the customer associated with the booking can retrieve it through the V1 customer account experience.
- Booking sharing, family access, and passenger self-service access are not included in the current scope.

### 5.4 Cross-device access and authentication recovery

A customer can access their booking history from another device by authenticating through either supported method: email + OTP or email + password. Both methods resolve to the same Appwrite account and internal customer identity.

A customer who forgets their password can authenticate through OTP and configure a new password without creating a new customer identity.

Losing the authentication session does not change booking ownership. The customer can authenticate again using an available method.

### 5.5 Loss of registered email access

A dedicated recovery process for customers who permanently lose access to their registered email is not part of the current V1 architecture.

No booking-reference-only recovery, automatic transfer to another email, or special manual ownership-transfer workflow is being introduced at this stage. This is an acknowledged limitation to revisit only if customer demand or operational evidence justifies a future scope change.

### 5.6 Information minimization

Booking access should expose only the information needed for the requested purpose.

- Booking history should provide summary information without unnecessarily returning sensitive travel-document data.
- Booking details may expose the passenger, itinerary, pricing, and reservation information needed to understand the booking.
- Travel documents should be retrieved through an appropriately protected operation.
- Payment and financial-resolution details should be exposed only where appropriate to the authenticated customer and requested view.

Sensitive passenger and travel information remains subject to the security, encryption, masking, retention, and access-control requirements defined for persistence and implementation.

### 5.7 Booking access invariants

| ID | Invariant |
| --- | --- |
| ACC-01 | Every booking retrieval operation requires an authenticated customer. |
| ACC-02 | Booking ownership is resolved from authenticated server-side identity. |
| ACC-03 | Customers can retrieve only bookings belonging to their internal customer record. |
| ACC-04 | A booking reference is an identifier and never an authorization credential. |
| ACC-05 | Booking history is available across devices after successful authentication. |
| ACC-06 | Loss of an authentication session does not change persistent booking ownership. |
| ACC-07 | OTP and password authentication resolve to the same customer identity and booking history. |
| ACC-08 | Passenger identity does not independently grant booking access. |
| ACC-09 | Booking retrieval uses persisted internal data and remains available when Duffel is unavailable. |
| ACC-10 | Sensitive travel and transaction information is exposed only through appropriately authorized operations. |
| ACC-11 | No separate guest booking-retrieval path is provided. |
| ACC-12 | No dedicated lost-email recovery or booking-ownership transfer process is included in V1. |

---

## 6. Persistence and implementation boundaries

CA-05 defines the approved persistence architecture at the logical level. It selects Appwrite TablesDB for structured business and transaction records and Appwrite Storage for ticket files. It does not yet prescribe the complete physical table/column schema, exact field lengths, SDK versions, or deployed configuration; those require a separate implementation-ready schema specification.

The implementation must preserve these boundaries:

- The backend is authoritative for customer provisioning, booking ownership, booking persistence, transaction state, provider operations, and customer booking retrieval.
- All customer, booking, and transaction persistence access goes through trusted backend Appwrite Functions. The mobile application has no direct TablesDB read/write access.
- The mobile application may hold temporary checkout workflow state but cannot authoritatively assign customer ownership or mutate transaction-critical booking fields.
- Client-supplied values are untrusted and must be validated by the backend before transaction-critical operations.
- Cross-entity references use explicit scalar IDs rather than native Appwrite relationship columns. Backend functions enforce referential integrity and ownership.
- Database writes and external Duffel operations cannot be assumed to be atomic. Persist operation intent before making external calls, record provider outcomes, and reconcile uncertain results.
- Sensitive passenger/travel-document data requires minimization, restricted access, application-layer encryption where specified, masking, retention controls, and protection from logs.

## 7. Decisions intentionally deferred

The following implementation details remain open and must be handled in their respective milestones:

| Area | Owning milestone | Open responsibility |
| --- | --- | --- |
| Detailed state transitions and expiry classifications | CA-06 | Finalize provider-informed transitions and expiry handling without changing the approved CA-03 business outcomes. |
| Provider payment/order operation mapping | CA-06 / BR-06 / BR-07 | Map actual Duffel operations, events, idempotency, uncertain outcomes, and reconciliation into the CA-03 internal contract. |
| Lost-email account recovery | Deferred beyond V1 | No dedicated recovery or booking-ownership transfer flow is included; revisit only if customer demand justifies it. |
| Physical persistence schema | Schema specification after CA-05 | Define exact tables, columns, types, field lengths, and deployable schema artifacts. |
| Duffel integration mapping | CA-06 | Define provider resource references, requests, events, and reconciliation. |
| Booking reference format | Physical schema/implementation specification | Define generation, uniqueness, collision handling, and display rules. |
| Booking expiry and abandoned-attempt policy | CA-03 | Define when incomplete bookings expire and how they remain auditable. |
| Customer contact snapshot policy | Physical schema specification | Decide which customer contact details are snapshotted for historical communication. |
| Post-order cancellation/modification | Booking management | Define a separate management workflow; not part of current V1 implementation. |

## 8. Milestone status

- **CA-01 Customer Identity:** Conceptual contract approved on 2 December 2026.
- **CA-02 Booking Domain:** Conceptual contract approved on 2 December 2026.
- **CA-03 Transaction Lifecycle:** Conceptual contract approved on 3 December 2026. Provider-specific payment states and order-creation sequence remain deferred to CA-06.
- **CA-04 Booking Access and Account Recovery:** Conceptual contract approved on 3 December 2026. Dedicated recovery for loss of registered email access is deferred beyond V1.
- **CA-05 Persistence Architecture:** Approved on 3 December 2026. Logical persistence responsibilities, access boundary, relationship strategy, snapshot storage, index/uniqueness requirements, security, atomic-write rules, backup/recovery, retention principles, and migration approach are established.
- **CA-06 Provider Integration:** Next milestone; pending.
- **CA-07 Architecture Consolidation:** Pending.

Approval of CA-05 establishes the persistence architecture but does not authorize implementation. Exact physical tables, columns, field types/lengths, indexes, SDK/runtime choices, encryption configuration, and operational targets must be specified and reviewed before implementation. No application source code or database schema changes are implied by approval of these conceptual contracts.


---

## 9. CA-05: Persistence Architecture

### 9.1 Core decision and technology

Appwrite TablesDB is the approved initial persistence technology for structured customer, booking, and transaction records. Appwrite Storage is the approved initial storage service for actual ticket files, with controlled backend access.

This is an architectural selection, not a claim that persistence has already been implemented or that a database schema has been deployed. The exact physical schema and SDK/runtime integration remain implementation-planning work.

### 9.2 Persistence access boundary

All customer, booking, and transaction data is accessed through trusted backend Appwrite Functions.

- The mobile application has no direct TablesDB read or write access.
- Mobile operations call backend functions for customer, booking, payment, and ticket workflows.
- Backend functions validate the Appwrite session, resolve the internal customer identity, and enforce booking ownership.
- Ownership is derived from authenticated server-side identity. Client-supplied customer IDs are never trusted for authorization.
- Server-side Appwrite credentials remain in backend environment secrets and are never included in the mobile application.
- Backend credentials and function permissions follow least privilege.
- Sensitive operational records are not exposed through general customer booking endpoints.
- Ticket files are retrieved through authorized backend operations; unrestricted storage references are not exposed.

Authentication establishes the customer's identity; authorization separately determines which records and operations that identity may access.

### 9.3 Nine logical persistence responsibilities

The initial persistence model contains nine approved logical responsibilities. These do not prescribe exactly nine physical TablesDB tables; one responsibility may require multiple tables, and physical grouping must be justified by access patterns and integrity requirements.

| # | Logical responsibility | Purpose |
| --- | --- | --- |
| 1 | Customers | Internal customer identity, Appwrite account association, verified email, customer contact, status, and timestamps. |
| 2 | Bookings | Durable booking record, customer ownership, customer-facing reference, lifecycle outcome, provider association, and timestamps. |
| 3 | Booking passengers | Booking-specific passenger snapshots, including relevant identity/travel details, provider passenger references, and passenger relationships. |
| 4 | Booking itinerary | Historical itinerary snapshot, including journey slices, flight segments, carriers, timings, connections, and relevant fare information. |
| 5 | Booking pricing | Validated and accepted pricing snapshot, separate from actual charges, refunds, and reversals. |
| 6 | Payment attempts | Individual payment attempts and their financial outcomes, including uncertain outcomes and reversals. |
| 7 | Provider operations | External operation intent, identifiers, processing outcomes, and reconciliation evidence. |
| 8 | Ticket documents | Ticket issuance metadata and secure references to actual ticket files. |
| 9 | Provider events | Received provider events, deduplication identifiers, processing status, and event-processing evidence. |

The logical responsibilities remain independent of Duffel response structures. Provider-specific payloads may be retained selectively as operational evidence, but they do not define the internal booking domain.

### 9.4 Relationships and referential integrity

Use explicit scalar ID references between persistence entities rather than native Appwrite relationship columns in the initial schema.

Examples include:

- `bookings.customer_id` referencing the internal customer ID.
- `booking_passengers.booking_id` referencing the internal booking ID.
- Itinerary and pricing records referencing their booking ID; segment records also reference their slice where required.
- Payment attempts, provider operations, and ticket records referencing their booking ID.
- Provider event records referencing the relevant operation or booking where that association is known.

Backend functions enforce referential integrity, ownership, and controlled deletion. Reference columns receive indexes based on the approved query patterns. Unique constraints are used where identity or deduplication requires uniqueness.

This choice reduces coupling to Appwrite relationship loading, nesting, permission, and schema-evolution behaviour. It does not remove the requirement to maintain relational integrity in backend logic.

### 9.5 Snapshot and payload storage

Use a structured-first, JSON-where-appropriate approach.

- Store internal domain data that must be queried, validated, displayed, or independently updated in typed columns and related rows.
- Store itinerary slices and segments as structured records rather than serializing the entire itinerary or booking into one opaque field.
- Store opaque provider-specific fragments only where they are needed for operational support, audit, or reconciliation. Use serialized JSON in a text field such as `longtext` when individual properties do not need to be queried.
- Do not persist entire provider responses indiscriminately. Minimize retained fields and remove or protect unnecessary personal, authentication, and payment information.
- Keep accepted booking pricing separate from actual payment records.
- Preserve booking-specific passenger, itinerary, and pricing snapshots independently of mutable customer or reusable traveller profile information.

Appwrite TablesDB does not provide a conventional JSON column type. Serialized JSON text is therefore an opaque payload, not a substitute for structured queryable domain data.

### 9.6 Sensitive data and ticket files

Sensitive travel-document values require application-layer encryption before database storage.

- Encryption keys are controlled by the backend and stored separately from the database and mobile application.
- Key rotation and recovery must be supported by an explicit key-management procedure before production use.
- Raw travel-document values must never appear in application logs, error messages, analytics, or operational dashboards.
- Return masked values wherever the full value is not required.
- Restrict access to the backend operations that genuinely require full document values.
- Apply data minimization and define retention independently for sensitive travel-document data.
- Do not store card PAN or CVV in Book Flight persistence.
- Do not log passwords, OTPs, authentication tokens, card details, or raw travel-document values.

Actual ticket files are stored in Appwrite Storage where supported. The `ticket_documents` persistence responsibility stores document metadata and a secure storage reference. A metadata row alone does not prove ticket issuance: required ticket issuance must be verified for every passenger before the booking can become confirmed.

### 9.7 Indexes, uniqueness, and query patterns

The physical schema must support these initial constraints and access patterns:

| Entity | Requirement |
| --- | --- |
| Customers | Unique Appwrite `account_id` association. |
| Customers | Unique normalized email. |
| Bookings | Unique customer-facing booking reference. |
| Bookings | Composite lookup by `customer_id` and `created_at` for customer history ordered newest first. |
| Booking passengers | Index by `booking_id`; add passenger-specific lookup only where required. |
| Itinerary slices and segments | Index by `booking_id`; segments also support lookup by slice reference. |
| Booking pricing | Index by `booking_id`. |
| Payment attempts | Index by `booking_id`. |
| Provider operations | Index by `booking_id`; provider/resource references are unique only where the provider guarantees the relevant uniqueness, scoped by provider and resource type when necessary. |
| Ticket documents | Index by `booking_id` and passenger reference as required for ticket retrieval. |
| Provider events | Unique provider event identifier, scoped by provider where necessary, to support event deduplication. |

Background processing and reconciliation also require indexes supporting queries such as:

- Operation status plus `next_attempt_at` for scheduled processing.
- Operation status plus `updated_at` for stale-operation detection and reconciliation.
- Provider-event processing status for unprocessed or failed events.

Do not index every status or timestamp automatically. Each physical index must support a documented query pattern and be checked against Appwrite index constraints.

Uniqueness constraints prevent duplicate records within their defined scope; they do not independently prevent duplicate external payment or order operations. Operation-level idempotency and uncertain-outcome reconciliation are specified in CA-06.

### 9.8 Atomic internal writes and external operations

Use Appwrite database transactions for logically inseparable internal writes.

For example, creating a persistent booking may atomically create:

1. The booking record.
2. Its passenger snapshots.
3. Its itinerary slice and segment records.
4. Its accepted pricing snapshot.
5. The initial provider-operation record, where part of the agreed creation contract.

If a required internal write fails, the transaction must not leave a partially created booking aggregate.

Never keep a database transaction open while waiting for Duffel or another external service. Appwrite database transactions do not include external provider calls.

The approved external-operation pattern is:

1. Persist operation intent and its internal identifier.
2. Commit the database transaction.
3. Make the external provider request.
4. Persist the observed provider response or outcome.
5. Reconcile uncertain outcomes before any potentially duplicative retry.

A timeout or missing response does not prove that an external operation failed.

### 9.9 Backup, restoration, and disaster recovery

Production readiness requires:

- Automated backups for persistent booking and transaction data.
- Restricted administrative and backup access.
- A documented restoration procedure.
- Periodic restoration tests, not merely confirmation that backups exist.
- Recovery procedures that account for both TablesDB records and ticket files in Appwrite Storage.
- Reconciliation with Duffel after restoration when external operations may have progressed beyond the restored internal records.

Restoration is a recovery process, not simply a database rollback. Provider resources and events may have advanced after the restored backup point.

Backup frequency, backup retention, recovery-point objective (RPO), and recovery-time objective (RTO) must be established against the selected Appwrite plan and actual operational requirements before production deployment. No unsupported platform guarantee is assumed by this architecture.

### 9.10 Retention and deletion principles

Retention is defined by data category rather than one universal duration.

- Customer records are retained while accounts are active and as required for legitimate booking, legal, and operational purposes.
- Booking and financial records are preserved according to applicable obligations and the need to explain or reconcile transactions.
- Passenger snapshots remain part of historical booking evidence, subject to sensitive-data minimization.
- Travel-document values are retained only as long as operationally and legally necessary.
- Payment attempts retain appropriate financial audit information without storing prohibited card credentials.
- Provider operations and events retain enough evidence for audit, deduplication, and recovery.
- Ticket files are retained according to customer access needs and applicable obligations.

Exact retention durations are not established in CA-05. They must be determined against applicable Nigerian requirements, other jurisdictions served, provider requirements, and operational needs.

Account deletion, personal-data deletion, and retention of records required for legal, financial, or operational purposes are separate decisions. Deleting an account must not automatically destroy records needed to explain a completed or disputed transaction.

### 9.11 Schema evolution and migrations

Database schema definitions and migration scripts must be version-controlled alongside backend code.

Schema changes must be explicit, reviewable, and deployed in controlled steps. Prefer non-destructive changes and preserve compatibility between deployed backend functions and the schema during rollout.

For potentially breaking changes, use an expand-and-contract approach:

1. Add the new schema structure.
2. Deploy backend code that supports the transition.
3. Migrate existing records.
4. Verify the migration and resulting data.
5. Remove obsolete structures in a later controlled deployment.

Appwrite schema changes are not part of database row transactions. A schema update and its data migration must therefore be planned and recovered as separate deployment operations.

### 9.12 CA-05 decisions and implementation boundary

The following decisions are approved:

- Appwrite TablesDB is the initial structured persistence store; Appwrite Storage is used for ticket files.
- All persistence access is through trusted backend functions; mobile has no direct TablesDB read/write access.
- The nine logical persistence responsibilities in section 9.3 define the initial domain boundary, not a fixed physical table count.
- Cross-entity references use explicit scalar IDs rather than native Appwrite relationship columns.
- Internal domain data is structured; serialized JSON is limited to opaque provider-specific information that does not require field-level queries.
- Sensitive travel-document values use application-layer encryption with backend-managed keys; card PAN and CVV are not stored.
- Query patterns, uniqueness requirements, and background-processing indexes are defined in section 9.7.
- Appwrite transactions protect atomic internal writes but never span external provider requests.
- Backup/restoration, category-based retention, and version-controlled migration practices are production requirements.

The following remain outside CA-05 approval and must be specified before implementation: exact physical tables and columns, column types and lengths, final index definitions, Appwrite SDK/runtime versions, encryption algorithm and key-management configuration, backup service configuration, and concrete retention/RPO/RTO targets.

CA-05 approval does not authorize database creation, schema deployment, or application implementation.