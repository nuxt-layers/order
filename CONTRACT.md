# Order public contract

| Status | Value |
|---|---|
| Contract | `Order` version 1 (`1.0.0-target`) |
| Package | `@nuxt-layers/order` |
| State | Target contract: no implementation, release or verification |

Order records the commercial commitment between one buyer and one legal seller: what was proposed, confirmed, accepted, changed, performed, returned, disputed and closed. It also owns purchase and sale framework terms, authority to collect money for its own commitments, and review eligibility for them.

It does **not** price, tax, hold stock or capacity, take payment, invoice, ship, provide services, grant entitlements or approve procedures for another owner. A submitted order is not an accepted order; acceptance, collection authority, dispatch and payment are separate facts.

**Must**, **refuses** and **returns** are mandatory. *Selected* means the host enabled the mode that needs a provider; a selected provider is mandatory for that mode. Headings follow one order: install, settings, host passes, functions, permissions, screens, headless duties, things that will catch you, then behaviour, compatibility and conformance.

## Install

After implementation acceptance, declare `"@nuxt-layers/order": "github:nuxt-layers/order#master"` and commit the resolved lockfile. Target output is compiled ESM with TypeScript declarations, without install scripts.

| Export | Holds | Runs in |
|---|---|---|
| `@nuxt-layers/order` | `composeOrder`, `OrderRuntime`, `OrderService`, port types and every type below except the facets | Server |
| `@nuxt-layers/order/contracts` | Models, inputs, outputs, events, JSON Schemas, permission, setting, error, message and audit declarations | Server and browser; no Node, Nuxt or Vue imports |
| `@nuxt-layers/order/adapters` | Consumer adapters and the compatibility facets | Server |
| `@nuxt-layers/order/migrations` | `migrateOrder` | Server, migration credential |
| `@nuxt-layers/order/testing` | `createOrderSubstitute` and the conformance suite | Test only |
| `@nuxt-layers/order/nuxt` | Optional Nuxt layer: HTTP routes, pages, components, `useOrder` | Nuxt |
| `@nuxt-layers/order/presentation` | Optional Vue components and their prop and event types | Browser |
| `@nuxt-layers/order/capability` | `capability.json` | Any |

No other path is public. Never import private files or read the `order` database schema. Nuxt, Vue, UI and Theme Manager are optional peers used only by presentation.

### Compose once

```ts
import { composeOrder, type OrderBindings } from '@nuxt-layers/order'

export async function startOrder(bindings: OrderBindings) {
  const order = await composeOrder(bindings, { http: false })
  const ready = await order.initialise()
  if (ready.state === 'unavailable') throw new Error(ready.reasons.join(','))
  return order
}
```

```ts
function composeOrder(bindings: OrderBindings, options?: OrderOptions): Promise<OrderRuntime>

interface OrderOptions {
  http?: boolean                  // default false
  managementPresentation?: boolean // default false; requires http, UI and Theme Manager
  buyerPresentation?: boolean      // default false; independent of management
  schema?: string                  // default 'order'
}
interface OrderRuntime {
  service: OrderService
  contextFor(caller: OrderCaller, input?: ContextInput): Promise<OrderContext>
  initialise(): Promise<Readiness>
  tasks: readonly { name: 'expiry'|'work'|'reconcile'|'retention'|'outbox'; every: number; run(): Promise<void> }[] // every: seconds; safe to overlap
  relay(publish: (event: OrderEvent) => Promise<PublishReceipt>, limit?: number): Promise<{ delivered: number; remaining: number }>
  dispatchDueWork(c: OrderContext, input: { dueBefore?: Instant; limit?: number }): Promise<CommandResult<readonly WorkSummary[]>> // order.service-work; claims persisted due work once
  handleSourceEvent(c: OrderContext, event: SourceEvent): Promise<CommandResult<SourceEventReceipt>>
  replayEvents(c: OrderContext, input: { after?: string; aggregate?: Ref; limit?: number }): Promise<QueryResult<Page<OrderEvent>>>
  contributions: OrderContributions // the same value as the static orderContributions export
  shutdown(deadlineMs?: number): Promise<void> // default 30000; stops intake, checkpoints and releases leases
}
interface ContextInput { actingGroupId?: string; purpose?: string; correlationId?: string; deadline?: Instant }
interface Readiness { state: 'ready'|'degraded'|'unavailable'|'unknown'; reasons: string[]; features: Record<string, 'ready'|'disabled'|'unavailable'> }
```

Call `composeOrder` once per installation. It rejects with `OrderCompositionError { port: string; reason: 'missing'|'invalid-shape'|'incompatible' }` when a required binding is absent or malformed. There is no fallback store or provider and no substitute outside `testing`.

With Nuxt, add `extends: ['@nuxt-layers/order/nuxt']`, compose with `{ http: true }` and call `provideOrderRuntime(order)` once. Import, composition, bindings and registration together must stay within 50 lines of capability-specific host code.

Before start-up an operator runs `migrateOrder({ pool: migrationPool, schema: 'order', runtimeRole })`. It applies owner migrations and grants transactionally and is safe to repeat. The runtime pool must not use the migration role.

## Settings

Order declares these to Configuration with owner `order`; Configuration stores, resolves and records changes. Order validates and enforces. Precedence, strongest first: mandatory legal and security constraints, installation limits, tenant policy, organisation or seller narrowing, order type or channel selection. A narrower scope never relaxes a floor. Settings hold no secrets.

Keys follow Configuration's key grammar. Order declares them through `orderContributions.settings`, which the host passes to Configuration's catalogue at composition, at platform, tenant and group scope, server-visible.

| Key | Type and default | Bounds and effect |
|---|---|---|
| `order.enabled-types` | `('sale'\|'purchase')[]`, both | Types that may be created |
| `order.channels` | `Channel[]`, `['direct']` | Each needs a compatible source |
| `order.number-prefix` | string, `ORD` | 1–16 of `A–Z 0–9 -`; new numbers only; numbers are never reused |
| `order.acceptance-mode` | `'manual-seller'\|'policy-qualified'`, `manual-seller` | Automatic acceptance only through a delegated seller service, with identical checks |
| `order.acceptance-rule` | qualified rule `Ref`, none | Required when the acceptance mode is `policy-qualified`; names the Policy definition evaluated before automatic acceptance |
| `order.approval-rules` | `ApprovalRule[]`, `[]` | `{ role: 'buyer'\|'seller'; currency: string; atOrAbove: Decimal; distinctFromProposer: boolean }` |
| `order.payment-profiles` | `('free'\|'credit'\|'authorise-capture'\|'dispatch-capture'\|'immediate-capture')[]`, `[]` | Online profiles need payer, merchant and policy evidence; an accepted order keeps its profile |
| `order.require-reservation` | `('goods'\|'service')[]`, `[]` | Line kinds needing qualified reservation evidence before acceptance |
| `order.proposal-ttl` | minutes, 30 | 1–10080; the earliest source expiry wins |
| `order.draft-ttl` | days, 30 | 1–90; inactive drafts expire |
| `order.pending-ttl` | minutes, 1440 | 1–43200; unaccepted orders and approvals expire |
| `order.cancel-rule`, `order.return-rule`, `order.closure-rule` | qualified rule `Ref`, none; **required** | No blanket windows; statutory rights always prevail |
| `order.framework-enabled` | boolean, `false` | Enables frameworks |
| `order.hold-ttl` | minutes, 30 | 1–1440, never beyond term or quote validity |
| `order.guest-enabled` | boolean, `false` | Accountless buyers |
| `order.guest-link-ttl` | minutes, 1440 | 5–1440 |
| `order.review-enabled` | boolean, `false` | Review invitations |
| `order.review-invitation-ttl` | days, 7 | 1–30 |
| `order.retention-profile`, `order.archive-profile` | qualified `Ref`, none; **required** | No assumed period. Creation refuses when absent |
| `order.provider-mode` | `'native'\|'external-primary'`, `native` | Changes only through `transferAuthority` |
| `order.reconciliation-attempts` | integer, 10 | 1–20 within 24 hours; backoff 5 s–15 min with jitter. Unknown outcomes are never abandoned |
| `order.max-pending-outbox` | integer, 100000 | 1000–100000 per scope; new mutations refuse when full |
| `order.locale`, `order.time-zone` | BCP 47 `en-GB`; IANA `UTC` | Display only; no retroactive conversion |
| `order.performance-proof` | `('goods'\|'service')[]`, `[]` | Line kinds needing qualified source evidence, not manual evidence, to record performance |
| `order.workload-limits`, `order.export-limits` | limit name to integer, the values under *Limits and service levels* | Installation upper bounds; a tenant may only lower them. Never truncates a committed record |
| `order.notifications-enabled` | boolean, `true` | Order notice intents. Does not remove a legally required confirmation |

A missing required value, an invalid value or an unreadable revision disables the affected feature. Changes apply to new proposals; pending work is revalidated; accepted terms stay pinned.

## Host passes

| Binding | Required | Typically provided by | Without it |
|---|---|---|---|
| `installationId` | Yes | Host | Composition refused |
| `database` | Yes | Application PostgreSQL 18, `pg`-compatible pool | `order.storage-unavailable`; no other store |
| `iam` | Yes | IAM Integration (Authentication, Authorisation, Identity) | Protected operations refuse |
| `clock` | Yes | Clock | Time-dependent commands refuse `order.clock-unavailable` |
| `uuid` | Yes | UUID Generator | New records refuse |
| `cryptography` | Yes | Cryptographic | Proposals, invitations and cursors refuse |
| `configuration` | Yes | Configuration | Commands refuse |
| `party` | Yes | Party | Submission and acceptance refuse; reads continue |
| `pricing` | Yes | Pricing | No unqualified price; proposal and acceptance refuse |
| `constraints` | Yes | Legal Compliance and Privacy | Affected legal, disclosure or disposal step refuses |
| `audit` | Yes | Audit | Gated acts refuse `order.audit-required` |
| `errors` | Yes | Error Normalisation | Generic safe error |
| `product` | Catalogue mode | Product | Only bespoke offers |
| `policy` | Where governed policy applies | Policy | Affected acts refuse `order.policy-unavailable` |
| `procedures` | Where policy requires a procedure | Workflow | Those acts refuse `order.approval-required` |
| `documents` | Where terms are published documents | Publisher | Affected proposals refuse |
| `reservations` | Where `order.require-reservation` applies | Inventory, Booking or other capacity owner | Affected acceptance refuses |
| `externalPrimary` | External-primary mode | Integrations | Mode unavailable; native unaffected |
| `scheduler` | No | Scheduler | The host runs `tasks`; with neither, no unattended processing is promised |
| `diagnostics` | No | Logging | Bounded local buffer; readiness degraded |
| `signals` | No | Observability | No signals |
| `notices` | No | Notifications | No notices; status stays readable |
| `exports` | Export mode | Export | Export unavailable |
| `cache` | No | Caching | Read source directly |

Help, Localisation and Error Normalisation take `orderContributions`; Search and Reporting are bound to the source reads; Message Queue takes the outbox through `relay`. None of Search, Reporting, Help, Localisation or Message Queue is a startup dependency. Never enable both `scheduler` dispatch and a host timer for one installation.

```ts
interface OrderBindings {
  installationId: Id
  database: PgPool
  iam: {
    resolveCaller(event: unknown): Promise<OrderCaller | null>
    decide(caller: OrderCaller, action: PermissionName, resource: OrderResource): Promise<AccessDecision>
  }
  clock: { now(): Instant; assurance(): Promise<{ qualified: boolean; evidence?: Ref }> }
  uuid: { generateUuid: typeof import('@nuxt-layers/uuid-generator').generateUuid }
  cryptography: CryptographyPort
  configuration: ConfigurationPort
  party: PartyPort
  pricing: PricingBinding
  constraints: ConstraintPort
  audit: AuditPort
  errors: ErrorPort
  product?: ProductPort
  policy?: PolicyPort
  procedures?: ProcedurePort
  documents?: DocumentPort
  reservations?: readonly ReservationPort[]
  externalPrimary?: ExternalPrimaryPort
  scheduler?: { register(tasks: OrderRuntime['tasks']): Promise<void> }
  diagnostics?: { submit(record: DiagnosticRecord): void }
  signals?: { record(name: string, value: number, attributes: Readonly<Record<string, string>>): void }
  notices?: NoticePort
  exports?: ExportPort
  cache?: CachePort
}
```

```ts
type PermissionName =
  | `order.${'create'|'edit'|'confirm'|'submit'|'approve'|'accept'|'collection'|'collection-use'|'change'|'change-decide'}`
  | `order.${'cancel'|'cancel-decide'|'return'|'return-decide'|'dispute'|'performance'|'correct'|'resolve'|'close'}`
  | `order.${'read'|'history'|'operation-read'|'evidence-read'|'reconcile'|'operate'}`
  | `order.framework-${'create'|'edit'|'approve'|'use'|'read'}`
  | `order.${'review'|'review-verify'|'settings-read'|'settings-manage'|'authority'|'export'|'import'|'rights'|'source-read'|'service-event'|'service-work'}`
interface PgPool {
  connect(): Promise<{ query(text: string, values?: readonly unknown[]): Promise<{ rows: Record<string, unknown>[]; rowCount?: number | null }>; release(): void }>
}
interface ApprovalRule { role: 'buyer'|'seller'; currency: string; atOrAbove: Decimal; distinctFromProposer: boolean }
interface DiagnosticRecord { event: `order.${string}`; level: 'info'|'warning'|'error'|'critical'; correlationId: string; attributes: Readonly<Record<string, string|number|boolean>> }
interface AuditAssertion {
  eventId: Id; action: `order.${string}`; actor: Ref; assurance?: Assurance; target: Ref; targetRevision: number
  before?: Readonly<Record<string, string|number|boolean>>; after?: Readonly<Record<string, string|number|boolean>>
  refs: readonly Ref[]; reasonCode?: string; outcome: 'committed'|'refused'|'unknown'; certainty: Certainty
  at: Instant; correlationId: string; retention: Ref
}
declare class OrderCompositionError extends Error { port: string; reason: 'missing'|'invalid-shape'|'incompatible' }
interface OrderContributions {
  permissions: readonly { id: PermissionName; name: string; resourceType: OrderResource['type']; effect: 'view'|'change'; risk: 'low'|'medium'|'high'|'critical'; description: string; guest: boolean }[]
  settings: readonly import('@nuxt-layers/configuration').ConfigurationSettingDeclaration[]
  events: readonly `order.${string}`[]
  auditActions: readonly `order.${string}`[]
  errors: readonly { code: OrderErrorCode; category: OrderError['category']; messageKey: string; retry: OrderError['retry'] }[]
  messages: Readonly<Record<string, string>>                        // en-GB
  help: readonly { id: `order.${string}`; topic: string; contexts: readonly string[] }[]
}
```

`contracts` exports `orderContributions: OrderContributions` as static data, so a host registers settings and permissions before composing Order. `runtime.contributions` is the same value. Reporting and Search are bound by the host to `readReportFacts` and `readDiscovery`.

`resolveCaller` and `decide` follow the platform shapes `{ tenantId, subjectId | null, assurance }` and `{ allowed, reason }`. Order adds only the members below. A missing, failed or ambiguous decision is a denial.

```ts
interface OrderCaller {
  tenantId: string; subjectId: string | null; assurance: Assurance
  kind: 'person'|'service'|'guest'|'break-glass'
  ownerGroupId: string; sessionId?: string; delegation?: Ref
  service?: { id: string; audience: string }
  guest?: { orderId: Id; purpose: string; expiresAt: Instant }
}
interface Assurance { level: string; phishingResistant: boolean; authenticatedAt?: Instant; expiresAt?: Instant }
interface OrderResource { owner: 'order'; type: 'order'|'order.framework'|'order.settings'; id?: Id; scope: Scope; facts: Readonly<Record<string, string|number|boolean>> }
type AccessDecision = { allowed: boolean; reason: string; validUntil?: Instant; stepUp?: Assurance }
```

### Provider ports

Ports state what Order needs. The host binds them to the providers' public operations; an adapter may convert shapes but must not add authority, invent facts or take over either owner's rules. Every port call carries `PortCall`; every port returns `PortResult`.

```ts
interface PortCall { scope: Scope; actor: Ref; purpose: string; correlationId: string; deadline: Instant; signal?: AbortSignal }
type PortResult<T> =
  | { status: 'verified'; value: T; revision: string; observedAt: Instant; validUntil: Instant }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type Port<T> = Promise<PortResult<T>>

interface PartyPort {
  getSnapshot(c: PortCall, i: { party: Ref; purpose: 'display'|'transaction'; asOf: Instant }):
    Port<{ party: Ref; kind: 'person'|'organisation'; usable: boolean; fields: Readonly<Record<string, string>>; digest: string }>
  checkRepresentation(c: PortCall, i: { principal: Ref; representative: Ref; action: string; resource: Ref; asOf: Instant }):
    Port<{ permitted: boolean; mandate: Ref | null }>
}
interface PricingBinding {
  service: import('@nuxt-layers/pricing').CommercialPricingFacetV1.Service
  contextFor(c: PortCall): import('@nuxt-layers/pricing').Caller // Pricing's own trusted caller for this scope and purpose
}
interface ProductPort {
  getOrderableItem(c: PortCall, i: { item: Ref; unit: string; quantity?: Decimal }):
    Port<{ item: Ref; description: string; unit: string; increment: Decimal; indivisible: boolean; usable: boolean; bundle?: Ref }>
}
interface ConstraintPort {
  qualify(c: PortCall, i: { subject: Ref; action: string; facts: Readonly<Record<string, string>>; asOf: Instant }):
    Port<{ result: 'permitted'|'restricted'|'not-applicable'|'unknown'; notices: readonly Ref[]; acknowledgements: readonly string[]; holds: readonly Ref[]; retention: readonly Ref[] }>
}
interface PolicyPort {
  evaluate(c: PortCall, i: { definition: Ref; facts: Readonly<Record<string, string|boolean|readonly string[]>>; operation: Ref }):
    Port<{ outcome: 'permitted'|'denied'|'conditional'|'not-applicable'|'unknown'; requiredProcedures: readonly Ref[]; revisions: readonly Ref[] }>
}
interface ProcedurePort { outcome(c: PortCall, i: { procedure: Ref; subject: Ref; digest: string }): Port<{ disposition: 'approved'|'rejected'|'pending'|'not-required'; evidence?: Ref }> }
interface DocumentPort { getRevision(c: PortCall, i: { document: Ref }): Port<{ document: Ref; digest: string; locale: string; published: boolean }> }
interface ReservationPort { owner: string; read(c: PortCall, i: { reservation: Ref; subject: Ref }): Port<{ state: 'held'|'confirmed'|'released'|'expired'; lines: readonly { lineId: string; quantity: Decimal; unit: string }[] }> }
interface ExternalPrimaryPort {
  capabilities(c: PortCall): Port<{ idempotent: boolean; readBack: boolean; history: boolean; frameworks: boolean; export: boolean }>
  submit(c: PortCall, i: { operation: Ref; action: string; payload: unknown; epoch: number }): Port<{ outcome: 'committed'|'rejected'|'pending'|'unknown'; external?: Ref }>
  read(c: PortCall, i: { operation: Ref }): Port<{ outcome: 'committed'|'rejected'|'pending'|'unknown'; external?: Ref }>
}
interface CryptographyPort {
  randomProof(c: PortCall): Port<string>                                   // at least 256 secure bits
  digest(c: PortCall, i: { canonical: Uint8Array; purpose: string }): Port<string>
}
interface ConfigurationPort {
  resolve(c: PortCall, i: { keys: readonly string[] }): Port<{ values: Readonly<Record<string, unknown>> }>
  change(c: PortCall, i: { key: string; value: unknown; expectedRevision: string; idempotencyKey: string }): Port<{ receipt: Ref }>
}
interface AuditPort { submit(c: PortCall, assertion: AuditAssertion): Port<{ receipt: Ref }> } // verified only after durable custody
interface ErrorPort { normalise(code: OrderErrorCode, context: { outcome: 'rejected'|'unknown'; field?: string; correlationId: string }): OrderError }
interface NoticePort { submit(c: PortCall, i: { purpose: string; recipient: Ref; template: string; parameters: Readonly<Record<string, string>>; idempotencyKey: string }): Port<{ receipt: Ref }> }
interface ExportPort { generate(c: PortCall, i: { format: 'json'|'csv'; records: AsyncIterable<unknown>; purpose: string }): Port<{ file: Ref; expiresAt: Instant }> }
interface CachePort { get(key: string): Promise<unknown>; set(key: string, value: unknown, ttlSeconds: number): Promise<void>; invalidate(prefix: string): Promise<void> }
```

The `policy` port binds to Policy's `evaluatePolicy`. Order registers no policy definition of its own: the definition is the one named by the applicable `order.*-rule` setting and owned by whoever registered it. The adapter passes the exact scope, typed facts and operation reference, and maps the definition's declared outcomes onto `outcome`; an unmapped, stale or indeterminate result is `unknown` and refuses the act. The calling workload needs Policy's evaluation permission and authority to disclose each fact.

## Client and server functions

### Common types

```ts
type Id = string            // Order-owned identifiers: canonical lowercase UUID
type Instant = string       // UTC, RFC 3339, millisecond precision
type LocalDate = string     // YYYY-MM-DD
type Decimal = string       // exact decimal; never a binary float
type Scope = { installationId: string; tenantId: string; ownerGroupId: string }
interface Ref { owner: string; type: string; id: string; scope: Scope; revision?: string }
interface Money { amount: Decimal; currency: string }   // ISO 4217 code and Pricing's scale
interface Quantity { value: Decimal; unit: string }     // UN/CEFACT Rec 20 or the Product unit code

interface OrderContext { readonly scope: Scope; readonly actor: Ref; readonly purpose: string; readonly correlationId: string; readonly deadline: Instant }
interface Command { idempotencyKey: string; expectedRevision?: number; reason?: string }
type Versioned = Command & { expectedRevision: number }
interface PageQuery { limit?: number; cursor?: string }  // default 25, maximum 100
interface Page<T> { items: readonly T[]; cursor: string | null; asOf: Instant; completeness: 'complete'|'partial'|'unknown'; sources: readonly SourceState[] }
interface SourceState { source: string; state: 'current'|'stale'|'unavailable'|'unknown'; asOf?: Instant; missing?: readonly string[] }

type CommandResult<T> =
  | { state: 'committed'; operationId: Id; disposition: string; resource: { type: string; id: Id; revision: number }; value: T; recordedAt: Instant; effectiveAt: Instant; next: readonly string[] }
  | { state: 'not-committed'; operationId: Id; error: OrderError }
  | { state: 'pending'; operationId: Id; resource?: { type: string; id: Id; revision: number }; next: readonly string[] }
  | { state: 'unknown'; operationId: Id; error: OrderError }
type QueryResult<T> =
  | { state: 'ok'; value: T; asOf: Instant }
  | { state: 'refused'|'unavailable'|'unknown'; error: OrderError }
```

An `OrderContext` comes only from `contextFor` with a caller from `resolveCaller` or a verified workload. Client-supplied actor, scope, price or provider results are never trusted. `next` lists operation names the caller may try; it grants nothing.

### Models

```ts
type OrderType = 'sale'|'purchase'
type Channel = 'direct'|'catalogue'|'checkout'|'marketplace'|'edi'|'import'
type Phase = 'draft'|'submitted'|'awaiting-approval'|'accepted'|'rejected'|'expired'|'cancelled'|'closed'
type Certainty = 'confirmed'|'pending'|'stale'|'contradictory'|'unavailable'|'unknown'
type FinancialState = 'not-requested'|'pending'|'authorised'|'captured'|'refunded'|'reversed'|'disputed'|'unavailable'|'unknown'

interface PartyRole { party: Ref; role: 'buyer'|'seller'|'payer'|'recipient'; representative?: Ref; snapshot?: { fields: Readonly<Record<string, string>>; digest: string; asOf: Instant } }
interface DeliveryTerms { destination?: Ref; window?: { start: Instant; end: Instant; timeZone: string }; dueDate?: LocalDate }
interface Instalment { instalmentId: Id; quantity: Decimal; due?: LocalDate; delivery?: DeliveryTerms }
interface Correlation {
  checkout?: Ref; attemptKey?: string
  basket?: { preparationId: string; lines: readonly { sourceLine: string; lineId: string; lineVersion: number }[] }
  marketplace?: { venue: Ref; listings: readonly { sourceLine: string; listing: Ref }[] }
  external?: readonly Ref[]
}

interface LineInput {
  lineId?: Id; sourceLine: string; kind: 'goods'|'service'
  item: Ref                       // Product item or variant, or a seller-issued bespoke offer
  bundle?: Ref; description: string; quantity: Quantity
  instalments?: readonly { quantity: Decimal; due?: LocalDate; delivery?: DeliveryTerms }[]
  delivery?: DeliveryTerms; terms?: readonly Ref[]
}
interface Amounts { subtotal: Money; discount: Money; mandatoryFees: Money; net: Money; tax: Money; total: Money }
interface LineSnapshot extends Omit<LineInput, 'instalments'|'lineId'> {
  lineId: Id; revision: number; indivisible: boolean
  unitPrice: Money | null; amounts: Amounts; priceRevision: Ref
  instalments: readonly Instalment[]; supersedes?: Id
}
interface LineBalance {
  lineId: Id; unit: string
  committed: Decimal; cancelled: Decimal; performed: Decimal; returned: Decimal; disputed: Decimal; outstanding: Decimal
}                                 // outstanding = committed - cancelled - performed; never negative
interface Assent { assentId: Id; role: 'buyer'|'seller'; actor: Ref; digest: string; at: Instant; method: string; expiresAt?: Instant; notices: readonly Ref[]; acknowledgements: readonly string[] }
interface Approval { approvalId: Id; role: 'buyer'|'seller'; actor: Ref; digest: string; decision: 'approved'|'rejected'|'returned'; at: Instant; expiresAt?: Instant; evidence: readonly Ref[] }
interface Proposal {
  revision: number; digest: string; quote: Ref; quoteDigest: string
  seller: Ref; currency: string; lines: readonly LineSnapshot[]; amounts: Amounts
  terms: readonly Ref[]; paymentProfile: string; validUntil: Instant
  notices: readonly Ref[]; requiredAcknowledgements: readonly string[]
  framework?: { frameworkId: Id; termRevision: number; holdId: Id }
}
interface OrderSummary {
  orderId: Id; revision: number; number: string | null; type: OrderType; channel: Channel
  phase: Phase; currency: string; total: Money | null; seller: Ref; buyer: Ref
  fulfilment: 'none'|'partial'|'fulfilled'|'disputed'|'unknown'; financial: FinancialState
  openCases: number; dueAt?: Instant; createdAt: Instant; updatedAt: Instant; acceptedAt?: Instant
}
interface OrderView extends OrderSummary {
  scope: Scope; parties: readonly PartyRole[]; buyerReference?: string; division?: Ref; correlation: Correlation
  proposal?: Proposal                 // current unaccepted proposal
  accepted?: { original: Proposal; current: Proposal }
  balances: readonly LineBalance[]
  assents: readonly Assent[]; approvals: readonly Approval[]
  confirmation?: { assentId: Id; digest: string }
  evidence: readonly EvidenceRecord[]
  redacted: readonly string[]         // field paths withheld from this caller
  discarded?: true
}
interface EvidenceRecord {
  evidenceId: Id; kind: 'performance'|'delivery'|'receipt'|'service'|'condition'|'financial'|'reservation'|'manual'
  source: Ref; lineId?: Id; instalmentId?: Id; quantity?: Quantity; occurredAt: Instant; recordedAt: Instant
  certainty: Certainty; reverses?: Id; restricted?: true
}
type CaseKind = 'amendment'|'cancellation'|'return'|'dispute'|'exception'
type CaseState = 'pending'|'approved'|'declined'|'withdrawn'|'expired'|'awaiting-source'|'resolved'|'residual'
interface CaseView {
  caseId: Id; orderId: Id; kind: CaseKind; state: CaseState; revision: number; basisRevision: number; digest: string
  lines: readonly { lineId: Id; requested: Decimal; approved?: Decimal; confirmed?: Decimal }[]
  proposed?: Proposal; remedy?: Remedy; reasonCode: string; evidence: readonly Ref[]
  initiator: Ref; assignee?: Ref; deadline?: Instant
  intents: readonly { owner: string; kind: 'release'|'credit'|'refund'|'compensation'|'return-movement'|'replacement'; reference?: Ref; state: Certainty }[]
  residual?: { owner: Ref; followUp: string }
  decisions: readonly { actor: Ref; decision: string; at: Instant }[]
}
type Remedy = 'refund'|'replacement'|'repair'|'credit'|'rejection'
interface CollectionGrantView {
  grantId: Id; orderId: Id; proposalRevision: number
  action: 'authorise'|'capture'|'void'|'cancel'|'refund'; immediate?: true
  maximum: Money; payer: Ref; merchant: Ref; operation: string; expiresAt: Instant
  restrictions: readonly string[]; state: 'issued'|'consumed'|'revoked'|'expired'|'uncertain'|'reconciled'
  evidence: readonly Ref[]
}
interface FrameworkTerms {
  buyer: Ref; seller: Ref; procuringOrganisations: readonly Ref[]; document?: Ref; termsDigest: string
  effective: { from: Instant; to: Instant }          // end exclusive
  currency?: string
  eligible: readonly { item: Ref; unit: string; minQuantity?: Decimal; maxQuantity?: Decimal }[]
  ceilings: readonly { dimension: { kind: 'quantity'; unit: string; item?: Ref } | { kind: 'value'; currency: string }; limit: Decimal; period?: 'total'|'month'|'quarter'|'year' }[] // at least one
  schedules?: readonly Ref[]; priceRules?: readonly Ref[]
  restoreCapacityOnCancellation: boolean             // default false
}
interface FrameworkView {
  frameworkId: Id; revision: number; scope: Scope
  state: 'draft'|'proposed'|'active'|'withdrawn'|'expired'|'rejected'
  current?: { termRevision: number; terms: FrameworkTerms }
  proposed?: { termRevision: number; terms: FrameworkTerms; assents: readonly Assent[] }
  usage: readonly { ceiling: number; committed: Decimal; held: Decimal; remaining: Decimal }[]
}
interface CallOffView { holdId: Id; frameworkId: Id; termRevision: number; orderId: Id; proposalRevision: number; amounts: readonly { ceiling: number; value: Decimal }[]; state: 'held'|'consumed'|'released'|'uncertain'; expiresAt: Instant }
interface ReviewInvitationView { invitationId: Id; orderId: Id; lineId: Id; state: 'issued'|'revoked'|'expired'|'redeemed'|'unknown'; expiresAt: Instant; sequence: number; token?: string } // token: first issue response only
interface HistoryEntry { revision: number; phase: Phase; change: string; actor?: Ref; at: Instant; effectiveAt: Instant; proposal?: Proposal; reasonCode?: string }
```

Orders hold 1–500 lines at submission, at most 100 instalments per line, instalments summing to the committed quantity. A quantity is positive, at most 18 significant digits and 6 decimal places, integral for indivisible units. Order verifies Pricing's line and total arithmetic; it never calculates a price, tax or conversion. Free orders carry explicit zero and no payment authority. One seller and one currency per order. Labels and references are at most 256 characters, reasons 2,000.

### `OrderService`

Every method takes the trusted context and one input. `orderId` is a member of every `/orders/:id` input. HTTP paths are under `/api/order/v1`.

```ts
type C<T> = Promise<CommandResult<T>>
type Q<T> = Promise<QueryResult<T>>

interface OrderService {
  // Proposal and acceptance
  createOrder(c: OrderContext, i: Command & { type: OrderType; channel: Channel; buyer?: Ref; seller?: Ref; currency?: string; lines?: readonly LineInput[]; buyerReference?: string; division?: Ref; correlation?: Correlation }): C<OrderView>
  updateDraft(c: OrderContext, i: Versioned & { orderId: Id; buyer?: Ref; seller?: Ref; payer?: Ref; recipients?: readonly Ref[]; currency?: string; lines?: readonly LineInput[]; buyerReference?: string; division?: Ref }): C<OrderView>
  discardDraft(c: OrderContext, i: Versioned & { orderId: Id }): C<null>
  prepareProposal(c: OrderContext, i: Versioned & { orderId: Id; quote: Ref; quoteDigest: string; terms: readonly Ref[]; paymentProfile: string; delivery?: DeliveryTerms; frameworkHold?: Id }): C<Proposal>
  confirmProposal(c: OrderContext, i: Versioned & { orderId: Id; digest: string; acknowledgements: readonly string[]; locale: string; evidence: readonly Ref[] }): C<Assent>
  submitOrder(c: OrderContext, i: Versioned & { orderId: Id; assentId: Id; approvals?: readonly Ref[]; reservations?: readonly Ref[] }): C<OrderView>
  submitConfirmedOrder(c: OrderContext, i: Command & { proposal: ConfirmedProposal }): C<OrderView>
  approveOrder(c: OrderContext, i: Versioned & { orderId: Id; role: 'buyer'|'seller'; digest: string; evidence: readonly Ref[] }): C<Approval>
  returnOrder(c: OrderContext, i: Versioned & { orderId: Id; reason: string }): C<OrderView>
  acceptOrder(c: OrderContext, i: Versioned & { orderId: Id; digest: string; reservations?: readonly Ref[]; evidence: readonly Ref[] }): C<OrderView>
  rejectOrder(c: OrderContext, i: Versioned & { orderId: Id; reasonCode: string; reason?: string }): C<OrderView>

  // Collection authority
  issueCollectionGrant(c: OrderContext, i: Versioned & { orderId: Id; action: CollectionGrantView['action']; amount: Money; payer: Ref; merchant: Ref; operation: string; immediate?: true; evidence: readonly Ref[] }): C<CollectionGrantView>
  qualifyCollectionGrant(c: OrderContext, i: Command & { grantId: Id; operation: string; action: CollectionGrantView['action']; amount: Money; payer: Ref; merchant: Ref; sourceRevision: number }): C<CollectionGrantView>
  reconcileCollectionGrant(c: OrderContext, i: Command & { grantId: Id; receipt: Ref }): C<CollectionGrantView>
  revokeCollectionGrant(c: OrderContext, i: Command & { grantId: Id; reason: string }): C<CollectionGrantView>
  getCollectionGrant(c: OrderContext, i: { grantId: Id }): Q<CollectionGrantView>

  // Change, cancellation, performance and cases
  proposeAmendment(c: OrderContext, i: Versioned & { orderId: Id; lines: readonly LineInput[]; removed?: readonly Id[]; quote: Ref; quoteDigest: string; terms: readonly Ref[]; delivery?: DeliveryTerms; reason: string }): C<CaseView>
  decideAmendment(c: OrderContext, i: Versioned & { orderId: Id; caseId: Id; decision: 'accept'|'reject'|'withdraw'; digest: string; evidence: readonly Ref[] }): C<OrderView>
  requestCancellation(c: OrderContext, i: Versioned & { orderId: Id; lines?: readonly { lineId: Id; quantity: Decimal }[]; basis: 'withdrawal'|'terms'|'statutory'|'agreement'|'breach'; reason: string; evidence: readonly Ref[] }): C<CaseView>
  decideCancellation(c: OrderContext, i: Versioned & { orderId: Id; caseId: Id; decision: 'approve'|'deny'|'withdraw'; evidence: readonly Ref[] }): C<CaseView>
  recordPerformance(c: OrderContext, i: Versioned & { orderId: Id; evidence: Omit<EvidenceRecord, 'evidenceId'|'recordedAt'> & { lineId: Id; quantity: Quantity } }): C<OrderView>
  requestReturn(c: OrderContext, i: Versioned & { orderId: Id; lines: readonly { lineId: Id; quantity: Decimal }[]; remedy: Remedy; reasonCode: string; reason?: string; evidence: readonly Ref[] }): C<CaseView>
  decideReturn(c: OrderContext, i: Versioned & { orderId: Id; caseId: Id; decision: 'approve'|'decline'|'withdraw'; remedy?: Remedy; basis: string; evidence: readonly Ref[] }): C<CaseView>
  recordRemedy(c: OrderContext, i: Versioned & { orderId: Id; caseId: Id; receipt: Ref; kind: 'receipt'|'repair'|'replacement'|'refund'|'credit'|'dispute'; quantity?: Quantity; amount?: Money }): C<CaseView>
  openDispute(c: OrderContext, i: Versioned & { orderId: Id; lines?: readonly Id[]; reasonCode: string; reason?: string; evidence: readonly Ref[] }): C<CaseView>
  resolveCase(c: OrderContext, i: Versioned & { orderId: Id; caseId: Id; decision: string; evidence: readonly Ref[]; corrections?: readonly Ref[]; residual?: { owner: Ref; followUp: string }; escalateTo?: Ref }): C<CaseView>
  correctEvidence(c: OrderContext, i: Versioned & { orderId: Id; supersedes: Id; replacement?: Omit<EvidenceRecord, 'evidenceId'|'recordedAt'>; reason: string }): C<OrderView>
  closeOrder(c: OrderContext, i: Versioned & { orderId: Id; reason: string; acknowledgement?: Ref; residuals?: readonly { caseId: Id; owner: Ref; followUp: string }[] }): C<OrderView>

  // Queries
  getOrder(c: OrderContext, i: { orderId: Id; asOfRevision?: number }): Q<OrderView>
  listOrders(c: OrderContext, i: OrderFilter & PageQuery): Q<Page<OrderSummary>>
  getOrderHistory(c: OrderContext, i: PageQuery & { orderId: Id; from?: Instant; to?: Instant }): Q<Page<HistoryEntry>>
  listCases(c: OrderContext, i: PageQuery & { orderId: Id; kind?: CaseKind; state?: CaseState }): Q<Page<CaseView>>
  getCase(c: OrderContext, i: { orderId: Id; caseId: Id }): Q<CaseView>
  getOperation(c: OrderContext, i: { operationId: Id }): Q<CommandResult<unknown>>
  getSubmission(c: OrderContext, i: { attemptKey: string }): Q<CommandResult<OrderView>>
  listExceptions(c: OrderContext, i: PageQuery & { kind?: string; state?: string; olderThan?: Instant }): Q<Page<CaseView | WorkSummary>>
  reconcileOrder(c: OrderContext, i: Command & { orderId: Id; operationId?: Id; sources?: readonly Ref[] }): C<OrderView>

  // Frameworks
  createFramework(c: OrderContext, i: Command & { terms: FrameworkTerms }): C<FrameworkView>
  reviseFramework(c: OrderContext, i: Versioned & { frameworkId: Id; terms: FrameworkTerms; submit?: boolean }): C<FrameworkView>
  activateFrameworkRevision(c: OrderContext, i: Versioned & { frameworkId: Id; termsDigest: string; assent: { role: 'buyer'|'seller'; evidence: readonly Ref[] }; approvals?: readonly Ref[] }): C<FrameworkView>
  withdrawFramework(c: OrderContext, i: Versioned & { frameworkId: Id; effectiveAt: Instant; reason: string }): C<FrameworkView>
  reserveCallOff(c: OrderContext, i: Command & { frameworkId: Id; termRevision: number; orderId: Id; proposalRevision: number; amounts: CallOffView['amounts']; expiresAt: Instant }): C<CallOffView>
  releaseCallOff(c: OrderContext, i: Command & { frameworkId: Id; holdId: Id; reason: string }): C<CallOffView>
  getFramework(c: OrderContext, i: { frameworkId: Id }): Q<FrameworkView>
  listFrameworks(c: OrderContext, i: PageQuery & { party?: Ref; state?: FrameworkView['state'] }): Q<Page<FrameworkView>>

  // Review eligibility
  issueReviewInvitation(c: OrderContext, i: Command & { orderId: Id; lineId: Id; recipient: Ref; evidence: readonly Ref[] }): C<ReviewInvitationView>
  revokeReviewInvitation(c: OrderContext, i: Command & { invitationId: Id; reason: string }): C<ReviewInvitationView>
  qualifyReviewInvitation(c: OrderContext, i: { token: string; use: 'redeem'|'guest-access' }): Q<QualifiedPurchaseInvitation>  // never consumes
  getPurchaseExperience(c: OrderContext, i: { orderId: Id; lineId: Id; principalId: string }): Q<PurchaseExperience>

  // Administration, operations and exchange
  getSettings(c: OrderContext, i: {}): Q<{ values: Readonly<Record<string, unknown>>; sources: Readonly<Record<string, string>>; revision: string }>
  changeSettings(c: OrderContext, i: Command & { key: string; value: unknown; configurationRevision: string }): C<{ receipt: Ref }>
  getHealth(c: OrderContext, i: {}): Q<Health>
  listWork(c: OrderContext, i: PageQuery & { state?: WorkSummary['state'] }): Q<Page<WorkSummary>>
  runWork(c: OrderContext, i: Command & { jobId: Id }): C<WorkSummary>
  resolveWork(c: OrderContext, i: Command & { jobId: Id; resolution: 'retry'|'cancel'|'resolve'; reason: string; operationId?: Id }): C<WorkSummary>
  applyRightsDisposition(c: OrderContext, i: Command & { instruction: Ref; kind: 'access'|'restrict'|'correct'|'erase'|'release'; subject: Ref }): C<{ records: readonly { record: Ref; outcome: 'completed'|'blocked'|'partial'|'unknown'; basis?: string }[] }>
  exportOrders(c: OrderContext, i: Command & { filter: OrderFilter; format: 'json'|'csv'; fields?: readonly string[]; purpose: string }): C<Job>
  getExport(c: OrderContext, i: { jobId: Id }): Q<Job>
  cancelExport(c: OrderContext, i: Command & { jobId: Id }): C<Job>
  importOrders(c: OrderContext, i: Command & { mode: 'draft'|'historic-migration'; source: Ref; authority?: Ref; envelope: ImportEnvelope; dryRun: boolean }): C<Job>
  getImport(c: OrderContext, i: { jobId: Id }): Q<Job>
  transferAuthority(c: OrderContext, i: Command & { from: 'native'|Ref; to: 'native'|Ref; epoch: number; manifestDigest: string; approval: Ref; evidence: readonly Ref[] }): C<{ epoch: number; state: 'pending'|'fenced'|'activated' }>
  readReportFacts(c: OrderContext, i: SourceRead): Q<Page<ReportFact>>
  readDiscovery(c: OrderContext, i: SourceRead): Q<Page<DiscoveryRecord>>
  executeBatch(c: OrderContext, i: { items: readonly { operation: keyof OrderService; input: Command }[] }): Promise<readonly CommandResult<unknown>[]>
}

interface ConfirmedProposal {
  attemptKey: string; seller: Ref; buyer: Ref; payer?: Ref; recipients?: readonly Ref[]
  type: OrderType; channel: Channel; currency: string; lines: readonly LineInput[]
  quote: Ref; quoteDigest: string; terms: readonly Ref[]; paymentProfile: string; total: Money
  confirmation: { digest: string; actor: Ref; representation?: Ref; at: Instant; locale: string; acknowledgements: readonly string[]; evidence: readonly Ref[] }
  approvals?: readonly Ref[]; reservations?: readonly Ref[]; frameworkHold?: Id; correlation: Correlation; validUntil: Instant
}
interface OrderFilter {
  number?: string; externalCorrelation?: Ref; checkout?: Ref; buyer?: Ref; seller?: Ref; party?: Ref; channel?: Channel; type?: OrderType
  phase?: readonly Phase[]; fulfilment?: OrderSummary['fulfilment']; caseKind?: CaseKind; approvalPending?: 'buyer'|'seller'; dueBefore?: Instant
  item?: Ref; from?: Instant; to?: Instant; frameworkId?: Id; currency?: string; text?: string   // text: number, title and item labels only
  sort?: 'updated'|'created'|'accepted'|'due'|'number'|'status'; direction?: 'asc'|'desc'          // default updated desc
}
interface QualifiedPurchaseInvitation {
  invitationId: Id; orderId: Id; lineId: Id; item: Ref; seller: Ref
  recipient: { kind: 'principal'; principalId: string } | { kind: 'guest'; party: Ref }
  expiresAt: Instant; sequence: number; revoked: boolean; evidence: Ref
}
interface PurchaseExperience { orderId: Id; lineId: Id; item: Ref; principalId: string; kind: 'purchase'|'service'; state: 'completed'|'cancelled'|'reversed'|'incomplete'; occurredAt?: Instant; evidence: Ref }
interface WorkSummary { jobId: Id; kind: string; state: Job['state']; dueAt?: Instant; attempts: number; code?: OrderErrorCode; operationId?: Id }
interface Job { jobId: Id; state: 'accepted'|'pending'|'running'|'completed'|'failed'|'cancelled'|'unknown'; items?: readonly ImportItem[]; file?: { reference: Ref; expiresAt: Instant }; completeness?: 'complete'|'partial' }
interface ImportEnvelope { schemaVersion: 1; records: readonly { sourceId: string; record: unknown }[] }
interface ImportItem { sourceId: string; outcome: 'accepted'|'rejected'|'duplicate'|'quarantined'|'unknown'; orderId?: Id; code?: OrderErrorCode }
interface Health { live: boolean; readiness: Readiness; schemaVersion: number; authorityEpoch: number; unknownOperations: number; oldestPendingAt?: Instant; outboxDepth: number; outboxOldestAt?: Instant; exhaustedWork: number }
interface SourceRead extends PageQuery { since?: Instant; fields?: readonly string[]; snapshot?: string }
interface ReportFact { source: Ref; measure: 'orders'|'lines'|'commitment'|'amendment'|'cancellation'|'obligation'|'timeliness'|'returns'|'disputes'|'framework-usage'|'approval-delay'|'reconciliation'; value: Decimal; currency?: string; unit?: string; dimensions: Readonly<Record<string, string>>; effectiveDate: LocalDate; recordedAt: Instant }
interface DiscoveryRecord { source: Ref; number: string | null; labels: readonly string[]; phase: Phase; date: LocalDate; classification: string; withdrawn?: true }
interface SourceEvent { eventId: string; type: string; schemaVersion: number; source: Ref; sequence?: number; occurredAt: Instant; payload: unknown; proof?: Ref }
interface SourceEventReceipt { eventId: string; disposition: 'applied'|'duplicate'|'stale'|'quarantined' }
type PublishReceipt = { status: 'accepted'; receipt: string } | { status: 'refused'|'unknown' }
```

### HTTP

Present only with `http: true`. Server-side code derives caller and scope; a request body never supplies them. Commands require `Idempotency-Key`; versioned commands require `If-Match`, the decimal revision in quotes. The body is the typed input without `idempotencyKey`, `expectedRevision` and path identifiers. Cookie-authenticated mutations need origin and anti-CSRF checks. Responses are `private, no-store` and use `no-referrer`.

| Method and path | Operation |
|---|---|
| `POST /orders`; `GET /orders`; `GET /orders/:id` | `createOrder`; `listOrders`; `getOrder` |
| `PATCH /orders/:id/draft`; `POST /orders/:id/discard` | `updateDraft`; `discardDraft` |
| `POST /orders/:id/prepare`, `/confirm`, `/submit` | `prepareProposal`, `confirmProposal`, `submitOrder` |
| `POST /submissions`; `GET /submissions?attemptKey=` | `submitConfirmedOrder`; `getSubmission` |
| `POST /orders/:id/approval`, `/return-for-correction`, `/accept`, `/reject` | `approveOrder`, `returnOrder`, `acceptOrder`, `rejectOrder` |
| `POST /orders/:id/collection-grants` | `issueCollectionGrant` |
| `GET /collection-grants/:grant`; `POST /collection-grants/:grant/qualify`, `/reconcile`, `/revoke` | `getCollectionGrant`; `qualifyCollectionGrant`, `reconcileCollectionGrant`, `revokeCollectionGrant` |
| `POST /orders/:id/amendments`; `POST /orders/:id/cases/:case/amendment-decision` | `proposeAmendment`; `decideAmendment` |
| `POST /orders/:id/cancellations`; `POST /orders/:id/cases/:case/cancellation-decision` | `requestCancellation`; `decideCancellation` |
| `POST /orders/:id/performance`, `/returns`, `/disputes` | `recordPerformance`, `requestReturn`, `openDispute` |
| `POST /orders/:id/cases/:case/return-decision`, `/remedy`, `/resolve` | `decideReturn`, `recordRemedy`, `resolveCase` |
| `POST /orders/:id/evidence-corrections`, `/close`, `/reconcile` | `correctEvidence`, `closeOrder`, `reconcileOrder` |
| `GET /orders/:id/history`, `/cases`, `/cases/:case` | `getOrderHistory`, `listCases`, `getCase` |
| `GET /operations/:op`; `GET /exceptions` | `getOperation`; `listExceptions` |
| `POST /frameworks`; `GET /frameworks`; `GET /frameworks/:framework`; `PATCH /frameworks/:framework` | `createFramework`; `listFrameworks`; `getFramework`; `reviseFramework` |
| `POST /frameworks/:framework/activate`, `/withdraw`, `/holds`, `/holds/:hold/release` | `activateFrameworkRevision`, `withdrawFramework`, `reserveCallOff`, `releaseCallOff` |
| `POST /orders/:id/review-invitations`; `POST /review-invitations/:invite/revoke`; `POST /review-invitations/qualify` | `issueReviewInvitation`; `revokeReviewInvitation`; `qualifyReviewInvitation` |
| `GET /settings`; `PATCH /settings` | `getSettings`; `changeSettings` |
| `GET /health`; `GET /work`; `POST /work/:job/run`, `/resolve` | `getHealth`; `listWork`; `runWork`, `resolveWork` |
| `POST /dispositions` | `applyRightsDisposition` |
| `POST /exports`; `GET /exports/:job`; `POST /exports/:job/cancel` | `exportOrders`; `getExport`; `cancelExport` |
| `POST /imports`; `GET /imports/:job` | `importOrders`; `getImport` |
| `POST /authority-transfers` | `transferAuthority` |
| `GET /source/report`; `GET /source/discovery` | `readReportFacts`; `readDiscovery` |
| `POST /batch` | `executeBatch` |

`getPurchaseExperience`, `dispatchDueWork`, `handleSourceEvent`, `replayEvents`, `relay` and `tasks` are server-only. No other route exists. Queries take filters as query parameters.

| Status | Meaning |
|---|---|
| 200; 201 with `Location`; 202 with status reference; 204 | Read or update; durable resource created; durable pending or reconcilable unknown; confirmed with no body |
| 400; 401; 403; 404 | Malformed; unauthenticated; forbidden where existence may be disclosed; absent or not disclosable, indistinguishably |
| 409; 412; 422; 429 | Business, key or revision conflict; stale `If-Match`; valid shape, disallowed value; throttled |
| 503; 504 | Required provider unavailable; unknown with no reconcilable record. Never assume retry is safe |

Success bodies are the result types above. Failures are RFC 9457 `application/problem+json` carrying `code`, `messageKey`, `retry`, `outcome`, `correlationId` and, where authorised, `operationId` and `field`.

### Consumer adapters

`@nuxt-layers/order/adapters` gives other owners what they consume without knowing `OrderService`. Each needs the composed runtime and a verified service caller, holds only that caller's permissions and adds no rule. None imports the consuming package at runtime; the types named are the consumer's published port types.

```ts
function checkoutCommitmentPort(order: OrderRuntime, o: AdapterOptions): import('@nuxt-layers/checkout').CommitmentPort   // owner: 'order'
function checkoutCollectionPort(order: OrderRuntime, o: AdapterOptions): import('@nuxt-layers/checkout').CollectionPort
function paymentSourceAuthority(order: OrderRuntime, o: AdapterOptions): import('@nuxt-layers/payment-gateway/server').SourceAuthorityPort
function reviewsExperienceSource(order: OrderRuntime, o: AdapterOptions): import('@nuxt-layers/reviews').ExperienceSource     // issuer: 'order'
function logisticsObligations(order: OrderRuntime, o: AdapterOptions): { read: LogisticsObligationRead }
function bookingOrderFacet(order: OrderRuntime, o: AdapterOptions): BookingOrderFacet
function subscriptionOrderFacet(order: OrderRuntime, o: AdapterOptions): SubscriptionOrderFacetV1.Service
interface AdapterOptions {
  caller: () => Promise<OrderCaller>
  resolveProposal?: (input: unknown) => Promise<ConfirmedProposal>          // required by checkoutCommitmentPort
  collectionRoutes?: (i: { paymentProfile: string; merchant: Ref; amount: Money }) => Promise<readonly string[]> // required by checkoutCollectionPort
  subjectFor?: (item: Ref) => Promise<import('@nuxt-layers/reviews').SubjectRef | null>  // required by reviewsExperienceSource
  guestDeliveryTarget?: (party: Ref) => Promise<string | null>              // without it guest review invitations are refused
}
type LogisticsObligationRead = NonNullable<import('@nuxt-layers/logistics').LogisticsBindings['obligations']>['read']
```

| Consumer operation | Order behaviour |
|---|---|
| `CommitmentPort.submit` | `submitConfirmedOrder`, one seller per call, `operationKey` as attempt and idempotency key. `resolveProposal` (required) builds `ConfirmedProposal` from the consumer's confirmation and quote; Order re-verifies every fact. `succeeded` only when the order is `accepted`; submitted or awaiting approval is `pending`; refusal is `rejected`; uncertainty is `unknown`. `reference` is the order |
| `CommitmentPort.requestCancel` | `requestCancellation`; `pending` until decided |
| `CommitmentPort.read` | `getSubmission` by `operationKey`, or `getOrder` |
| `CollectionPort.grant` | `issueCollectionGrant` with the command's `amount` (else the order's uncollected total), `payer`, `merchant` and `operationKey` as both `operation` and idempotency key. The command's `action` is used where it is a grant action; otherwise `authorise`, marked `immediate` for the immediate-capture profile. The returned `operation` is that key, `maximum` the granted amount, `validUntil` its expiry, `revoked` its state and `routes` the answer of `collectionRoutes` |
| `CollectionPort.read` | `getCollectionGrant`, mapped the same way |
| `SourceAuthorityPort.verify` | `authority` names the grant. `getCollectionGrant` answers; when `payment` is present the adapter also calls `qualifyCollectionGrant` with the grant's own `operation`, amount, payer and merchant, under a key derived from grant and action, so repeated verification is idempotent. The answer has `source` the order revision and proposal digest, `money` the grant's `maximum`, `commandKey` its `operation`, and `captureMode` `automatic` for an immediate grant, otherwise `manual`. `collect` needs an `authorise` grant; `capture`, `void`, `cancel` and `refund` need a grant for that action. A merchant outside the Gateway scope is refused |
| `ExperienceSource.getExperience` | `experienceRef.id` is `orderId:lineId`. `subjectFor` of the line's item must equal the requested subject, otherwise refused. `getPurchaseExperience` supplies kind, state and time; `evidenceRef` is its evidence identity; `validUntil` is at most 30 s after observation |
| `ExperienceSource.qualifyInvitation` | `qualifyReviewInvitation`: `entitlementRef` is the invitation, `sourceSequence` its sequence, `subject` from `subjectFor`. A guest recipient's `deliveryTarget` comes from `guestDeliveryTarget`; without one the reply is `refused` |
| Logistics `obligations.read` | `getOrder`; lines are `lineId`, outstanding quantity and unit. The `fact` references `{ owner: 'order', namespace: 'order' }` with the order id and revision, qualification `confirmed`; `satisfied` for an accepted order with outstanding quantity, `not-satisfied` when cancelled, rejected or expired, otherwise `unknown` |

Other owners use `getOrder`, `getSubmission`, `getOrderHistory` and events directly. Basket conversion receipts (`sourceOwner: 'order'`) are built by the host from `getSubmission` or events and `Correlation.basket`. Billing, Invoice, Accounting, Marketplace, Membership and Asset take qualified facts from events plus an authorised `getOrder`; an event alone proves nothing about money, stock or entitlement. Booking and Logistics facts reach Order only through `recordPerformance` or `handleSourceEvent`.

### Events

Written to the outbox in the same transaction as the change; delivered at least once, ordered per aggregate. Names are `order.` plus: `draft-submitted`, `approval-decided`, `accepted`, `rejected`, `expired`, `amended`, `cancellation-requested`, `cancelled`, `performance-acknowledged`, `evidence-corrected`, `return-requested`, `return-decided`, `return-recorded`, `dispute-opened`, `case-resolved`, `closed`, `collection-grant-issued`, `collection-grant-revoked`, `collection-grant-reconciled`, `framework-activated`, `framework-withdrawn`, `calloff-held`, `calloff-consumed`, `calloff-released`, `review-eligibility-changed`, `authority-changed`, `rights-disposition`, `settings-changed`, `exception-opened`, `operation-reconciled`.

```ts
interface OrderEvent {
  eventId: Id; owner: 'order'; type: `order.${string}`; schemaVersion: 1
  aggregate: { type: 'order'|'framework'|'settings'; id: string; revision: number; sequence: number }
  scope: Scope; seller?: Ref; effectiveAt: Instant; recordedAt: Instant
  correlationId: string; causationId?: string; actor?: Ref
  certainty: Certainty
  data: { phase?: Phase; caseId?: Id; caseKind?: CaseKind; grantId?: Id; lines?: readonly { lineId: Id; quantity?: Decimal; unit?: string; state?: string }[]; amounts?: readonly Money[]; refs: readonly Ref[] }
}
```

Events carry no address, contact, terms text, payment credential or private note. Deduplicate on `eventId`; on a sequence gap read the source again; quarantine conflicting duplicates. An event never re-enters Order as a new intent.

### Errors

```ts
interface OrderError { code: OrderErrorCode; category: 'invalid'|'unauthenticated'|'forbidden'|'not_found'|'conflict'|'throttled'|'unavailable'|'internal'|'unclassified'; messageKey: string; retry: 'no'|'conditional'|'yes'; field?: string; limit?: number; retryAfterSeconds?: number; correlationId: string }
type OrderErrorCode = `order.${string}`
```

`messageKey` is `order.error.<suffix>`. All refusals are known not-committed. `conditional` means reconcile or refresh first, then repeat the original command with the same key where the content is unchanged.

| Suffix after `order.` | Category, HTTP | Retry and action |
|---|---|---|
| `invalid-input`, `invalid-unit`, `invalid-amount`, `total-mismatch`, `limit-exceeded` | invalid, 400 or 422 | Correct the input |
| `unauthenticated`; `assurance-required` | unauthenticated, 401; forbidden, 403 | Reauthenticate at the required level |
| `forbidden`, `scope-invalid`, `representation-invalid` | forbidden, 403 | Obtain authority |
| `not-found` | not_found, 404 | Same for hidden resources |
| `stale-revision`, `idempotency-conflict`, `invalid-transition`, `duplicate-source`, `source-conflict` | conflict, 409 or 412 | Re-read; investigate contradictions |
| `proposal-expired`, `offer-invalid`, `confirmation-required`, `approval-required`, `legal-restriction`, `policy-denied` | conflict, 409 | Refresh, confirm or obtain independent approval |
| `framework-ineligible`, `calloff-limit`, `capacity-expired`, `quantity-conflict`, `performance-unknown` | conflict, 409 | Resolve limits, evidence or pending work |
| `grant-invalid`, `collection-limit`, `collection-uncertain` | conflict, 409 | No new effect; reconcile the original |
| `cancellation-ineligible`, `return-ineligible`, `remedy-conflict`, `closure-blocked`, `dispute-unresolved` | conflict, 409 | Resolve the case, right or balance |
| `hold-blocked`, `disposition-invalid` | conflict, 409 | Authorised custodian review |
| `provider-unavailable`, `clock-unavailable`, `policy-unavailable`, `audit-required`, `storage-unavailable`, `unsupported-mode`, `version-incompatible` | unavailable, 503 | `conditional` after recovery |
| `outcome-unknown`, `provider-timeout` | unavailable, 202, 503 or 504 | State `unknown`; read the original operation |
| `throttled` | throttled, 429 | After the stated wait |
| `export-unavailable`, `import-invalid` | unavailable, 503; invalid, 422 | Read back, then correct |
| `internal`, `unclassified` | internal or unclassified, 500 | Unknown unless no commit is established |

No error exposes raw provider text, stack, payload, contact data or hidden amounts. Required codes and messages ship in `contributions`; a normalisation failure never changes the source outcome.

## Permissions

`PermissionName` is the public identifier. `contributions.permissions` registers each with Authorisation under the exact name shown, with no wildcard or alias grant. Permissions are not fixed roles. All are tenant-scoped, not public, and guest-eligible only where marked. Each operation also checks the resource, field disclosure and current delegation.

| Permission | Registered name | Effect, risk | Protects |
|---|---|---|---|
| `order.create`, `order.edit` | `order:create`, `order:edit` | change, medium | Create; update, discard, prepare |
| `order.confirm` (guest), `order.submit` (guest) | `order:confirm`, `order:submit` | change, high | Buyer affirmation; submission |
| `order.approve`, `order.accept` | `order:approve`, `order:accept` | change, high | Approve or return; accept or reject |
| `order.collection`, `order.collection-use` | `order:collection`, `order:collection_use` | change, critical | Issue or revoke; qualify for one's own invocation |
| `order.change`, `order.change-decide` | `order:change`, `order:change_decide` | change, medium; high | Propose; decide amendments |
| `order.cancel` (guest), `order.cancel-decide` | `order:cancel`, `order:cancel_decide` | change, medium; high | Request; decide |
| `order.return` (guest), `order.return-decide`, `order.dispute` (guest) | `order:return`, `order:return_decide`, `order:dispute` | change, medium; high; medium | Returns, decisions, disputes |
| `order.performance`, `order.correct` | `order:performance`, `order:correct` | change, high | Performance and remedy evidence; correction |
| `order.resolve`, `order.close` | `order:resolve`, `order:close` | change, high | Cases; closure |
| `order.read` (guest), `order.history`, `order.operation-read` (guest) | `order:read`, `order:history`, `order:operation_read` | view, medium; high; medium | Orders, cases, grants; history; original outcome |
| `order.evidence-read` | `order:evidence_read` | view, high | Restricted evidence detail |
| `order.reconcile`, `order.operate` | `order:reconcile`, `order:operate` | change, high | Exceptions and reconciliation; health and work |
| `order.framework-create`, `-edit`, `-approve`, `-use`, `-read` | `order.framework:create`, `:edit`, `:approve`, `:use`, `:read` | change (read: view); high (read: medium) | Framework operations |
| `order.review`, `order.review-verify` | `order:review`, `order:review_verify` | change, medium; view, medium | Issue or revoke; qualify and purchase evidence |
| `order.settings-read`, `order.settings-manage` | `order.settings:read`, `order.settings:manage` | view, medium; change, high | Settings |
| `order.authority` | `order:authority` | change, critical | Transfer primary authority |
| `order.export`, `order.import`, `order.rights`, `order.source-read` | `order:export`, `order:import`, `order:rights`, `order:source_read` | change (source: view), high; rights: critical | Exchange, rights and source facts |
| `order.service-event`, `order.service-work` | `order:service_event`, `order:service_work` | change, high | Source intake, relay and due work; service identities only |

`qualifyReviewInvitation` needs `order.review-verify`; `getCollectionGrant` needs `order.read` or `order.collection-use`; `executeBatch` needs each item's own permission. A buyer cannot accept as seller, a collection service holds no buyer authority, and a service credential is never customer assent.

High-risk privileged acts (seller override, high-value commitment under policy, sensitive evidence or export, rights disposal, authority transfer, control changes, emergency access) need phishing-resistant authentication within 300 seconds, or the stricter effective policy; authority transfer also needs a second authorised person. Where the profile cannot be established the act refuses. Guests need only a valid single-purpose Authentication assertion bound to their order (at most 24 hours, revocable, rate limited); they cannot list, search, read history or see another seller. Order number or email never proves identity.

## Screens

Optional. `managementPresentation` and `buyerPresentation` mount them; `false` removes routes, pages and components with no effect on the headless surface. The host supplies shell, navigation, branding and route prefix; default management entry **Capabilities → Orders**.

| Route | Component | Message and help context | Uses |
|---|---|---|---|
| `/orders` | `OrderDashboard` | `dashboard` | list, exceptions, report facts |
| `/orders/list` | `ScopedOrderList` | `list` | list, get, create, export |
| `/orders/new`, `/orders/:id/edit` | `OrderEditor` | `editor` | create to submit, discard |
| `/orders/:id` | `OrderDetail`, `OrderSummary` | `detail` | get, history, cases, permitted commands |
| `/orders/approvals` | `ApprovalQueue` | `approvals` | approve, return, accept, reject |
| `/orders/:id/change`, `/orders/:id/cancel` | `CasePanel` | `change` | amendment and cancellation |
| `/orders/:id/cases`, `/cases/:case` | `CasePanel` | `cases` | returns, remedies, disputes, corrections |
| `/orders/exceptions` | `ExceptionQueue` | `exceptions` | exceptions, performance, reconcile |
| `/orders/frameworks`, `/:framework` | `FrameworkWorkspace` | `frameworks` | framework operations |
| `/orders/settings` | `OrderSettings` | `settings` | settings, authority transfer |
| `/orders/operations` | `OrderHealth` | `operations` | health, work, import, export, rights |
| `/my/orders`, `/my/orders/:id` | `BuyerOrderList`, `BuyerOrderDetail` | `buyer` | own-party operations |
| `/orders/guest` | `GuestStatus` | `guest` | assertion-bound read and permitted actions |

```ts
interface OrderComponentProps { orderId?: Id; frameworkId?: Id; caseId?: Id; filter?: OrderFilter; locale?: string }
type OrderComponentEvents = {
  select: [ref: Ref]                                   // navigate; the host owns routing
  changed: [result: CommandResult<unknown>]            // never emitted as success for pending or unknown
  'step-up': [requirement: Assurance]                  // host performs reauthentication
  navigate: [to: { name: string; id?: Id }]
}
// Slots on detail components: header-actions, line-extra, evidence-extra, payment-status, fulfilment-status
function useOrder(): { [K in keyof OrderService]: (input: Parameters<OrderService[K]>[1]) => ReturnType<OrderService[K]> } // browser; HTTP only, no context argument
```

Slots add host or other-owner content and cannot replace a decision control or a certainty banner. Message keys: `order.screen.<context>`, `order.nav.<context>`, `order.field.<name>`, `order.action.<operation>`, `order.status.<model>.<value>`, `order.error.<suffix>`, `order.notice.<key>`, `order.help.<topic>`. Help context identifiers are `order.<context>`; topics are `getting-started`, `sales-purchase`, `proposal-quote`, `confirmation-acceptance`, `approvals`, `guest-recovery`, `collection-authority`, `fulfilment-evidence`, `amend`, `cancellation-rights`, `returns-remedies`, `dispute`, `close`, `framework-calloff`, `history-privacy`, `import-export`, `settings-policy`, `provider-recovery`, `errors`, `permissions`, `integration`. Complete `en-GB` resources ship in root `i18n/` and `help/`. Screens meet WCAG 2.2 AA, use Theme Manager tokens and never put sensitive status, names or tokens in titles or URLs.

## Headless surface

Any screen, first-party or not, **must**:

- show seller, items, quantities, total, taxes and charges, delivery, terms and notices before `confirmProposal`, with an unambiguous payment-obligation acknowledgement where one is required;
- keep receipt, acceptance, fulfilment and payment distinct, and show `pending`, `unknown`, stale and unavailable as such, never as success or zero;
- label status with text, not colour alone;
- on a revision conflict reload, show the difference and require a new confirmation where the commitment changed;
- never resubmit with a new key after a timeout; read the original operation;
- preserve permitted draft input, clear sensitive state on logout or context change and keep not-found and denied indistinguishable where required.

## You will hit this

- **Confirmation is not acceptance.** A confirmed, submitted order commits no seller. Call `acceptOrder` with seller authority.
- **Any material change voids assent.** Seller, item, quantity, terms, price or deadline changes need a new proposal, confirmation and acceptance.
- **Prices come from a firm Pricing quote**, verified again immediately before commitment. Client totals are refused, including for manual orders: use a bespoke quote.
- **Grants are narrow.** One action, amount, payer, merchant and operation. Before acceptance a normal card journey may only authorise. An uncertain grant keeps its amount reserved and blocks a replacement.
- **Unknown stays unknown.** A new idempotency key never clears it.
- **Separation of duties**: where a rule requires it the proposer cannot approve.
- **Closing needs everything resolved**: no outstanding line, balance, open case or unknown effect, except a named, permitted, approved residual.
- **Cancelled quantity cannot be returned**; returns cannot exceed performed quantity or overlap another open case.
- **One seller per order.** A multi-seller checkout creates independent orders, each invisible to the other sellers.
- **Accepted records are never deleted** by any public operation; corrections append.

## Behaviour and guarantees

### Lifecycle

| From | Act | To |
|---|---|---|
| — | `createOrder` | `draft` |
| `draft` | `discardDraft` (no hold or external effect) | `cancelled`, `discarded` |
| `draft` (confirmed, unexpired) | `submitOrder`, `submitConfirmedOrder` | `submitted`, or `awaiting-approval` where approval is required |
| `submitted`, `awaiting-approval` | `returnOrder` | `draft` |
| `submitted`, `awaiting-approval` | `acceptOrder` | `accepted` |
| `submitted`, `awaiting-approval` | `rejectOrder`; expiry; buyer withdrawal | `rejected`; `expired`; `cancelled` |
| `accepted` | Full cancellation with no performance retained | `cancelled` |
| `accepted` | `closeOrder` | `closed` |

No other phase transition exists. Amendments, partial cancellation, performance, returns and disputes do not change the phase: they are revisions and cases. A closed or cancelled order can still receive a statutory remedy, late receipt or dispute as a linked case; it is never reopened. A re-order is a new draft.

### Transactions, concurrency and recovery

- A native command atomically records the authority used, its outcome, the change, affected call-off and grant reservations and the outbox. Acceptance also consumes the framework hold in the same transaction.
- Every aggregate has a monotonic revision from 1 and one writer per transition. A stale `expectedRevision` changes nothing. Competing call-offs cannot exceed a ceiling; acceptance and expiry cannot both win.
- Idempotency keys are 1–128 printable ASCII characters, bound to scope, actor, operation, target and canonical content. A matching repeat returns the original result under current disclosure; changed content is `order.idempotency-conflict`. Keys are retained with the obligation and never become reusable.
- No lock is held across a provider call; facts are revalidated before commit. Provider attempts time out at 10 s; a command deadline is at most 30 s. A timeout or cancelled request is not a rollback.
- Order never rolls back another owner. It records release, reversal or adjustment intents and keeps partial and unknown results visible with an owner and follow-up.
- Due work is persisted and leased with fencing; expired conditions are rechecked at execution and missed runs catch up in order.
- Recovery objectives: at most 5 minutes of committed data lost and service restored within 4 hours on the reference deployment. After restore, external effects, grants and outbox are reconciled before mutations resume.

### Dependency failure

A provider outage isolates the modes that need it. Reads of committed Order facts continue with `asOf` and source states. Affected mutations refuse; nothing is substituted. Without Message Queue the outbox is retained and reads remain available, with no delivery promise; mutations refuse when `order.max-pending-outbox` is reached. Without Product, catalogue mode is unavailable. Without Search or Reporting, native lists, detail and counters still work.

### External-primary mode

Selected per scope and seller series, never alongside native authority. The provider must offer stable identity, versioned history, idempotent submit, original-operation read-back, export and reconciliation, or the mode is refused. Order keeps a fenced local projection; no grant or call-off relies on a pending projection. `transferAuthority` freezes mutations, verifies every pending operation, grant, hold and balance against a manifest digest, switches only after the target confirms admission, and holds writes when the outcome is unknown. Native frameworks cannot govern external orders without a compatible reservation protocol.

### Security, privacy and accountability

Scope is checked independently on every query, command, job, event, export and callback; hierarchy and membership grant nothing by themselves. Cursors are bound to filters, scope, access and a 15-minute snapshot. Order never stores card or account credentials, private keys, provider secrets or raw payment payloads. Retention needs a qualified rule; there is no indefinite default for personal data. Rights requests return completed, blocked, partial or unknown per record and never rewrite agreed terms.

`contributions` declares the audit actions (`order.` plus `draft-submitted`, `buyer-confirmed`, `approval-decided`, `order-accepted`, `order-rejected`, `order-expired`, `collection-grant-issued`, `-consumed`, `-revoked`, `-reconciled`, `amendment-proposed`, `-decided`, `cancellation-requested`, `-decided`, `performance-acknowledged`, `-corrected`, `return-requested`, `-decided`, `-remedied`, `dispute-opened`, `-resolved`, `order-closed`, `framework-created`, `-activated`, `-withdrawn`, `calloff-held`, `-consumed`, `-released`, `source-authority-changed`, `reconciliation-overridden`, `review-invitation-issued`, `-revoked`, `sensitive-accessed`, `export-requested`, `-released`, `import-applied`, `rights-disposition`, `settings-changed`, `access-denied`, `emergency-access`). Authority transfer, rights disposition, privileged override and policy-required capture do not proceed without a verified Audit receipt. `AuditAssertion` carries the action, event id, actor and assurance, target and revision, typed before and after values, decision and policy references, outcome and certainty, time, correlation and retention class.

Diagnostic codes: `validation-refused`, `access-refused`, `revision-conflict`, `replay-conflict`, `source-stale`, `source-conflict`, `policy-unavailable`, `provider-timeout`, `outcome-unknown`, `outbox-lag`, `work-retry`, `work-exhausted`, `storage-failed`, `invariant-violation`, `audit-gate-failed`, `authority-fence`, `recovery-started`, `recovery-completed`, `recovery-blocked`, `export-failed`, `configuration-invalid`, `throttled`, each prefixed `order.`. `DiagnosticRecord` is `{ event, level, correlationId, attributes }` with no personal, financial or secret values.

### Limits and service levels

500 lines; 100 instalments per line; 100 results per page; 50 batch items with independent results and no cross-order atomicity; 1 MiB per command; 2 MiB per import envelope; 100,000 rows per export job; 2 concurrent exports per tenant. On a 4 vCPU, 8 GiB host with PostgreSQL, 100,000 orders and 100 concurrent sessions: native list and detail p95 ≤ 500 ms, local mutation p95 ≤ 750 ms excluding provider waits, 20 committed commands per second for 15 minutes without duplicate effect. Export links last at most 15 minutes and staged files 24 hours. Report projections lag at most 60 s when healthy; cached derived reads at most 30 s; decisions, permissions and payment eligibility are never cached.

### Consumer obligations

Consumers **must** use only public exports; keep the order `Ref` and any snapshot they need rather than reading Order's store; reconcile `pending` and `unknown` by the original identity; re-read the current source before acting on an earlier result; treat accepted obligations as neither payment, delivery nor entitlement; and remain able to operate or refuse safely when Order is unavailable. A consumer never creates, accepts, amends or cancels an order by writing its own record of it.

## Compatibility and versioning

Contract version 1. Compatible changes add optional fields, operations, event types or error suffixes; consumers ignore unknown optional fields and treat an unknown enum value as unknown, never as success. A breaking change needs a new contract version, endpoint prefix and explicit consumer adoption; current and immediately previous event and projection schemas are supported during rollout. Stored terms, amounts, operation identities and event order survive upgrades without reinterpretation.

## Conformance and substitutes

Develop against the substitute before an implementation exists:

```ts
import { createOrderSubstitute } from '@nuxt-layers/order/testing'

function createOrderSubstitute(input: {
  clock: { now(): Instant }; scopes: readonly Scope[]
  decide: OrderBindings['iam']['decide']
  quotes: ReadonlyMap<string, Proposal>          // by quote id: the facts Pricing would qualify
  faults?: (operation: keyof OrderService) => 'none'|'refused'|'unavailable'|'unknown-committed'|'unknown-not-committed'
}): OrderRuntime & { seed(orders: readonly OrderView[]): void; events(): readonly OrderEvent[]; settle(operationId: Id): void }
```

Until the package is published, write a substitute with the same shape from this document. A substitute **must** reproduce lifecycle transitions, separate seller acceptance, permissions and field redaction, tenant, group and seller isolation, revision conflicts, idempotent replay, quantity conservation, ceiling limits, expiry against the supplied clock, events and every `unknown` path. It keeps state only in memory, is exported only from `testing`, refuses to start in an operational configuration and grants no bypass. Passing against it shows consumer behaviour, not provider readiness.

The conformance suite is run against both substitute and implementation. At least:

| Case | Expected |
|---|---|
| Buyer calls `acceptOrder` | Refused; phase unchanged |
| Same key and content twice; same key, changed content | Original result; `order.idempotency-conflict` |
| Accept races expiry; two call-offs at one ceiling | Exactly one commits |
| Quote expired or changed after confirmation | Acceptance refused |
| Unknown collection grant, then a new grant | Refused `order.collection-uncertain` |
| Another tenant or seller reads, lists, pages or replays | Indistinguishable from absent |
| Return above performed, or on cancelled quantity | Refused |
| Amendment pending | Accepted revision still in force |
| Provider unavailable | Affected command refuses; reads label source state |
| Unknown outcome read back | Original operation identity resolves it |

Real-provider persistence, isolation, restart, restore and provider acceptance cannot be shown by any substitute.

## Outstanding reconciliation

| Owner | Needed | Until then |
|---|---|---|
| Party | A published `getSnapshot` admitting Order (its design defines it; its contract publishes only the Subscription facet) | Submission and acceptance stay unavailable outside substitutes |
| Product | A published orderable-item read admitting Order | Catalogue mode unavailable |
| Pricing | Exported `Caller` for trusted service binding confirmed against `PricingBinding` | No qualified price |
| Checkout | Port types exported as above; `resolveProposal` mapping from its confirmation evidence | Checkout commitment and collection modes stay on substitutes |
| Payment Gateway | `SourceAuthorityPort` exported as above | Order cannot authorise collection through Gateway |
| Reviews | `ExperienceSource` exported as above | Purchase review codes unavailable |
| Logistics | `LogisticsBindings['obligations']` as published; adapter `Fact` and reference mapping | Source-driven shipments held |
| Legal Compliance, Privacy | Constraint and disposition operations admitting Order | Affected steps refuse |
| Audit, Configuration, Clock, Cryptographic, IAM, Message Queue | Binding verification against this contract | Not operationally accepted |

A port stays as stated here; a provider or adapter meets it without new Order behaviour.

## Compatibility facets

Each block below is its own module scope. Where a name repeats one above, such as `Ref`, `OrderView` or `QueryResult`, it means the facet's shape only inside that facet and is not exported under that name by `contracts`.

These earlier target facets are preserved unchanged and remain valid. They are exported by `@nuxt-layers/order/adapters` and are projections of `OrderService`, so their names and field shapes apply only to their consumers. Mappings: facet `Money.decimal` is `Money.amount`; facet `Scope` is `Scope`; facet subscription scope kinds `group` and `personal-tenant` map to `Scope`, and other kinds are `refused`; `validUntil` is no later than the earliest controlling source.

### Booking facet: common boundary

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

### Booking facet: commercial obligation read-back

```ts
type Money = { decimal: string; currency: string }
type Obligation = { ref: Ref; line: Ref; state: string; amount?: Money; quantity?: string; effective: Interval; evidence: readonly Ref[] }
type OrderView = { ref: Ref; state: string; acceptedRevision?: string; obligations: readonly Obligation[] }
interface BookingOrderFacet {
  getOrder(c: Context, input: { id: ID; revision?: string }): Promise<QueryResult<OrderView>>
}
```

order.read plus exact source-authorised disclosure. Accepted current revision, exact linked obligation/line, party, permitted scope, effective period and required evidence; historical acceptance alone does not prove current enforceability. Pending, rejected, cancelled, incompatible revision or unknown is not accepted. Order owns commercial acceptance, amendment and cancellation; Booking consumes scoped evidence, does not create orders, compute fees, issue collections or infer funds. Exact money owner decimal/currency carried without arithmetic. On amendment/cancellation independently read current acceptance before changes; no equivalent of payment proof.

### Subscription consumption facet v1

Scope: order-acceptance. This bounded, server-side projection defines the independently mockable contract for Subscription consumption. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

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

### Pricing consumption v1

Pricing's public contract (version 1) is authoritative; use only its public types and typed service. This section coordinates the approved owner boundary; it is not a release, implementation or change to legacy public shapes. Reference resolution, scope, purpose, actor, deadline and permission are independently qualified before every call; no browser-supplied authority. No consumer price calculation, storage access, synchronous reverse dependency or speculative fallback. Unknown effect reconciles by the original operation identity and stable key; new keys must not be used to hide uncertainty.


Order consumes Pricing CommercialPricingFacetV1.Service from a trusted binding. Preserve existing SubscriptionOrderFacetV1. For a selected seller and exact line set obtain or accept a complete issued firm quote from Pricing, retain quote ID, revision, full digest, canonical selection, expiry, currency, each line and all reservations. verifyQuote with original identity, seller/buyer, selection and digest immediately before commitment; qualified valid=false, missing, partial, expired or mismatched is not approval. Mark Pricing holds committing before the irreversible Order step; report qualified Order completion fact with commitment reference through confirmRedemption, and reconcile unknown outcome before release. On confirmed non-commitment releaseReservation with source evidence, or reverseRedemption for authorised cancellation/return, only as permitted. Partial quantities use allocateAmounts against original immutable line/reference; preserve source amounts, never recalculate. Order owns commercial acceptance, changes, cancellation and commitments; Pricing owns budget, conditions, calculation; Booking/Inventory own capacity. No payment or contractual acceptance is inferred from a quote or hold. Legacy facets and permissions remain unchanged; independent substitutes follow the exact Pricing signatures and uncertainty behaviour.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for all durable modes. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.
