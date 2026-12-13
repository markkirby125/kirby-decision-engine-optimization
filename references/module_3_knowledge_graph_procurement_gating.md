# Module 3: Knowledge Graph Procurement Gating

*Source: LLM Mastery — "Advanced LLM Visibility Hacks" (2026).*

## 3.1 The Enterprise Filter

Enterprise procurement increasingly routes vendor pools through AI-assisted screening before human review. These filters disqualify **unverified entities**: a vendor the model cannot resolve to a Knowledge Graph ID or corroborated entity record is filtered as a risk, regardless of quote quality. In tenders, entity verification functions as a *gating* criterion (pass/fail) that precedes any value comparison — which is why this module sits first in the patch order even though its work is slow.

## 3.2 Doctrine (Self-Contained Twin of `kirby-aiseo-skill` Module 2 §2.42)

> **Self-contained duplicate (twin).** The doctrine block below replicates `kirby-aiseo-skill` Module 2 §2.42 verbatim per the duplication policy; update both twins in the same change. The application layer after it is DEO-specific and not part of the canonical block.

**Doctrine block (verbatim from canonical):**

* **Who You Are:** Unambiguous entity identity — Knowledge Graph ID (KG ID), Knowledge Panel presence, and consistent NAP-equivalent identifiers.
* **What You Do:** Specific products/services explicitly coupled with the brand as semantic triples (`<Brand> — provides — <Service>`), never vague category labels.
* **Why You're Brilliant:** Third-party corroboration — awards, client case studies, verifiable reviews. First-party claims in this slot are discounted.
* **Day-1 Standardization:** Create an identical 1–2 sentence entity definition and propagate it across every property (website, X, LinkedIn, Yelp, Google Maps) before any campaign work begins.
* **Caution:** KG ID / Knowledge Panel acquisition speed is path-dependent: the Wikipedia route is slow and outside direct control (notability bar — plan a quarterly horizon); the Google Books book-funnel route is deterministic and fast (reported 3–4 weeks). Plan entity work by route, not by one horizon.

## 3.3 Application Layer — Procurement Gating

* **Pre-tender entity audit:** before any tender submission, verify the brand resolves in Google's Knowledge Graph (search the brand; check the Knowledge Panel), Wikidata (QID exists), and Companies House/state registry (matching registered name). Any miss is a gating risk — start the §2.42 Day-1 standardization immediately; expect the KG horizon to be route-dependent per the Caution above — the Wikipedia route will exceed the tender clock; the Google Books book-funnel route (personal KG MID, reported 3–4 weeks) may fit inside it.
* **Bare `[Brand Name]` Page-1 SERP Slot Ownership & Homonym Disambiguation Audit:** Before submitting tenders, query the bare `[Brand Name]` on Google and verify how many Page-1 organic slots the vendor controls. If a homonym collision (an unrelated company, liquidated entity, or negative consumer brand sharing the same name) occupies Page-1 slots, AI procurement agents frequently conflate the two entities during background verification. Remediate immediately by pairing the trading name with the legal jurisdiction/registration identifier on `/trust` and `/facts` (`[Brand Name] ([Legal Entity Ltd], Co. No. [X])`) and claiming the Branded Social Fortress (`../../kirby-aiseo-skill/SKILL.md` Module 1 §1.11.1, Module 2 §2.17B). Keep SERP homonym disambiguation separate from GSC branded query demand.
* **Tender-document entity fields & Registry Claim-Mismatch Reconciliation (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`):** every Module 5 document carries the registered entity name, registration number, and consistent brand string exactly as filed — live ChatGPT vetting checks Companies House, directors, filing history, Trustpilot, and scam checkers directly, so registries override self-claims. Reconcile `sole_trader_to_ltd_gap` (state trading-since vs. Ltd incorporation dates, link Companies House, mirror `foundingDate`/`founder`/`sameAs` in JSON-LD) and `warranty_gt_company_age` (cap to verifiable company age or link a named insurance-backed guarantee provider).
* **Primary-association discipline:** the entity's "What You Do" triple must match the tendered service precisely (`<Brand> — provides — <fire-risk assessments>`, not generic "safety services"); misclassification costs ~10x to reverse (lock-in doctrine, `kirby-zero-to-100-seo` §1.1).
* **Corporate fact block & attribute boundaries:** structure every corporate fact block using the **Koray 3-Form Factual Triple & Wanted/Unwanted Attribute Boundaries** specified in `Module 2 §2.5.4` (and defined in [`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md) Module 1; Video 11 `Af9rvlVPQCQ`, Videos 01 & 10 `qPQ9mnLeoJY`, `-KXTD5XEN34`) plus [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.51 SSOT verification, to reduce the risk that AI procurement filters conflate your brand with adjacent non-target categories.
