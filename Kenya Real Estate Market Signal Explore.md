# Kenya Real Estate Market Signal — Exploration Doc

## Purpose
Explore whether noisy Kenya real estate listings can produce **stable, trustworthy market signals** at the neighborhood level.

This project explicitly avoids property-level accuracy.  
The goal is **directional truth**, not precision.

---

## The End Goal
Determine if aggregated, time-based listing data can reliably answer:

- Is this area becoming more expensive or just more advertised?
- Are asking prices actually changing over time?
- Where do listings stagnate versus move?
- Which neighborhoods show pricing consensus vs chaos?

If the data *cannot* support this, the project should pause or pivot early.

---

## What We Hope to Achieve with the Data
By the end of exploration, we should be able to identify:

- A small set of metrics that remain stable despite bad input
- Location granularities that meaningfully aggregate
- Price signals that improve as more data is ingested
- Clear limits of what the data **cannot** tell us

The output of this phase is **evidence**, not a product.

---

## Known Realities (To Validate)
These are hypotheses, not assumptions:

- Listings may be duplicated or reposted
- Descriptions and amenities are inconsistent
- Bedroom counts may be missing or misleading
- Price and location are likely the most dependable fields
- New data is ingested regularly, often daily

All claims must be tested.

---

## In-Scope for Exploration
Focus on:

- Basic data profiling (counts, nulls, outliers)
- Price distributions by location
- Listing volume and frequency over time
- Simple, reversible de-duplication experiments
- Median price stability under data removal

These activities are meant to discover **signal resilience**.

---

## Out-of-Scope (For Now)
Intentionally defer:

- Property valuation logic
- Bedroom or amenity-based filtering
- NLP on descriptions
- Lossy “cleaning” or manual corrections
- Predictive or ML-heavy models
- Production dashboards or monetization

If something feels like “shipping,” slow down.

---

## Metrics of Interest (Exploratory)
These are candidates, not commitments:

- Median asking price (rolling windows)
- Listing count by day / week
- Price dispersion and variance
- Persistence of listings over time
- Impact of duplicates on aggregates

Any metric that collapses under noise is discarded.

---

## Evaluation Criteria (Pass / Fail)
At the end of exploration, ask:

- Do median prices stabilize with enough listings?
- Do trends remain consistent week over week?
- Does removing subsets of data change conclusions?
- Can findings be explained simply and honestly?

If not, the data is insufficient — and that’s a valid outcome.

---

## Guiding Principles
- Aggregation beats precision
- Time reveals truth
- Reversible decisions first
- Explanation before sophistication
- Clarity over completeness

---

## Definition of Success for This Phase
Success means we can argue — with data — that:

> Market direction can (or cannot) be inferred from noisy listings.

Both outcomes are acceptable. Only ambiguity is not.

---

## Working Agreement (Human + LLM)
- Explore before designing
- Make assumptions explicit
- Prefer small experiments
- Document insights, not just results
- Stop when evidence says stop

---

## One-Line North Star
**“Extract reliable market direction from unreliable listings — or prove it’s not possible.”**
