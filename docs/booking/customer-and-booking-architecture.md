# Customer and Booking Architecture

**Document status:** Approved conceptual contracts for CA-01 and CA-02  
**Last updated:** 2 December 2026  
**Scope:** Customer identity and persistent booking domain  
**Implementation status:** No implementation changes are included in this document.

This document records the decisions approved during the customer and booking architecture phase. It is intended to preserve the agreed domain boundaries and invariants as later milestones define transaction lifecycle, persistence, provider integration, and implementation details.

It is a conceptual domain contract, not a final database schema or API specification. Where a detail is explicitly marked as pending, later milestones must settle it without silently changing the approved decisions.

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

The exact status values and transitions are deliberately deferred to CA-03. The final persistence schema and relationship mapping are deferred to CA-05.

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

The booking's current total is not an authoritative substitute for payment records. Payment attempts, provider references, amounts, statuses, and refunds/reversals require their own transaction records and will be specified in CA-03 and subsequent payment milestones.

Amount and currency representation must avoid floating-point monetary calculations. The final money representation and persistence contract remain to be specified.

### 3.9 Duffel order relationship and provider operations

- A booking may exist before a Duffel order exists.
- A Duffel order is an external resource associated with an internal booking.
- A booking may have multiple provider interaction/operation records, including attempts whose outcomes need reconciliation.
- A booking may have at most one successfully created Duffel order for the intended purchase.
- An uncertain or timed-out order-creation request must be reconciled before any retry that could create another order.
- Provider operation records should preserve the identifiers, request/response outcomes, timestamps, and reconciliation evidence needed to explain what happened.
- Provider-specific structures should not leak into or define the core Booking domain unnecessarily.

The exact provider operation model, idempotency strategy, and order lifecycle are deferred to CA-03 and CA-06.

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

## 4. Persistence and implementation boundaries

The domain contracts above do not yet prescribe the final Appwrite TablesDB schema, indexes, permissions, or API payloads. These belong in the persistence architecture milestone (CA-05).

The implementation must preserve these boundaries:

- The backend is authoritative for customer provisioning, booking ownership, booking persistence, transaction state, provider operations, and customer booking retrieval.
- The mobile application may hold temporary checkout workflow state but cannot authoritatively assign customer ownership or mutate transaction-critical booking fields.
- Client-supplied values are untrusted and must be validated by the backend before transaction-critical operations.
- Database writes and external Duffel operations cannot be assumed to be atomic. Persist operation intent before making external calls, record provider outcomes, and reconcile uncertain results.
- Sensitive passenger/travel-document data requires restricted access, appropriate encryption, masking, retention controls, and protection from logs. Exact implementation is to be designed in the relevant security/persistence work.

## 5. Decisions intentionally deferred

The following are not settled by CA-01 or CA-02 and must be handled in their respective milestones:

| Area | Owning milestone | Open responsibility |
| --- | --- | --- |
| Booking and transaction status machines | CA-03 | Define booking, payment, reservation, and ticket states and legal transitions. |
| Payment and order operation records | CA-03 / BR-06 / BR-07 | Define operation identities, idempotency, uncertain outcomes, and reconciliation. |
| Guest/recovery access | Superseded by CA-01 identity model; secure recovery details remain in CA-03/CA-04 if retained | Do not reintroduce a separate guest customer type without an approved scope change. |
| Persistence schema and indexes | CA-05 | Map the approved domain to Appwrite persistence and permissions. |
| Duffel integration mapping | CA-06 | Define provider resource references, requests, events, and reconciliation. |
| Booking reference format | CA-05 | Define generation, uniqueness, collision handling, and display rules. |
| Booking expiry and abandoned-attempt policy | CA-03 | Define when incomplete bookings expire and how they remain auditable. |
| Customer contact snapshot policy | CA-05 | Decide which customer contact details are snapshotted for historical communication. |
| Post-order cancellation/modification | Booking management | Define a separate management workflow; not part of current V1 implementation. |

## 6. Milestone status

- **CA-01 Customer Identity:** Conceptual contract approved on 2 December 2026.
- **CA-02 Booking Domain:** Conceptual contract approved on 2 December 2026.
- **CA-03 Transaction Lifecycle:** Next milestone; not yet designed or approved.
- **CA-04 Guest Access:** The former guest-versus-registered distinction is superseded by the CA-01 deferred identity model. Any remaining secure access/recovery concerns must be reconciled with that model rather than introducing a separate guest customer type.
- **CA-05 Persistence Architecture:** Pending.
- **CA-06 Provider Integration:** Pending.
- **CA-07 Architecture Consolidation:** Pending.

No application source code or database schema changes are implied by approval of these conceptual contracts.
