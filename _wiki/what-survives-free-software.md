---
layout: post
title: "What Survives When Software Is Free"
date: 2026-12-25
last_updated: 2026-12-25
author:
- Blake Edwards
tags: [opinion piece, artificial intelligence, software, business]
permalink: /wiki/what-survives-free-software
show_on_wiki: true
show_on_secret_wiki: false
---

Suppose the marginal cost of creating high-quality software goes to zero. Then one question matters for any software company:

> If a competitor could replicate your entire product overnight, what would they still be missing?

Whatever is left in the answer is the real moat. The code was never going to be it.

## What holds and what erodes

AI makes features cheap to build. It also makes migration, integration, data extraction, and retraining cheap, so several classic software moats wear down along with development cost. These are my directional guesses:

<style>
  .moat-table th:nth-child(n+2), .moat-table td:nth-child(n+2) { white-space: normal; }
  .moat-table th:nth-child(2) { width: 18.4em; min-width: 18.4em; }
  .moat-table th:nth-child(3) { width: 21.2em; min-width: 21.2em; }
  .moat-table table { width: min-content; }
</style>

<div class="table-scroll moat-table" tabindex="0" role="region" aria-label="Moat durability table" markdown="1">

| Durability | Moat | Why |
|---|---|---|
| **Very high** | Network effects, including marketplace liquidity (enough buyers and sellers to match quickly) | Code can't conjure up users, buyers, or sellers |
| **Very high** | Exclusive data and contractual rights | Access stays restricted, and AI makes scarce data more useful |
| **Very high** | Licenses, physical infrastructure | Generated code grants no legal authority and pours no concrete |
| **High** | Trust, accountability, distribution | More software means more need for someone to blame, and scarcer attention |
| **High** | System of record, control of transactions, scale | Authority, money flow, and operating costs persist |
| **Medium** | Switching costs, integrations, workflow lock-in | Agents can do the migration and rebuild the connections |
| **Low** | Interface, feature breadth, development speed, technical complexity | Everyone has the same tools |
| **Very low** | Simple automation, generic AI wrappers | Customers build their own, or the model absorbs it |

</div>

The bottom half of the table is mostly things a company *built*. The top half is mostly things it *accumulated* or was *granted*.

## Most data moats are just lock-in

"We have a data moat" often means "our customers' data is annoying to export." That is lock-in, and it weakens as migration gets automated. From weakest to strongest:

1. Public information
2. Customer-owned data that is easy to export
3. Customer-owned data that is hard to migrate
4. Benchmarks across customers, with the rights to use them
5. Exclusive, continuously generated data that improves the product

The strongest position is owning *the mechanism that generates new data*. A competitor could in theory get a snapshot of Google Maps. Replicating the live traffic stream from millions of phones is a much harder problem.

## Agents go after the interface

Cheap code is the first-order effect. The second is that people may stop using the software directly:

```txt
Today:   Human → Interface → Business logic → Database → Outcome
Future:  Human → Agent → Data, APIs, services → Outcome
```

A company can keep its usage and still lose its customer relationship, becoming a backend that someone else's agent calls. The valuable positions are then the things an agent can't route around:

- the **agent** people delegate decisions to
- the **data** it needs to read
- the **infrastructure** it needs to run on
- the **network** it needs to transact with
- the **permissions** it needs to act
- the **responsibility** for the outcome when it goes wrong

## What I would build

I would look for a business where each new customer leaves behind something the next competitor can't generate: proprietary data, marketplace liquidity, trust, a lower unit cost, or a stronger distribution channel. These advantages compound, so even a competitor with identical software starts further behind every year.

Then I would keep asking the harder version of the opening question:

> If someone gave every customer a perfect, free, fully maintained, customized replica of this software tomorrow, why would they keep paying?
