---
title: "Insurance is not one market"
page_title: "IA Prime - Insurance is not one market"
source_url: "https://www.ironstoneadvisory.com/insights/field-notes-essays/insurance-is-not-one-market"
final_url: "https://www.ironstoneadvisory.com/insights/field-notes-essays/insurance-is-not-one-market"
fetched_utc: "2026-12-29T23:04:30Z"
capture_method: "Signed-out remote browser, accessibility snapshot transcribed to Markdown"
site: "ironstoneadvisory.com (Google Sites)"
note: "Page body is an embedded HTML frame inside the Google Site; transcribed from the frame's accessibility tree."
---

# Insurance is not one market

From functional models to agentic systems | Ironstone Field Note, December 27, 2026

Insurance is a set of markets, not a market. An auto insurer, a commercial broker and a life insurance company have different customers, risks, relationships and reasons to buy technology. Yet we still talk about selling software to “insurance companies” as though they were one audience.

The problem is not new. What has changed is our ability to explore it. I think we can build a much simpler, more visual model of the industry that connects markets, capabilities and the work being done.

## The past: what the architects got right

Insurance has benefited from decades of business architecture and standardization. Pierre Gagné’s Panorama 360 maps broke insurance and wealth management down into business functions. ACORD built an architecture and a language for exchanging information across the industry. These were important achievements. They gave teams something to work from rather than forcing every project to define everything from scratch.

ACORD's standards have real operational successes. In July 2025, ACORD and Howden announced live digital invoicing with Hiscox in the UK retail market. That is a concrete instance of a standard reducing the friction of an exchange between organizations. It is not proof that all insurance transactions have been standardized.

There are limits. In annuities, the Insured Retirement Institute’s Digital First initiative calls for freely accessible standards, without membership fees, and reusable integration rather than costly one-off implementations. Its proposal for new data infrastructure identifies inconsistent annuity information in advisors’ tools as a continuing problem. These are gaps that existing standards have not closed, not proof that ACORD alone caused them. ACORD has continued to modernize its standards and makes different models available through interactive applications. We should not confuse the legitimate limitations of a standard with the failure of standardization itself. Nor should we confuse a common data model with a working business. The data still has to move between systems, the parties must interpret it correctly, and somebody must make a decision.

## The present: a map worth using

A capability is what a business must be able to do. A process describes how it is done. I would begin with only two axes and a filter.

- Markets: personal P&C, commercial P&C, specialty, life and annuities, group benefits and health, reinsurance.
- Capabilities: product and pricing, distribution, underwriting, policy administration, billing and settlement, claims and benefits, customer service, enterprise governance and enabling services.
- Roles: carrier, broker or agent, managing general agent, reinsurer, third-party administrator. A role is not a line of insurance.

The map is deliberately not exhaustive. Start with a market and choose a capability, then look at the work through the eyes of a particular participant. Or go bottom-up from an actual problem and find where it fits. It is the combination that makes a useful discussion possible.

![Commercial P&C underwriting from a carrier’s perspective: a broker submits risk, agents check completeness and retrieve evidence, a human underwriter decides, and feedback returns to the broker.](image-src-not-captured)

*Figure: An illustrative market-and-capability map, with a role filter and one commercial underwriting journey. The arrows represent flows and the boxes underneath preserve information and decisions. The selected intersection is not a prescribed process for every insurer.*

Take commercial underwriting. Before proposing AI to improve it, ask a broker what happens when a submission arrives incomplete. Ask the underwriter what information is indispensable. Look for the source of that information, how it gets passed between people and systems, and which decision remains the underwriter’s. A meaningful problem has appeared from what looked like a generic capability.

## The future: agents, fleets, flows and stores

A static functional breakdown no longer has to be our only tool for exploring insurance. The language model can make a map conversational and dynamic. But the map still makes a useful check on the model. A specialized insurance LLM can improve defined tasks; evidence also shows that stronger generalist models sometimes outperform smaller domain-tuned models. We have not established that LLMs replace capability models. We have an opportunity to test a more useful combination.

Here is the architecture I have in mind. An intake agent checks a submission for missing information. An evidence agent retrieves authorized product and risk data. A human underwriter makes a decision. These actors may operate together, in a coordinated fleet, but their authority is not interchangeable. The submission, evidence and decisions are kept in identifiable stores. Feedback returns to the broker; feed-forward helps the next submission avoid a known mistake.

The distinction matters. A capability tells us what work needs doing. Flows and stores describe the information and state of the system. Agents tell us who or what performs the work. We can then introduce agents into one part of an operation without losing sight of the business, the people, the controls and the reasons it exists.

## Try it

Pick one insurance market and one capability. Bring one observable problem to the map. Trace the information, actors and decision. Try the same task with a general LLM, a specialized LLM and a model using the map and verified sources. Let an experienced practitioner assess accuracy, coverage, authority, cost and the usefulness of the result. If that combination does not help us think or work better, we should change it.

I am interested in the problems you find and the relationships we have missed. If you would like to explore a capability together, bring me one concrete example and let’s test it.

## Further reading

Pierre Gagné: Techniques Insurance Companies Need to Master for Their Future (2021), a practitioner's explanation of capabilities and Panorama 360. [https://insurance-canada.ca/2021/12/09/pierre-gagne-techniques-master-future/](https://insurance-canada.ca/2021/12/09/pierre-gagne-techniques-master-future/)

ACORD and Howden: digital invoicing standards operational in the UK retail insurance market (2025). [https://www.acord.org/ACORD-about/acord-news/2025/07/03/acord-and-howden-pioneer-the-adoption-of-digital-invoicing-standards-in-the-uk-retail-insurance-market](https://www.acord.org/ACORD-about/acord-news/2025/07/03/acord-and-howden-pioneer-the-adoption-of-digital-invoicing-standards-in-the-uk-retail-insurance-market)

Insured Retirement Institute: Digital First for Annuities, a competing perspective on open access and reuse. [https://www.irionline.org/operations-technology/digital-first-2/](https://www.irionline.org/operations-technology/digital-first-2/)

IRI: proposal for annuity data standards infrastructure, describing continuing integration gaps. [https://www.irionline.org/news/article/iri-seeks-to-establish-an-infrastructure-for-annuity-data-standards/](https://www.irionline.org/news/article/iri-seeks-to-establish-an-infrastructure-for-annuity-data-standards/)

ACORD Reference Architecture: the existing capability, information and other models. [https://www.acord.org/standards-architecture/reference-architecture](https://www.acord.org/standards-architecture/reference-architecture)

Society of Actuaries: GenAI Fine-Tuning and Governance, an insurance-specific case study. [https://www.soa.org/resources/research-reports/2026/genai-finetuning-governance/](https://www.soa.org/resources/research-reports/2026/genai-finetuning-governance/)

Benchmarking Large Language Models for Quebec Insurance: preprint comparing closed-book and retrieval-augmented approaches. [https://arxiv.org/abs/2603.07825](https://arxiv.org/abs/2603.07825)
