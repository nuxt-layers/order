# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Order owns each commercial commitment between one buyer and one legal seller, purchase and sale framework terms, collection authority for its own commitments and review eligibility for them. It does not price, tax, hold stock or capacity, move money, invoice, ship, perform services, grant entitlements or decide another owner's procedures, and it keeps no second party, product, identity or settings store.

The approved conceptual design (entry *Order conceptual design* in [RESOURCES.md](RESOURCES.md)) and the root contract are the canonical target; implementation is built from them, not from earlier code or conversations. Correct a gap in intended behaviour or ownership in the design before the contract.

- Implement every export, operation, route, port, permission, setting, event and error in the contract, its compatibility facets and its substitute; add none that it does not declare.
- Change a published signature, name or meaning only under the contract's *Compatibility and versioning* rules.
- Keep receipt, confirmation, acceptance, collection authority, performance and payment as separate facts. Never report an unknown outcome as success or failure, never repeat it under a new key and never roll back another owner.
- Commit each change with its operation result, reservations and outbox atomically in the host-supplied PostgreSQL database; provide no other production store and no fallback provider.
- Leave an affected mode refused while a provider in *Outstanding reconciliation* is unpublished; do not invent its interface.
- Ship root `help/` and `i18n/` resources with the implementation, and keep `capability.json`, `infrastructure-requirements.json` and `toolchain.json` consistent with the contract.
- Meet the 50-line composition budget. Passing against substitutes is not evidence of provider, persistence, isolation or recovery acceptance.
