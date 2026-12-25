# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not. Links follow the latest accepted revision; no revision or release is pinned.

## Governing architecture

Normative.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Order conceptual design | Intended behaviour, ownership and acceptance criteria | [capability record](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/order/capability-record.md) and [descriptor](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/order/artefact.json) |
| Architectural standards | Capability, composition, security, privacy, identity and access, engineering, presentation and Nuxt layer rules | [standards](https://github.com/nuxt-layers/architecture/tree/master/docs/standards) |
| Installation architecture | Installation and isolation | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [schemas](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0008 | Compatibility and contract evolution | [ADR-0008](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0010 | Documentation rules | [ADR-0010](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0021 | Authorised machine-assisted work | [ADR-0021](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| Infrastructure contract | Database and trusted-time provision | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) and [catalogue](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, contribution and security files, Git, editor and Node configuration | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Toolchain catalogue | Approved versions and synchronisation | [toolchain-catalogue.json](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) and [contract](https://github.com/nuxt-layers-test/development-tools/blob/master/CONTRACT.md) |

## Related public contracts

Normative for the operations they publish. A link is not evidence that an operation Order needs is published or implemented; *Outstanding reconciliation* in the contract records that.

| Entry | Relationship | Verified reference |
|---|---|---|
| Providers | Operations Order calls | [Configuration](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md), [Authorisation](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md), [Policy](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md), [Party](https://github.com/nuxt-layers/party/blob/master/CONTRACT.md), [Pricing](https://github.com/nuxt-layers/pricing/blob/master/CONTRACT.md), [Product](https://github.com/nuxt-layers/product/blob/master/CONTRACT.md), [UUID Generator](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Consumers | Owners served by a consumer adapter or facet | [Checkout](https://github.com/nuxt-layers/checkout/blob/master/CONTRACT.md), [Payment Gateway](https://github.com/nuxt-layers/payment-gateway/blob/master/CONTRACT.md), [Reviews](https://github.com/nuxt-layers/reviews/blob/master/CONTRACT.md), [Logistics](https://github.com/nuxt-layers/logistics/blob/master/CONTRACT.md), [Booking](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md), [Subscription](https://github.com/nuxt-layers/subscription/blob/master/CONTRACT.md) |

## Standards, law and framework references

| Entry | Applies to | Status | Verified reference |
|---|---|---|---|
| RFC 9457 | HTTP problem details | Normative | [RFC 9457](https://www.rfc-editor.org/info/rfc9457/) |
| RFC 9110 | HTTP semantics | Normative | [RFC 9110](https://www.rfc-editor.org/info/rfc9110/) |
| RFC 3339 | Timestamps | Normative | [RFC 3339](https://www.rfc-editor.org/info/rfc3339/) |
| BCP 47 | Language tags | Normative | [BCP 47](https://www.rfc-editor.org/info/bcp47/) |
| ISO 4217 | Currency codes | Normative | [ISO 4217](https://www.iso.org/standard/64758.html) |
| UN/CEFACT Recommendation 20 | Unit codes | Normative | [code lists](https://unece.org/code-list-recommendations) |
| WCAG 2.2 | Screens, level AA | Normative | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS 5.0 | Security baseline | Normative | [ASVS](https://github.com/OWASP/ASVS/tree/v5.0.0) |
| UK consumer and data protection law | Constraints supplied by Legal Compliance and Privacy where applicable | Normative where applicable | [Consumer Contracts Regulations 2013](https://www.legislation.gov.uk/uksi/2013/3134/contents), [Consumer Rights Act 2015](https://www.legislation.gov.uk/ukpga/2015/15/contents), [Electronic Commerce Regulations 2002](https://www.legislation.gov.uk/uksi/2002/2013/contents), [Data Protection Act 2018](https://www.legislation.gov.uk/ukpga/2018/12/contents) |
| UBL 2.4 | Partner exchange semantics through Integrations | Informative | [UBL 2.4](https://www.oasis-open.org/standard/universal-business-language-version-2-4/) |
| Nuxt, Vue, TypeScript | Framework guidance; versions come from the catalogue | Informative | [Nuxt](https://nuxt.com/docs), [Vue](https://vuejs.org/), [TypeScript](https://www.typescriptlang.org/docs/) |
