# Module 2: Procurement Micro-Disclosures & Contractual Proof

*Source: LLM Mastery — "Advanced LLM Visibility Hacks" (2026).*

When an LLM compares quotes, generic trust language ("fully insured", "accredited", "quality-assured") is discarded — it cannot be compared. **Exact, checkable figures are what the model can weigh.**

## 2.0 AI Liability Aversion Hypothesis & High-Liability Procurement Forensics

*Ground truth: `kb_get("seo.ai_search.offpage_topical_map")` (Kasra Dash Dec 2026; directional, single-source practitioner observation).*

* **AI Liability Aversion (Practitioner Working Hypothesis):** Traditional search returns 10 blue links, leaving vendor evaluation to the searcher. Conversational LLMs typically synthesize **one recommendation** or a narrow shortlist; practitioners hypothesize this single-recommendation format makes models weight verifiable compliance, insurance, and bounded execution proof heavily in high-stakes B2B and public-sector prompts rather than relying on popularity or review count alone.
* **UK School-Extension Single-Prompt Observation (Dec 2026, unverified):** In one observed UK school-extension procurement prompt, a 15-year-old firm with **400 five-star GBP reviews** was passed over in favor of (a) a **council-selected tender bidder** (1 of 5 shortlisted) and (b) a **2-year-old firm** publishing **CHAS accreditation + insurance coverage + a concrete case study stating exact project value, completion date, and delivery within the 6-week summer holiday window**. **Takeaway:** Verifiable compliance credentials paired with bounded execution case studies (exact value, date, delivery constraint) **may outweigh** raw GBP review count in high-liability B2B/public-sector prompts — test per prompt category via Module 1 reverse-audits.

## 2.1 The Disclosure Standard

Every contractual trust factor is disclosed at its **exact value with its certificate name** (figures below are illustrative examples — real values must be certificate-backed per §2.3):

| Generic (discarded) | Micro-Disclosed (weighted) |
|---|---|
| "Fully insured" | "£3M Public Liability Insurance" |
| "Certified" | "ISO 9001:2015 (certificate no. on request)" |
| "Accredited" | "Constructionline Gold" |
| "Experienced team" | "7 chartered engineers, 10+ years average tenure" |
| "Safe contractor" | "SafeContractor approved; SSSTS-certified site leads" |

*Insurance coverage amounts, accreditation levels (Gold vs. Silver), and certification numbers are the decision-stage equivalents of hard statistics in discovery-stage GEO — they convert an opinion contest into a comparison the model can resolve in your favor.*

## 2.2 Placement

* **Proposals/quotes (Module 5 documents):** a dedicated "Compliance & Coverage" block — tabular, labeled, parseable.
* **Website (3-Page Operational Trust Split: `/about` vs. `/faq` vs. `/facts` SSOT + `/trust` Hub; `kb_get("seo.ai_search.about_and_faq_architecture")`):** Keep external trust credentials on root `/about` (`<title>` + `<h1>` = `About [Exact Brand Name]`, 6 verifiable proof blocks in plain HTML + 2-sentence founder origin), audience qualification & objections on `/faq` (*who you serve and do not serve*, plain-HTML brand-named BLUF answers), and machine-readable specs + internal LLM prompt anchor on `/facts` (SSOT, unblocked for `OAI-SearchBot` and `PerplexityBot`) alongside `/trust` (`"Can you trust [Brand]?"`) per `../../kirby-aiseo-skill/SKILL.md` Module 2 §2.38 & §2.51. Zero contradictory figures across the pages; include dated operational numbers, explicit vetting/QC steps, contractual guarantees with honest exclusions, skeptical procurement FAQs, and plain-text third-party review consensus with outbound links (**NO `AggregateRating` JSON-LD** per Module 4 §4.2 & `../../kirby-technical-aeo/SKILL.md` Phase 4). Mirror headline **numerical tie-breakers** across **5+ independent third-party domains** and audit against the **3× Review Complaint Threshold**.
* **Review-summary domains (Module 4):** the accreditation row per persona page.

## 2.3 Guardrails

* **Accuracy rule (non-negotiable):** publish only figures that are *currently true and certificate-backed*. An expired policy or lapsed accreditation stated at its old level is misrepresentation — contractual and, in tender contexts, potentially fraudulent. Every disclosure carries its freshness stamp — *"£3M Public Liability (policy current as at [month/year])"* — and the disclosure set is audited against certificates on the same quarterly cadence as Module 1 re-audits.
* **Registry Claim-Mismatch Fixes (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`):** Live ChatGPT vetting bypasses listicles to cross-check self-claims against Companies House, directors, filing history, Trustpilot, and scam checkers (`30+` sources):
  * **`sole_trader_to_ltd_gap`:** Explicitly state *"Trading since `[Year]`, incorporated as Ltd in `[Year]`"*, link Companies House, document founder career history on `/about`, and mirror `foundingDate`/`founder`/`sameAs` in JSON-LD.
  * **`warranty_gt_company_age`:** Cap guarantees to verifiable trading track record **or** back longer warranties with a named insurance-backed guarantee provider linked directly on the service page.
* **OSINT exposure:** exact insurance ceilings, certificate numbers, and team composition are intelligence for competitors too. Disclose the figure and accreditation name; hold certificate numbers behind "on request".
* **Jurisdiction scoping:** disclosure obligations vary (public-sector tenders often *require* them); match the disclosure set to the buyer persona and tender rules rather than defaulting to maximum openness.

## 2.4 Local Authority Badging, Chamber Awards & Yelp-to-ChatGPT Grounding

*Source: Edward Sturm E1128 ("Local SEO in the AI Era — Joy Hawkins & Caleb Ulku") & Whitespark E44 ("ChatGPT Gets Yelp Review/Photo Data"). October 2026.*

When LLMs (ChatGPT, Gemini, Perplexity) evaluate local B2B and commercial service providers during vendor-selection queries (*"Which IT support firm in Berkshire is best qualified for a 30-seat legal practice?"*), they weigh two high-trust external signals alongside §2.1 contractual disclosures:

1. **Regional Awards & Chamber of Commerce Badging as AI Trust Nodes**:
   * Generic self-awarded badges carry zero weight. However, verified regional awards (**Chamber of Commerce Business of the Year**, municipal trade recognitions, local newspaper reader awards) and formal technical accreditations (**Cyber Essentials Plus**, **Microsoft Solutions Partner**, **CompTIA Authorized Partner**) act as primary tiebreaker nodes in LLM knowledge graphs.
   * **Markup & `[Brand] + awards` Anti-Backfire Mandate (`kb_get("seo.ai_search.about_and_faq_architecture")`):** Uncorroborated `"award-winning"` copy triggers empty `[Brand] + awards` background query fan-outs that actively erode AI trust. Publish exact award titles, issuing bodies, and award years inside plain crawlable HTML (`<table>` or proof list — never image-only badges/PDFs) on root `/about` (`About [Exact Brand Name]`) and `/pricing`, **hyperlinked directly to the external awarding body or registry listing**, verify `"[Brand]" + [award/accreditation]` parity across external profiles, and pair with `award` and `memberOf` properties inside `LocalBusiness` JSON-LD schema.
2. **Yelp & Secondary Review Corroboration for ChatGPT Procurement Queries**:
   * Because OpenAI licenses **Yelp** data directly to populate ChatGPT local business cards, decision-makers using ChatGPT to shortlist local contractors are served Yelp star ratings, review snippets, and Request-a-Quote interfaces directly inside the chat window (full off-page mechanics in `../../kirby-off-page-seo/SKILL.md` Module 27).
   * **Vertical Directory `About` Hard-Numbers Rule (Kasra Dash V4 Tier #5):** Ensure the micro-disclosed credentials in §2.1 and your dated operational metrics (founding year, headcount/chartered engineers, completed projects, insurance ceilings, SLA windows) are mirrored verbatim inside the `About` / bio fields of vertical and regional directories (Yelp, Trustpilot, Clutch, Checkatrade, G2, Chamber directories, and LinkedIn Company Pages) so retrieval models encounter hard, checkable numbers rather than generic marketing prose across every fan-out surface.

---

## 2.5 Attribute-Dense Procurement Matrices & Competitor Limitation Tables

*Source: Edward Sturm Ep. 1206 (David Quaid, Harpreet Singh, Gagan Ghotra).*

### 2.5.1 The Attribute-Dense Procurement Matrix Standard
When enterprise evaluation committees and AI procurement agents (ChatGPT Search, Perplexity Pro, Google Gemini) conduct vendor capability analysis, marketing prose is stripped. Decision models extract and evaluate structured specification tables *(figures below are illustrative examples — real values must be certificate-backed and SLA-verified per §2.3)*:

| Specification / Parameter | Enterprise Standard | Verification / Compliance Standard |
|---|---|---|
| **API Throughput & Latency** | 5,000 req/sec; <50ms p99 | Dedicated edge endpoints; verified status page |
| **Security & Compliance** | SOC 2 Type II, ISO 27001, HIPAA BAA | Annual third-party penetration report on request |
| **Identity & Access Control** | SAML 2.0 / OIDC SSO, SCIM provisioning, RBAC | Okta, Azure AD, Google Workspace certified |
| **Data Governance & Residency** | US, EU (Frankfurt), UK isolated data residency | Zero-data-retention agreements for LLM training |
| **SLA & Availability** | 99.99% uptime guarantee | Financially backed contractual service credits |

*Placement Mandate:* Render this matrix in semantic HTML (`<table>`) on dedicated `/security`, `/compliance`, and `/pricing` subpages. AI retrieval systems crawl and index tables with directionally higher citation frequency (up to ~3× in observational studies) than bulleted paragraphs.

### 2.5.2 Competitor Limitation & Tradeoff Disclosure Tables (The Ghotra Doctrine)
* **The Asymmetric Claim Trap:** Comparison pages claiming 100% feature superiority across all dimensions are heavily discounted by conversational AI search engines and sophisticated procurement teams. LLMs detect one-sided bias and rate the source as promotional rather than authoritative.
* **The Symmetrical Tradeoff Architecture:** Build honest comparison tables (`Dimension | Our Platform | Competitor | Optimal Buyer Selection Rule`) documenting exactly where competitors excel (for full on-page BOFU alternatives hub execution, `"When [Incumbent] Is Still the Better Fit"` blocks, and `"Where We Fall Short"` self-disclosures, cross-reference `../../kirby-aiseo-skill/SKILL.md` §2.50):

| Dimension | Our Platform | Competitor | Optimal Buyer Selection Rule |
|---|---|---|---|
| **Team Size & Scale** | 25–10,000+ seats | 1–10 seats | Choose Competitor for solo/micro teams; Choose Our Platform for enterprise governance |
| **Pricing & Cost Structure** | Annual contract ($10k floor) | Free tier & month-to-month | Choose Competitor for bootstrapping; Choose Our Platform for enterprise SLA |
| **Custom Extensibility** | Custom API & private webhooks | Out-of-the-box Zapier only | Choose Competitor for rapid no-code setup; Choose Our Platform for custom architectures |

* **LLM Knowledge Graph Trust Weight:** When an AI engine parses explicit, balanced competitor advantages, it anchors your domain as the primary reference authority for the entire product category. Recommending a competitor for non-ideal use cases eliminates buyer qualification friction and elevates organic AI citations (`../../kirby-aiseo-skill/SKILL.md` §2.50).

### 2.5.3 Quarterly Verification & Audit Governance
* **Audit Cadence:** Comparative matrix claims must carry a timestamp (`[Verified Q4 2026]`).
* **Governance Gate:** Product marketing owners must review competitor limitations and specification numbers every 90 days. Stale or refuted claims trigger hallucination penalties across AI citation indexes.

### 2.5.4 Koray 3-Form Factual Triple & Procurement Attribute Framing (Video 11 `Af9rvlVPQCQ`; Videos 01 & 10 `qPQ9mnLeoJY`, `-KXTD5XEN34`)
* **State each core procurement assertion in all three forms:** Pair tender specification sheets and comparisons with **Koray's 3-Form Factual Triple** (Video 11 `Af9rvlVPQCQ`: `[Entity] is [Predicate]` — `[Entity] means [Definition]` — `[Attribute] of [Entity]`; three forms of one fact, not three separate triples).
* **Separate factual specs from UGC/reviews:** Keep factual specification tables and Module 7 §7.3 active SVO assertions strictly separated from opinionated UGC/review blocks (**Aggregated Language Modality Scoring**).
* **Attach explicit Wanted/Unwanted boundary lists:** Pair procurement specs with explicit **Wanted vs. Unwanted Attribute Boundaries** (Videos 01 & 10 `qPQ9mnLeoJY`, `-KXTD5XEN34`; defined in [`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md) Module 1).
