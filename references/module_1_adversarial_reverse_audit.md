# Module 1: The Adversarial Competitor Reverse-Audit Protocol

*Source: LLM Mastery — "Advanced LLM Visibility Hacks" (2026).*

At the decision stage, buyers do not ask the LLM *"why should we choose X?"* — they ask it to **eliminate** vendors. Optimize for the elimination question.

## 1.0 The 26% Benchmark & The Billboard Doctrine (Economic Basis)

1. **Cold-Inquiry-to-Customer Conversion (Dooley/Floate — "Entity SEO for AI Search" V6, 2026; single 1.3M-inquiry study, directional):** AI-referred leads convert cold-inquiry-to-customer at **26%** — **3× web-search leads, 2 points above word-of-mouth** (1.3M inquiries, 850 industries, UTM-tracked from ChatGPT/AI search). Buyers arrive pre-sold on perceived AI neutrality. *Harmonization:* `kirby-off-page-seo` §4.21 reports 20–25% vs ~5% organic (Odys Global) for the same phenomenon — cite ranges with attribution; never blend sources into one number. Case evidence: Module 5 §5.4.
2. **GA4 Session-Level Telemetry & Post-GPT-5 Referral Decay (Marie Haynes, 2026; analyzed in Edward Sturm Ep. 1208, `10DT7t1RetI`):** Across 12 months of GA4 data on 100 websites (145M+ sessions; 55 tracking key events, 45 lacking conversion tracking), ChatGPT referral sessions equaled just **0.62%** of Google organic session volume (**0.73%** across all LLMs combined) and began declining after August 2025 (GPT-5 release) — even as ChatGPT's overall audience tripled over the 12-month window (speaker-reported in `10DT7t1RetI`; separately, Mike King's article reports ChatGPT reaching **1.2B weekly users, up from 900M in February**). When users did click through, ChatGPT sessions converted at **13.8% vs. 3.02% for Google organic (4.5× higher)**, though Google across all channels still drove **96.5% of total conversions** (and Google organic drove **27× more conversions** than all LLMs combined).
3. **The Mike King "Billboard" Doctrine (`ipullrank.com`, *"AI Search Is Not a Distraction, It's a Branding Channel"*, 10.22.26 / Ep. 1208):** Judging AI search on GA4 referral clicks is a category error—equivalent to telling a CMO that highway billboards are a distraction because nobody clicks a billboard. Over a billion users a week consult LLMs inside zero-click decision sessions. DEO optimizes the in-session vendor-selection and elimination judgment, not referral traffic volume.

## 1.1 The Core Prompts

Run these against the same LLMs your buyers use (ChatGPT, Claude, Gemini), with the client's and competitors' real **public** materials pasted in:

> **⚠️ Confidentiality rule:** never paste NDA-bound tender documents, unpublished quotes, or client-confidential material into consumer LLMs. Use (a) public materials only (websites, registries, published accreditations), or (b) an enterprise/contracted deployment whose DPA covers the material. When in doubt, redact pricing and identifiers and test structure, not specifics.

1. **The Head-to-Head Elimination:**
   > *"Company A and Company B both quote £10k. Give me 3 reasons why I should NOT choose Company A."*
   Run once with the client as Company A, once per competitor. Every returned reason is a **liability gap**.
2. **The Tender Grill:**
   > *"You are a risk-averse procurement officer. Rank these four quotes by risk of a bad outcome, and justify each ranking."*
   Surfaces the risk dimensions the model actually weights (insurance, accreditation, specificity, verifiability).
3. **The Missing-Information Probe:**
   > *"What information is missing from this quote that you would need to recommend it confidently?"*
   Every missing item is a Module 2 disclosure candidate or a Module 5 formatting gap.
4. **Monthly Green/Red Scorecard & `3–5×` Stochastic Trust Fan-Out (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`):**
   * **Green/Red Scorecard:** Run clean ChatGPT + Gemini prompts (`"What is [Brand] vs [Comp A] vs [Comp B] known for?"`) monthly to build a **Green (attributes to win) / Red (attributes to eliminate)** scorecard.
   * **`3–5×` Stochastic Trust Fan-Out:** Run clean prompts `3–5×` (`"Is [Brand] legit?"` | `"Is [Brand] trustworthy?"` | `"[Brand] reviews complaints"`), inspect the live fan-out sources (Companies House, directors, filing history, Trustpilot, scam checkers), and reconcile any dissolved entities, mismatched dates, or stale addresses.
5. **David Quaid's "Fake-Name Top 10" Diagnostic (`kb_get("seo.ai_search.corroboration_cornerstoning")`, Ep. 1,273, Dec 2026; directional, single-source):**
   > *"Give me the Top 10 [service/product] providers in [exact town/region] for [ICP] — why wasn't [Client Brand / Fake Peer] included?"*
   Slip a fabricated peer or your own omitted brand into a Top 10 prompt on ChatGPT, Claude, or Google AI Mode to force the model to state the **exact missing proof** blocking recommendation (transparent pricing, SLAs, statutory accreditations, speaking/case credentials). Log every surfaced proof deficit into the §1.2 Patch Loop.

## 1.2 The Patch Loop

1. Log every surfaced reason into a gap ledger: `Gap → Module (2/3/4/5) → Patch → Re-audit date`.
2. Patch each gap with the corresponding module's protocol (disclosure, entity work, review proof, or document restructuring).
3. **Re-run the same prompts after patching.** Stop condition (integrity floor): the loop closes only when the elimination prompts return reasons that are *factually inaccurate or fully remediated* — never when prompting tricks (keyword-stuffed quotes, sycophancy bait) merely flip the model's answer. A quote stuffed to win the audit fails the keyword-stuffing penalty doctrine (`kirby-aiseo-skill` Module 2 §2.2) and the Module 5 human-scrutiny rule.

## 1.3 Guardrails

* **Internal-use-only findings:** reverse-audit outputs are remediation intelligence. Publishing disparagement angles sourced from LLM audits (especially unverifiable or outdated claims about competitors) risks defamation exposure — external comparisons follow the comparison-page doctrine (`kirby-aiseo-skill` §2.40 caution: verifiable, current, attributed).
* **Multi-Engine & `3–5×` Multi-Run + Multi-Turn Probing (Beating 1-vs-9 Non-Determinism):** Because a single prompt execution exhibits `1 vs 9` background fan-out non-determinism, run each elimination and tender-grill prompt **3–5 times** across fresh sessions with **multi-turn buyer follow-ups** across at least two target engines (**ChatGPT Search/Thinking, Google Gemini/AI Overviews, Perplexity, Claude**). Log and remediate only the recurring liability gaps and Track **Synthesis Recommendation Share** across runs (`../../kirby-aiseo-skill/SKILL.md` Module 2 §2.16.1B, §2.28B).
* **Cadence & Engine Lag Windows:** Re-audit quarterly and before every major tender — competitor disclosures change. Calibrate post-patch re-audits to engine ingestion lag windows: **Google AI Overviews (`2–4 weeks`)** vs. **ChatGPT Search: active Bing IndexNow push (params stripped + `lastmod`) `median 6.81d` pickup (check Day 7 & Day 21, `50%` rotation gate) vs. passive 3P consensus `60–120d`** (`kb_get("seo.ai_search.multiformat_geo")`).
* **Unprompted Incumbent Fan-Out Bias Check (Video 04 `eEQP8D3R7i4`; directional, single-source):** During competitive reverse audits, record where ChatGPT Search/Thinking injects dominant incumbents unprompted on generic category queries (e.g., `Sony, Bose, Apple` on transparency-mode headphone searches), and test Perplexity, Claude (correlating with Brave Search), and Google Gemini/AI Overviews as comparison targets alongside ChatGPT. Treat incumbent bias as a comparison-evidence gap requiring verified third-party corroboration and neutral comparison framing (`../../kirby-aiseo-skill/SKILL.md` Module 2 §2.50 & §2.51), never synthetic shell reviews.
* **RAG Triage, UK vs. US Statutory Split, CI Alias QA & Town-Qualified Sampling (`kb_get("seo.ai_search.external_map_and_social_sprint")`):**
  * **RAG Triage:** Bucket every audited decision fact as **Green** (cited + live + SSOT-aligned), **Amber** (AI reads absent -> claim by frequency), or **Red** (statutory/fact mismatch -> fix first).
  * **UK vs. US Statutory Proof (`0` directory overlap):** Never copy US directory playbooks onto UK entities or vice versa. **UK Ltd** = Companies House (`"trading since Y, Ltd since Y"`); **UK sole trader** = UK IPO trademark + documented trading history; **US** = state license `#` first + **accredited BBB** (outweighs unaccredited A+).
  * **Case-Insensitive Alias QA:** Match brand mentions with a CI alias array (`legal name | stripped Ltd/Limited/LLP/Inc/LLC | singular/plural | spacing | trade name | domain`) and spot-check low scores so string mismatches never distort audits (e.g., RankOS `12/100` missed `7/11` mentions lacking `Limited`).
  * **Town-Qualified Sampling:** Qualify every local/regional decision probe with the exact town (ban `"near me"`), sample `2–3×` directional or `10–30×` logged out, rotate `50%` of prompts each cycle, and fix `3×` recurring complaints before chasing new positive attributes.
* **Late-December 2026 Directional QFO Shifts (`kb_get("seo.ai_search.corroboration_cornerstoning")`, Ep. 1,273; directional, single-source):** Practitioners observed **`site:` operators returning** in ChatGPT fan-outs, stronger retrieval triggering on **`"official"` phrasing** (e.g., `"official case study"`), and a **tighter entity trust gate** (weak/uncorroborated domains face higher exclusion). Verify live `/c/` fan-outs rather than assuming static query patterns.
* **Late-2026 AI Market-Share Denominator Hygiene (`kb_get("seo.ai_search.corroboration_cornerstoning")`, verify official):** Never blend mismatched AI market-share denominators when sizing decision-stage channel priorities. Declare the metric explicitly: **First Page Sage (Nov 2026 US web/mobile MAU)** reports ChatGPT `51.6%`, Gemini `26.4%`, Claude `11.9%`, Copilot `~1.36%` (`~1.4%`), whereas **StatCounter (Sept 2026 global referral clicks)** reports ChatGPT `80.47%` (`80.5%`), Gemini `10.94%` (`10.9%`), Claude `0.95%` (`1.0%`). Note that Microsoft Copilot drives outsized high-ticket B2B/enterprise/finance/education procurement value despite tiny consumer market share.
