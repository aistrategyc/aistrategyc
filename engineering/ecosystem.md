# How the products fit together

[Kyrylo Prolieiev](../README.md) · [AISOLUTIONS](https://aisolutionsbi.pl/en) · [Planerix ecosystem](https://planerix.com/en/ecosystem) · [Product roadmap](https://planerix.com/en/roadmap)

I founded AISOLUTIONS to connect the work of running a business with the software behind it. Planerix is the product family. We also help clients build applications and integrate existing systems. WODAO is a separate delivery business with its own customers and operations.

## A decision and the records behind it

Imagine a restaurant owner looking at two bookings and one paid check. A conversation may help the team understand a guest’s request. It cannot prove a sale. The team needs the reservation, a linked check, captured payments and any related refunds. An advertising source needs its own evidence.

In a simple example, a 150 PLN check has two captured payments of 100 and 50 PLN. A linked refund of 30 leaves **120 PLN retained**. A bank line for 70 PLN is a separate settlement question. Without a reliable reference, it remains unmatched. This example measures cash retained on the check. It says nothing about the food cost or profit.

### Architecture principles

| Responsibility | How I approach it |
| --- | --- |
| Source records | Keep the organisation, location, time, currency and source reference with the event. Use stable IDs to make repeated deliveries safe. |
| Domain services | Apply permissions and business rules at the API. Maintain distinct states for bookings, completed services, payments, refunds and settlement. |
| Business graph | Represent supported relationships between records. Preserve unmatched amounts and incomplete links so a reviewer can see the gap. |
| Analytics | Rebuild metrics from source records. Distinguish attribution from evidence of incremental demand. Keep observed results separate from scenarios. |
| Assistant | Retrieve within scope, recheck current access, cite the source and present a proposed change for review. A search result is a starting point for verification. |
| Follow-up | Connect a decision to an owner, a target and a review date. Revisit the outcome using comparable periods and the same metric definition. |

This is a design model. The integrations and data available vary by product, customer and configuration. The public examples use fictional data. [Engineering decisions](decisions.md) and [verification notes](evidence.md) explain the boundaries.

## What you can explore

- **[Workspace](../cases/planerix.md)** connects goals, projects, tasks and performance measures across the web and iOS.
- **[REST](../cases/rest.md)** brings guest history and team activity into the restaurant workflow. [Try restaurant discovery](https://rest.planerix.com/marketplace) with sample listings.
- **[Beauty](https://beauty.planerix.com/en)** connects appointments, specialists and studio operations. [Try studio discovery](https://beauty.planerix.com/en/marketplace) with sample listings.
- **[LEG / Biuro](../cases/biuro.md)** supports document capture, reconciliation and accounting follow-up. Permissions determine which client, matter and period a person can see.
- **[ADS](https://ads.planerix.com/)** offers a guided demo of campaign and creative reporting. A matched sale has a source link. Unattributed results remain visible.
- **[Pro Personal](https://github.com/Planerix/planerix-experts)** lets you test a decision in chat with your own anonymous figures. The personal packages have no live connection to a company workspace. The separate offline simulator is a way to inspect the arithmetic.
- **[WODAO](../cases/wodao.md)** connects ordering, recurring payments and delivery. A repeated payment notification should never dispatch a second delivery.

## What we want to prove next

| Direction | Next milestone | Public status |
| --- | --- | --- |
| LAURA in Planerix | Ask about a metric by voice, inspect its source, then confirm a task and owner. Existing interfaces may still show ChatIX. | In development |
| LAURA companion device | Test pairing, visible recording state, consent, offline capture and reconnection with a physical prototype. | Hardware concept |
| Beauty Client and REST Guest | Move from discovery to a confirmed visit in a local pilot, with availability and cancellations reflected on both sides. | Interactive demos with sample records |
| WODAO marketplace | Test partner coverage by postcode, availability, returnable bottles and delivery responsibility. | Proposed expansion |
| Planerix Capital | Explore a business information summary for potential financing partners. | Planned concept |

These milestones describe product intent. No hardware shipment date, live marketplace inventory or financing offer is announced here.

[Explore the case studies](../cases/README.md) · [Compare the products](https://aisolutionsbi.pl/en/products) · [Start a conversation](https://proleev.com/en)
