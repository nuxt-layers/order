# Order public contract — Booking-facing target facet

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Only the approved Order interfaces consumed by Booking |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/capabilities/order/capability-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/order`.

## Common boundary

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

## Commercial obligation read-back

```ts
type Money = { decimal: string; currency: string }
type Obligation = { ref: Ref; line: Ref; state: string; amount?: Money; quantity?: string; effective: Interval; evidence: readonly Ref[] }
type OrderView = { ref: Ref; state: string; acceptedRevision?: string; obligations: readonly Obligation[] }
interface BookingOrderFacet {
  getOrder(c: Context, input: { id: ID; revision?: string }): Promise<QueryResult<OrderView>>
}
```

order.read plus exact source-authorised disclosure. Accepted current revision, exact linked obligation/line, party, permitted scope, effective period and required evidence; historical acceptance alone does not prove current enforceability. Pending, rejected, cancelled, incompatible revision or unknown is not accepted. Order owns commercial acceptance, amendment and cancellation; Booking consumes scoped evidence, does not create orders, compute fees, issue collections or infer funds. Exact money owner decimal/currency carried without arithmetic. On amendment/cancellation independently read current acceptance before changes; no equivalent of payment proof.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for all durable modes. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Subscription consumption facet v1

Scope: order-acceptance. Normative source: [Order conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/order/capability-record.md). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

```ts
export namespace SubscriptionOrderFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface AcceptedLine { lineId:string; item:Ref; quantity:Decimal; unit:string; termsDigest:string; state:'accepted'|'cancelled'|'pending'|'unknown'; receipt:Ref|null }
export interface Order { order:Ref; buyer:Ref; seller:Ref; confirmation:Ref; acceptance:Ref|null; lines:readonly AcceptedLine[]; state:'accepted'|'closed'|'unaccepted'|'cancelled'|'unknown' }
export interface Service { getOrder(ctx:Context,input:{order:Ref;asOfRevision?:string}):Promise<Result<Order>> }
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

Requires order.read. Read exact acceptance and current line/quantity enforceability, buyer, seller and confirmation; match the subscription terms separately, and preserve pinned historical acceptance. Closed is not proof of payment or entitlement. Pending amendment/cancellation and unresolved evidence cannot authorise conflicting enrolment; order owner retains commercial obligation and remedy.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour. Production availability requires implementation and separate acceptance.



## Pricing compatibility v1 — additive target binding

The authoritative source is Pricing's root CONTRACT.md (target v1); use only its public types and typed service. This section coordinates the approved owner boundary; it is not a release, implementation or change to legacy public shapes. Reference resolution, scope, purpose, actor, deadline and permission are independently qualified before every call; no browser-supplied authority. No consumer price calculation, storage access, synchronous reverse dependency or speculative fallback. Unknown effect reconciles by the original operation identity and stable key; new keys must not be used to hide uncertainty.


Order consumes Pricing CommercialPricingFacetV1.Service from a trusted binding. Preserve existing SubscriptionOrderFacetV1. For a selected seller and exact line set obtain or accept a complete issued firm quote from Pricing, retain quote ID, revision, full digest, canonical selection, expiry, currency, each line and all reservations. verifyQuote with original identity, seller/buyer, selection and digest immediately before commitment; qualified valid=false, missing, partial, expired or mismatched is not approval. Mark Pricing holds committing before the irreversible Order step; report qualified Order completion fact with commitment reference through confirmRedemption, and reconcile unknown outcome before release. On confirmed non-commitment releaseReservation with source evidence, or reverseRedemption for authorised cancellation/return, only as permitted. Partial quantities use allocateAmounts against original immutable line/reference; preserve source amounts, never recalculate. Order owns commercial acceptance, changes, cancellation and commitments; Pricing owns budget, conditions, calculation; Booking/Inventory own capacity. No payment or contractual acceptance is inferred from a quote or hold. Legacy facets and permissions remain unchanged; independent substitutes follow the exact Pricing signatures and uncertainty behaviour.
