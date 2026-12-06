---
status: APPROVED
last_updated: 2026-12-06
scope: Which license each part of the repository carries, and why.
---

# Licensing

Oriste is free to use, including at work: a company can run it to handle its own customers' tickets without paying anything, and every feature is in the self-hosted version. What it cannot do is sell Oriste or charge others for hosting it. The paid offer is Oriste Cloud, which sells the convenience of a hosted instance, not features.

## The application: Sustainable Use License

The application is under the [Sustainable Use License](../LICENSE.md) 1.0, the license n8n wrote for the same model. It allows anyone to use, copy, change, and redistribute the software for their own internal business purposes, or for personal or non-commercial use. Redistribution is allowed only free of charge and for non-commercial purposes.

Consequences to keep in mind:

- **It is not an open-source license** by the Open Source Initiative's definition, because it restricts commercial distribution. Describe Oriste as "source-available" or "fair-code", never as "open source", in documentation, the website, and package metadata.
- **The licensor is not bound by it.** Coden Agency holds the copyright, so it can run Oriste Cloud. That holds only for code Coden Agency owns; see [Contributions](#contributions).
- **Every feature stays in the licensed code.** Unlike n8n, there is no enterprise directory under another license. A paid feature would contradict the promise above, so adding one is a decision that changes this document first.

## Client libraries: MIT

Libraries published to npm under `@oriste/*` that run inside other people's products, such as an SDK or an embeddable widget, are under the MIT License, in a `LICENSE` file in each package's directory. Those products may be commercial, and the Sustainable Use License would forbid shipping a library inside them. [LICENSE.md](../LICENSE.md) states that a directory with its own license file follows that file.

## Contributions

Code a contributor writes stays theirs; without an agreement, Coden Agency receives it under the Sustainable Use License like anyone else, which does not allow selling it in Oriste Cloud. Before the project accepts outside contributions, it needs a contributor license agreement or an equivalent grant, as n8n has. That decision is open.

## Rejected alternatives

| License                                    | Why it lost                                                                                                                                                 |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MIT or Apache-2.0, as Chatwoot's core uses | Anyone could sell Oriste or sell hosting of it, the one thing the project wants to prevent.                                                                 |
| AGPL-3.0                                   | Allows selling and hosting as long as changes are published; it protects openness, not the hosted offer.                                                    |
| Elastic License 2.0                        | Forbids offering Oriste as a managed service, but allows selling copies.                                                                                    |
| Functional Source License                  | Forbids competing uses, but each version becomes Apache-2.0 or MIT after two years, so the restriction expires.                                             |
| PolyForm Internal Use                      | Allows only internal use, so even free, non-commercial redistribution, such as a community member sharing a modified build, would need separate permission. |

None of this is legal advice; have a lawyer review the license and the contributor agreement before Oriste Cloud launches.
