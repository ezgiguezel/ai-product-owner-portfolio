# FitRight – Backlog Review (2026-11-30)

Automated quality review of all active items in [`/backlog`](../backlog/README.md), in preparation for the next refinement meeting.
The story files themselves were **not** changed – all suggestions below are proposals for the Product Owner and team (*AI suggests, the PO decides*).

**Scope:** 15 user stories / spikes. The epics FR-008 and FR-013 are checked only for their goal and remaining scope (epics are never pulled into a sprint, see [DoR](../docs/definition-of-ready.md)). The closed / replaced items FR-004, FR-010 and FR-015 are out of scope.

**Review criteria**

1. **Format** – written as *As a [persona/role] … I want … so that …*
2. **Acceptance criteria** – clear, testable *Given / When / Then*, every exception has a defined outcome
3. **Size** – fits into one sprint (INVEST; team guideline ≤ 8 SP, re-estimated by the team)
4. **Business value** – the benefit is clear and can be linked to a FitRight KPI (see [Product Goal & KPIs](../README.md#product-goal--kpis))

Where relevant, findings refer to the criteria of the [Definition of Ready](../docs/definition-of-ready.md) (e.g. *DoR #6*).

**Context since the last review:** The PO decisions of 2026-11-12 were applied (new stories FR-004a, FR-008a, FR-008b, FR-013a, spike FR-015a, DoR, discovery backlog). There have been **no backlog changes since then**, so all 7 "open points" from the [PO decision log](../docs/po-decision-log.md#open-points--not-decided-in-this-round) are still open. This review looks again at all stories, including the new ones and the links between stories.

---

## 1. Summary

| Story ID | Title | Status | Main issue |
|---|---|---|---|
| [FR-001](../backlog/FR-001.md) | Classify free-text return reasons | ⚠️ Needs work (minor) | Marked *Ready*, but the labeled test set for AC3 still does not exist (DoR #6); "unclear" is not one of the defined categories in AC1; AC4 (personal data removal) has no measurable criterion |
| [FR-002](../backlog/FR-002.md) | Fit hint on the product detail page | ⚠️ Needs work | Threshold logic has gaps: if "too tight / too long / too short" is dominant, no AC applies; an article with 45 % "too small" and 45 % "too large" gets the hint **"True to size"** – a misleading hint |
| [FR-003](../backlog/FR-003.md) | Review and approve fit hints | ✅ Ready | Minor: mapping of articles to "my categories" still not described; behavior when an approved hint is no longer supported by new data is open |
| [FR-004a](../backlog/FR-004a.md) | Import supplier size charts per article | ❌ Needs work | No story in R1 actually **uses** the imported measurements (FR-002/FR-003/FR-006 work with returns and order history) – value for R1 unclear; 3 open questions; AC1 only covers charts that arrive together with the article |
| [FR-005](../backlog/FR-005.md) | A/B test for fit hint impact | ⚠️ Needs work | Marked *Ready*, but the team re-estimation of 3 SP is still pending (assignment + tracking + DWH attribution + report); guardrail defined twice in conflicting ways ("≥ 2.9 %" vs. "no decrease vs. group A") |
| [FR-006](../backlog/FR-006.md) | Personal size recommendation | ❌ Needs work | No tracking of shown / ordered recommended size – the KPIs *recommendation adoption* and *accuracy* (and spike FR-015a) cannot be measured; AC2b rule "difference of more than one size" can never trigger; AC3 adds a back-in-stock notification feature; 8 SP at the limit |
| [FR-007](../backlog/FR-007.md) | Explain the size recommendation | ✅ Ready | Minor: depends on FR-006, which is not Ready yet |
| [FR-008a](../backlog/FR-008a.md) | Size recommendation for menswear | ⚠️ Needs work | Conversion between size systems undefined (history in S/M/L, article in 48/50/52); AC3 quality gate has no outcome if it fails; letter sizes not covered |
| [FR-008b](../backlog/FR-008b.md) | Size recommendation for shoes (length only) | ⚠️ Needs work | Same gaps as FR-008a: EU ↔ UK ↔ US conversion and brand differences undefined; quality gate without failure outcome; 8 SP placeholder at the limit |
| [FR-009](../backlog/FR-009.md) | Fit profile for new customers | ⚠️ Needs work | AC1 ("no order history") contradicts FR-006 AC5 (entry point for customers with < 2 kept items); "supported category" undefined; no AC for how good the questionnaire-based recommendation must be or what happens if the brand is unknown |
| [FR-011](../backlog/FR-011.md) | Consent and opt-out | ⚠️ Needs work (minor) | DPO sign-off still pending (DoR #6); re-ask behavior after "Not now" undefined; unclear whether body-data consent (FR-009 AC4) is the same consent or a separate one |
| [FR-012](../backlog/FR-012.md) | Multi-size warning in the cart | ⚠️ Needs work (minor) | Undefined case: recommended size is **not** one of the sizes in the cart; AC6 still links to a "size chart" although that story was rejected |
| [FR-013a](../backlog/FR-013a.md) | Top fit problems in my category | ⚠️ Needs work | Story says "highest share of size-related returns", AC1 sorts by "highest item return rate"; return rate of the last 30 days is biased by the 30-day return window; not estimated; "low data" threshold differs from FR-002 |
| [FR-014](../backlog/FR-014.md) | "Did it fit?" feedback | ⚠️ Needs work (minor) | KPI *customer satisfaction with fit (≥ 4.2 / 5)* cannot be measured with the 3-option answer; e-mail consent basis still unclear (DPO); conflict "fits well" feedback + later return undefined |
| [FR-015a](../backlog/FR-015a.md) | Analyze wrong size recommendations (spike) | ✅ Ready | Question, time-box and output defined. Note: depends on FR-006 storing the recommended size (see FR-006) |

**Result:** 3 Ready · 4 Needs work (minor gaps) · 8 Needs work (functional gaps or rewrite)

**Epics (no status – not sprint items)**
- [FR-008](../backlog/FR-008.md): goal, KPIs and remaining scope are clear. The 40 SP placeholder is no longer meaningful after the split (only 13 SP are sliced) – consider "remaining scope: not estimated".
- [FR-013](../backlog/FR-013.md): fine. "Recommendations which articles should be delisted" in the remaining scope is a solution idea without validated value – candidate for the [discovery backlog](../backlog/discovery.md) at the next decision round.

**Cross-story observations**
- **R1 is less ready than the status suggests:** 3 of the 4 *Ready* R1 stories (FR-001, FR-002, FR-005) still have open points, and FR-004a is *New*.
- **The same terms are defined differently across stories:** "size-related returns" (FR-002, FR-013a), the 30-returns threshold (FR-002 vs. FR-013a), "my categories" (FR-003, FR-013a), "supported category" (FR-009), consent types (FR-005, FR-009, FR-011, FR-014).
- **Measurement gap in R2/R3:** FR-006 does not track the recommended size, but FR-008a/b (quality gates), FR-015a (baseline) and two README KPIs depend on it.

---

## 2. Stories that need work – problems and improved versions

Legend: *unchanged* = AC stays as in the story file · ✏️ = changed · ➕ = new. Values in **[brackets]** are proposals that the PO / team must confirm.

### FR-001 – Classify free-text return reasons into fit categories

**Problems**
- DoR #6: the labeled test set (1,000 comments) for AC3 is still listed as a dependency "to be created" – the story cannot be accepted without it. Status *Ready* is premature.
- AC1 says "exactly one fit category", AC2 then stores "unclear", which is not one of the 7 categories – contradiction for the implementation and for FR-002/FR-013a.
- AC4 is not verifiable: how does the team prove that personal data was removed?

**Improved version**

> **As a** Category Manager,
> **I want** free-text return comments to be automatically classified into fit categories ("too small", "too large", "too tight", "too long", "too short", "true to size", "not fit-related"),
> **so that** I can see the real fit problems of an article instead of only the generic reason codes.

**Acceptance Criteria**
- **AC1 – Classification of new return comments** ✏️
  - **Given** a return with a free-text comment is registered in the returns system
  - **When** the nightly classification job runs
  - **Then** the comment is assigned exactly one of the 7 fit categories **or the status "unclear"** (see AC2), plus a confidence score between 0 and 1
  - **And** the result is stored together with article ID, size and return date
- **AC2 – Low confidence** – *unchanged* (confidence < 0.7 → "unclear", not used for fit hints).
- **AC3 – Quality threshold** – *unchanged* (≥ 85 % accuracy on the labeled test set).
- **AC4 – Personal data** ✏️
  - **Given** a labeled test set of **[200]** comments containing personal data (names, phone numbers, e-mail and postal addresses)
  - **When** the comments are processed
  - **Then** at least **[95 %]** of the personal data items are removed before the comment is sent to the classification model
  - **And** the original comment is not stored outside the returns system

**Definition-of-Ready prerequisite:** labeled test set (owner: Customer Service + data team, due date before sprint planning).

---

### FR-002 – Show fit hint on the product detail page

**Problems**
- **Gap:** if "too tight", "too long" or "too short" reaches ≥ 60 %, AC1 does not apply and AC2 does not apply either ("no category exceeds 60 %" is false) → undefined behavior.
- **Misleading hint:** with 45 % "too small" and 45 % "too large", AC2 shows "True to size". The article has a clear fit problem – the hint could increase returns and damage trust.
- "Classified size-related returns" is not defined: do "true to size", "not fit-related" and "unclear" count?
- The example text in the story ("most customers recommend one size up") differs from the text in AC1.

**Improved version**

> **As a** customer browsing a product page,
> **I want** to see a short hint on how the item fits (e.g. "Runs small – we recommend one size up"),
> **so that** I can choose the right size before ordering and avoid a return.

**Definition (new, also for FR-013a):** *fit-classified returns* = returns classified by FR-001 as "too small", "too large", "too tight", "too long", "too short" or "true to size". "Not fit-related" and "unclear" are excluded.

**Acceptance Criteria**
- **AC1 – Runs small / runs large** ✏️
  - **Given** an article has at least 30 fit-classified returns
  - **And** at least 60 % of them are "too small" (or "too large")
  - **When** I open the product detail page
  - **Then** I see "Runs small – we recommend one size up" (or "Runs large – we recommend one size down") directly above the size selector
- **AC2 – True to size** ✏️
  - **Given** an article has at least 30 fit-classified returns
  - **And** "too small" and "too large" are each below **[20 %]**
  - **When** I open the product detail page
  - **Then** I see the hint "True to size"
- **AC2b – Mixed or other fit signals** ➕
  - **Given** an article has at least 30 fit-classified returns
  - **And** neither AC1 nor AC2 applies (e.g. 45 % too small and 45 % too large, or "too long" is dominant)
  - **When** I open the product detail page
  - **Then** no fit hint is shown
  - **And** the article is listed for the Category Manager in FR-003 as "no clear fit direction"
- **AC3 – Not enough data** – *unchanged* (wording: "fewer than 30 fit-classified returns").
- **AC4 – Only approved hints** – *unchanged*.
- **AC5 – Mobile** – *unchanged*.

---

### FR-004a – Import supplier size charts per article

**Problems**
- **Business value in R1 unclear:** the "so that" promises better fit hints and recommendations, but no R1 or R2 story uses garment measurements (FR-002/FR-003 use return reasons, FR-006 uses order history). Without a consumer, the data is imported but changes nothing for the KPIs.
- The 3 open questions (categories, mandatory measurements per category, CSV template) block estimation (DoR #8). The 5 SP placeholder is not reliable.
- AC1 only covers the size chart that arrives at article creation – late or corrected charts are not covered.
- AC3 only checks decreasing values; identical values for two sizes are also implausible.
- AC4 (coverage reporting) is a separate reporting feature and makes the story bigger than needed for the first slice.

**Recommendation:** Give the data a concrete R1 consumer – the Category Manager's review of fit hints (FR-003) – and move coverage reporting into a follow-up story. Later, FR-008a/b can use the same data for size-system conversion (see below). Alternatively, the PO moves FR-004a out of R1.

**Improved version**

> **As a** Category Manager,
> **I want** the supplier's measurements per size (e.g. chest, waist, length in cm) to be imported for every new article and shown next to the proposed fit hint,
> **so that** I can check whether a "runs small" or "runs large" hint is caused by the garment cut before I approve it and use the measurements in supplier talks.

**Acceptance Criteria**
- **AC1 – Import of valid size chart** ✏️
  - **Given** a supplier delivers a size chart in the agreed CSV template for an article in a category in scope for R1 **[e.g. womenswear tops, trousers, dresses]**
  - **When** the import runs (at article creation or when a corrected chart is delivered later)
  - **Then** the measurements per size are stored with the article (latest version wins, previous version kept in the history) and are visible in the backoffice article view
- **AC2 – Missing mandatory measurements** – *unchanged*.
- **AC3 – Implausible values** ✏️
  - **Given** a measurement does not increase from a smaller to the next larger size (e.g. waist of M ≤ waist of S)
  - **When** the import runs
  - **Then** the article is flagged "size data implausible" and the values are not shown in the fit hint review
- **AC4 – Measurements in the fit hint review** ➕
  - **Given** an article has a pending fit hint (FR-003) and valid size data
  - **When** I open the hint in the "Fit Hints" view
  - **Then** I see the measurements per size next to the fit category distribution
- *Coverage reporting (old AC4)* → move to a follow-up story.

**Definition-of-Ready prerequisites:** categories in scope, mandatory measurements per category and CSV template agreed with the data team and suppliers.

---

### FR-005 – Track fit hint impact with an A/B test

**Problems**
- The note from 2026-11-12 ("3 SP may be low – re-estimate") has not been resolved, but the story is *Ready* (DoR #7). Persistent assignment, viewport tracking, order **and** return attribution in the DWH, and an A/B report touch at least 3 systems.
- The guardrail is defined twice: "PDP conversion ≥ 2.9 %" (absolute) and "no decrease vs. group A" (relative). These can contradict each other (e.g. both groups at 3.1 %, B slightly lower).
- AC4: it should be explicit that the "no fit hint" rule for non-consenting visitors only applies while the test is running – otherwise these customers never get fit hints after rollout.

**Improved version – split into two stories**

> **FR-005a: Fit hint A/B test – assignment and exposure tracking**
>
> **As a** Product Owner,
> **I want** visitors to be randomly assigned to "no fit hint" (A) or "fit hint" (B) and fit hint views to be tracked per group,
> **so that** the impact of fit hints on returns and conversion can be measured in a clean experiment.

- **AC1 – Group assignment** – *unchanged* (random, persistent 50/50).
- **AC2 – Event tracking** – *unchanged* (`fit_hint_viewed` with article ID, hint type, test group).
- **AC3 – Consent** ✏️
  - **Given** a visitor has not given analytics consent **and the A/B test is running**
  - **When** they open a product page
  - **Then** they see the control experience (no fit hint), no tracking event is sent and they are excluded from the test population
- **AC4 – Test documentation** ✏️
  - **Given** the test is configured in the experimentation tool
  - **When** it is started
  - **Then** hypothesis (–3 pp item return rate), primary metric, guardrail (**PDP conversion of B not lower than A by more than [0.1 pp]**), minimum sample size and planned runtime (≥ 6 weeks + 30 days return window) are documented

> **FR-005b: Fit hint A/B test – order and return attribution and report**
>
> **As a** Product Owner,
> **I want** orders and returns to be linked to the fit hint test group and shown in an A/B report,
> **so that** I can decide based on data whether fit hints reduce the item return rate without hurting conversion.

- **AC1 – Attribution** – old AC3, first part *unchanged* (`fit_test_group` on order lines and return records).
- **AC2 – A/B report**
  - **Given** the test has been running for at least one day
  - **When** I open the A/B report
  - **Then** I see per group: PDP sessions, conversion rate, ordered items, returned items, item return rate, and the status of the guardrail
  - **And** returns are only counted for orders whose 30-day return window has closed, or are marked as "preliminary"

---

### FR-006 – Personal size recommendation for logged-in customers

**Problems**
- **Tracking missing (DoR #9):** no AC stores which size was recommended and whether the customer ordered it. Without this, the KPIs *recommendation adoption (≥ 35 %)* and *recommendation accuracy (≥ 80 %)* cannot be measured, and spike FR-015a has no data.
- **AC2b cannot trigger:** a fit hint only ever shifts by one size, so "a difference of more than one size" never happens. The real edge case is a missing size (history S + "runs large" → XS not offered).
- **AC2 / AC1 gap:** AC1 requires 2 kept items in the *category*, AC2 uses the *brand*. Undefined: what if there is no history for this brand?
- **AC3 adds a new feature** (back-in-stock notification) – unless this already exists in the shop, it is scope creep.
- 8 SP is at the limit (note from 2026-11-12) – with tracking added, the story will be larger.

**Improved version – split backend and frontend**

> **FR-006a: Calculate a personal size recommendation**
>
> **As a** logged-in customer with previous orders,
> **I want** the shop to calculate my size for an article from the items I kept and returned,
> **so that** I can order the size that fits me without ordering several sizes.

- **AC1 – Based on kept and returned items** – old AC2 *unchanged*.
- **AC2 – No history for this brand** ➕
  - **Given** I have kept at least 2 items in the category but none of this brand
  - **When** the recommendation is calculated
  - **Then** it is based on my category history **[and the brand's size chart, if available (FR-004a)]**
- **AC3 – Article fit hint is considered** ✏️
  - **Given** my history-based size is L and the article has the approved fit hint "Runs large"
  - **When** the recommendation is calculated
  - **Then** the recommendation is M (one size down)
  - **And** if the adjusted size is not offered for this article, no personal recommendation is returned
- **AC4 – Performance** – old AC4 *unchanged* (≤ 300 ms p95, page loads without the service).

> **FR-006b: Show the personal size recommendation on the product page**
>
> **As a** logged-in customer with previous orders,
> **I want** to see my recommended size highlighted on the product page,
> **so that** I can order the size that fits me without ordering several sizes.

- **AC1 – Recommendation shown** – old AC1 *unchanged*.
- **AC2 – Size not available** ✏️
  - **Given** my recommended size is sold out
  - **When** I open the product page
  - **Then** I see "Your recommended size [size] is currently sold out" and no other size is recommended instead
  - *(Back-in-stock notification only if the existing shop feature can be reused – otherwise out of scope.)*
- **AC3 – Not enough data (fallback)** – old AC5 *unchanged*.
- **AC4 – Tracking** ➕
  - **Given** a personal recommendation is shown and analytics consent is given
  - **When** the product page is displayed and when an order is placed
  - **Then** the event `size_reco_shown` (article ID, recommended size) is sent
  - **And** each order line stores `recommended_size` (or empty), so that adoption and accuracy can be calculated in the DWH

---

### FR-008a – Personal size recommendation for menswear

**Problems**
- **Size-system conversion undefined:** AC2 says the size is shown "in the article's own size system", but not how a history in S/M/L is translated into 48/50/52 or 32/34 (or between brands). This is the core difficulty of the story.
- Letter sizes (S/M/L/XL) – the most common system in menswear tops – are not mentioned.
- AC3 quality gate: no outcome if accuracy is below 80 % (DoR #4).
- Tracking (adoption/accuracy) relies on FR-006 – add it there (see above) and reference it.

**Improved version**

> **As a** logged-in customer buying menswear,
> **I want** to see a personal size recommendation on menswear product pages,
> **so that** I order the right size the first time and do not need to return the item.

- **AC1 – Recommendation in menswear** – *unchanged*.
- **AC2 – Menswear size systems** ✏️
  - **Given** the article uses letter sizes (S–XXL), numeric sizes (e.g. 48/50/52) or waist/length (e.g. 32/34)
  - **When** the recommendation is calculated
  - **Then** the recommended size is shown in the article's own size system
- **AC2b – Conversion between size systems** ➕
  - **Given** my kept items use a different size system than the article (e.g. history "M", article "50")
  - **When** the recommendation is calculated
  - **Then** the size is converted using **[the brand's size chart (FR-004a) / a central conversion table]**
  - **And** if no conversion is available, no personal recommendation is shown and the FR-006 fallback applies
- **AC3 – Quality gate before go-live** ✏️
  - *unchanged* (backtest ≥ 80 % accuracy) **And** if the backtest is below 80 %, the recommendation is not activated for menswear and the results are documented for FR-015a
- **AC4 – Fallback** – *unchanged*.
- **AC5 – Tracking** ➕ – the same tracking as FR-006b AC4 applies, with category "menswear".

---

### FR-008b – Personal size recommendation for shoes (length only)

**Problems**
- Same as FR-008a: AC2 does not define how a history in EU 42 becomes a recommendation for an article in UK 8, and shoe sizes differ strongly between brands.
- AC4 quality gate has no outcome if it fails.
- 8 SP placeholder (review estimate 5–8) is at the limit – if conversion logic is needed, consider splitting "same size system" and "conversion" into two stories.

**Improved version**

> **As a** logged-in customer buying shoes,
> **I want** to see a personal shoe size recommendation on shoe product pages,
> **so that** I order the right shoe size the first time and do not need to return the shoes because they are too small or too large.

- **AC1 – Recommendation for shoes** – *unchanged*.
- **AC2 – Shoe size systems** – *unchanged*.
- **AC2b – Conversion between size systems and brands** ➕
  - **Given** my kept shoes use a different size system or brand than the article (e.g. history EU 42 from brand X, article UK sizes from brand Y)
  - **When** the recommendation is calculated
  - **Then** the size is converted using the foot length in cm from the brands' size charts **[FR-004a]**, rounded to the nearest available size (including half sizes)
  - **And** if no foot length is available for one of the brands, no personal recommendation is shown and the FR-006 fallback applies
- **AC3 – Length only** – *unchanged*.
- **AC4 – Quality gate before go-live** ✏️ – *unchanged* **And** if the backtest is below 80 %, the recommendation is not activated for shoes and the results are documented for FR-015a.
- **AC5 – Fallback** – *unchanged*.
- **AC6 – Tracking** ➕ – the same tracking as FR-006b AC4 applies, with category "shoes".

---

### FR-009 – Fit profile for new customers

**Problems**
- **Contradiction with FR-006:** AC1 shows the entry point only for customers with *no order history*; FR-006 AC5 shows it for everyone without a fit profile who has kept fewer than 2 items. Also, for guests the shop cannot know the order history.
- "Supported category" is undefined (still open from the last review).
- No AC defines **how** the recommendation is derived from the questionnaire or how good it must be – this is the hardest part and the reason why 5 SP may be low.
- Undefined: what if the customer's "usual brand" is unknown to the shop?
- AC2 / AC3: weight appears as input in AC2 but is optional in AC3 (still open from the last review).

**Improved version**

> **As a** new or occasional customer without enough order history,
> **I want** to enter a few details about my body and fit preferences,
> **so that** I also receive a size recommendation for my first orders and do not need to order several sizes.

- **AC1 – Entry point** ✏️
  - **Given** I have no fit profile and no personal recommendation is available for me (FR-006 AC5), or I am not logged in
  - **When** I open a product page in a supported category **[R2: womenswear tops, trousers, dresses]**
  - **Then** I see the link "Find your size in 30 seconds"
- **AC2 – Short questionnaire** ✏️
  - **Given** I opened the fit profile questionnaire
  - **When** I enter at least my height and my usual size in one brand from a list of **[top 50]** brands, and optionally weight and fit preference ("tight", "regular", "loose")
  - **Then** I see a size recommendation for the current product immediately after submitting
- **AC2b – Brand not in the list** ➕
  - **Given** my usual brand is not in the list
  - **When** I choose "Other brand"
  - **Then** I can enter my usual letter size, and the recommendation is based on the article's size chart **[FR-004a]**; if no size chart exists, I see "We can't recommend a size for this item yet" and the fit hint (FR-002) if available
- **AC3 – Validation** ✏️ – height 140–210 cm, weight 35–200 kg, inline error, cannot submit (the "optional fields" rule moved to AC2).
- **AC4 – Save profile** – *unchanged* (consent per FR-011, see below).
- **AC5 – Guest usage** – *unchanged*.
- **AC6 – Quality gate before go-live** ➕
  - **Given** a test group of **[200]** customers with known kept sizes
  - **When** the questionnaire-based recommendation is evaluated
  - **Then** at least **[70 %]** of recommendations match the kept size

---

### FR-011 – Consent and opt-out for personalized size recommendations

**Problems**
- DoR #6: consent text not yet aligned with the Data Protection Officer.
- After "Not now": when is the customer asked again? Every page view would be annoying; never again loses adoption.
- FR-009 AC4 requires "explicit consent to store my body data". It is unclear whether this is the same consent as AC1 here (order and return data) or a separate one – body data is more sensitive, and the GDPR guardrail in the README requires explicit consent.

**Improved version**

> **As a** customer,
> **I want** to decide whether my order, return and body data is used for size recommendations,
> **so that** I stay in control of my personal data.

- **AC1 – Ask for consent** – *unchanged* (order and return data).
- **AC1b – Re-ask after "Not now"** ➕
  - **Given** I selected "Not now"
  - **When** I open product pages in the next **[90]** days
  - **Then** the consent dialog is not shown again; I can still opt in via my privacy settings at any time
- **AC1c – Separate consent for body data** ➕
  - **Given** I want to save a fit profile with body data (FR-009 AC4)
  - **When** I submit the questionnaire
  - **Then** I am asked for a separate, explicit consent to store my body data, independent of AC1
- **AC2 – No consent** – *unchanged*.
- **AC3 – Withdraw consent** – *unchanged* (also covers the body data consent).
- **AC4 – Audit** – *unchanged*.

**Definition-of-Ready prerequisite:** DPO sign-off on both consent texts.

---

### FR-012 – Warn when the same item is ordered in several sizes

**Problems**
- **Undefined case:** the customer has M and L in the cart, but the recommended size is S. AC2 "Keep only size S" would remove everything and leave a size that is not in the cart.
- AC6 links to "the size chart / fit profile questionnaire". The size chart story was rejected (PO decision #8) – the link target must be clarified (still open from the last review).

**Improved version** (story text unchanged)

> **As a** customer who is unsure about the size,
> **I want** to be informed when I have the same item in my cart in several sizes and get help choosing one,
> **so that** I can avoid an unnecessary return.

- **AC1 – AC5** – *unchanged*.
- **AC2b – Recommended size not in the cart** ➕
  - **Given** my cart contains the article in several sizes and my recommended size is none of them
  - **When** I open the cart
  - **Then** the hint shows "Based on your data, [size] should fit you best." with the button "Switch to size [size]", which replaces all sizes of this article with one item in the recommended size (if in stock)
- **AC6 – Neither recommendation nor fit hint** ✏️
  - **Given** neither a personal recommendation nor an approved fit hint is available
  - **When** the cart contains the article in several sizes
  - **Then** the hint shows "You have this item in [n] sizes." with a link to the fit profile questionnaire (FR-009)
- **AC7 – Tracking** – *unchanged* (add the action "switch size").

---

### FR-013a – Top fit problems in my category

**Problems**
- **Inconsistent ranking:** the story wants the articles "with the highest share of size-related returns", AC1 ranks by "highest item return rate". These are different lists (an article with 70 % return rate may have mostly non-fit returns).
- **Biased metric:** "return rate in the last 30 days" counts items shipped in the last days that cannot have been returned yet – fresh articles look better than they are.
- "Low data" threshold (30 returns) is based on all returns, FR-002 uses 30 fit-classified returns – the same article may be "low data" here and get a fit hint there.
- "My categories" mapping not described (same as FR-003). Not estimated (DoR #7).

**Improved version**

> **As a** Category Manager,
> **I want** to see the articles in my categories with the highest share of size-related returns, including the distribution of fit categories,
> **so that** I can address fit problems with suppliers during the season instead of waiting for the monthly report.

- **AC1 – Article ranking** ✏️
  - **Given** I am logged in to the backoffice with the role "Category Manager"
  - **When** I open "Return Insights"
  - **Then** I see the 50 articles of my categories with the **highest number of size-related returns** (too small / too large / too tight / too long / too short) in the selected period, with columns: article, brand, supplier, shipped items, item return rate, share of size-related returns
  - **And** the item return rate only includes items whose 30-day return window has closed
- **AC2 – Fit category distribution** – *unchanged*.
- **AC3 – Filter** – *unchanged*.
- **AC4 – Data freshness** – *unchanged*.
- **AC5 – Minimum data** ✏️
  - **Given** an article has fewer than 30 fit-classified returns (definition as in FR-002) in the selected period
  - **When** it is listed
  - **Then** it is marked "low data" and the fit distribution is shown greyed out

---

### FR-014 – "Did it fit?" feedback after delivery

**Problems**
- **KPI mismatch:** the README measures *customer satisfaction with fit* as "≥ 4.2 / 5" via the post-delivery "Did it fit?" survey. This story only collects "too small / fits well / too large" – the KPI cannot be calculated.
- "Marketing / service e-mails" is ambiguous; the legal basis must be clarified with the DPO (still open).
- Undefined: the customer clicks "fits well" and returns the item afterwards with "too small".

**Improved version**

> **As a** customer who received an order,
> **I want** to quickly tell the shop how the items fit,
> **so that** my future size recommendations become more accurate.

- **AC1 – Feedback request** ✏️
  - **Given** my order was delivered 5 days ago
  - **And** I have consented to **[service e-mails – legal basis confirmed by DPO]**
  - **When** the daily feedback job runs
  - **Then** I receive an e-mail asking "Did it fit?" for up to 3 fashion items of the order
- **AC2 – One-click feedback** – *unchanged*.
- **AC2b – Satisfaction rating** ➕
  - **Given** I submitted fit feedback for at least one item
  - **When** the thank-you page is shown
  - **Then** I can optionally rate "How satisfied are you with the fit?" on a scale of 1–5, and the rating is stored for the KPI *customer satisfaction with fit*
  - *(Alternative for the PO: change the KPI definition to "share of 'fits well' answers".)*
- **AC3 – Usage in recommendations** – *unchanged*.
- **AC4 – Returned items** – *unchanged*.
- **AC5 – Feedback followed by a return** ➕
  - **Given** I gave fit feedback for an item and return it later
  - **When** the return is registered
  - **Then** the return reason replaces my feedback for this item in the recommendation logic

---

## 3. Top 3 recommendations for the next refinement meeting

1. **Make R1 really Ready before the next sprint planning.**
   Four R1 items have open points, although three of them are marked *Ready*: FR-002 (threshold gaps and the misleading "True to size" case), FR-001 (labeled test set, "unclear" status), FR-005 (re-estimate – proposed split into 005a/005b) and FR-004a (no R1 consumer for the data). Suggested order: decide on FR-004a scope first (keep in R1 with the FR-003 consumer, or move out), then fix FR-002 – it is the story customers will see. Only move stories to *Ready* when every DoR criterion is met.

2. **Agree on shared definitions and one DPO session.**
   Several gaps come from terms that each story defines differently. Add a short glossary to the backlog README: *fit-classified / size-related returns*, the 30-returns threshold, "my categories", "supported categories" per release, and the size-system conversion rule (FR-006, FR-008a/b, FR-009). Bundle all consent questions into **one** meeting with the Data Protection Officer: FR-011 (texts, re-ask, separate body-data consent), FR-009 AC4, FR-014 (e-mail legal basis) and FR-005 AC4.

3. **Close the measurement gap for R2/R3 before building more recommendation features.**
   FR-006 does not store the recommended size, but the KPIs *recommendation adoption* and *accuracy*, the quality gates of FR-008a/b and the baseline of spike FR-015a all depend on it. Add the tracking AC to FR-006 (and split FR-006 into backend/frontend to stay ≤ 8 SP), define what happens when a quality gate fails, and align FR-014 with the KPI *customer satisfaction with fit*.
