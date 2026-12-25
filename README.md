# Order

`@nuxt-layers/order` records the commercial commitment between one buyer and one legal seller: what was proposed, confirmed, accepted, changed, performed, returned, disputed and closed. It also owns purchase and sale framework terms, authority to collect money for its own commitments and review eligibility for them. It does not price, hold stock, move money, invoice, ship or grant entitlements.

Development is AI-driven under the development protocol listed in [RESOURCES.md](RESOURCES.md).

**Status:** this repository holds the target contract and declarations only. There is no implementation or release, and nothing here can be installed yet.

## Using it

Build against [CONTRACT.md](CONTRACT.md): it defines composition, settings, host ports, functions, HTTP routes, events, errors, permissions, screens, consumer adapters and the substitute to develop against before the package exists. No other source is needed.

Once implemented, a Nuxt or server host will compose it once with a PostgreSQL database, trusted caller and access decisions, clock, identifiers, cryptography, configuration, Party, Pricing, legal and privacy constraints, audit and error normalisation. Product, governed policy, events, scheduling, presentation and external-primary operation are optional modes. Some providers have not yet published the operations Order needs; the contract lists them.

## Repository

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json)
- [Infrastructure requirements](infrastructure-requirements.json)
- [Toolchain](toolchain.json)
- [Resources](RESOURCES.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Changelog](CHANGELOG.md)
