# FitRight – Backlog Review (2026-12-07)

Automated weekly quality review of all items in [`/backlog`](../backlog/README.md), in preparation for the next refinement meeting.
The story files themselves were **not** changed – everything below is a proposal for the Product Owner and the team.

**Review criteria** (aligned with the [Definition of Ready](../docs/definition-of-ready.md))

1. **Format** – *As a … I want … so that …* with a concrete persona / role
2. **Acceptance criteria** – clear, testable *Given / When / Then*, including edge cases and fallbacks (DoR #3, #4)
3. **Size** – INVEST; estimated by the team and ≤ 8 SP (DoR #7)
4. **Business value** – clear benefit, linked to a FitRight KPI (see [main README](../README.md#product-goal--kpis)); KPI tracking defined where relevant (DoR #2, #9)

Dependencies (DoR #5), external prerequisites (DoR #6) and open questions (DoR #8) are checked as part of these criteria.

**Context since the last review:** No backlog file has changed since the PO decisions of 2026-11-12 (last commit on `/backlog` and `/docs`: 2026-11-12). All 7 [open points](../docs/po-decision-log.md#open-points--not-decided-in-this-round) from the decision log are therefore still open. This review applies the new Definition of Ready for the first time – which is stricter than the criteria used on 2026-11-12, so some stories that were rated *Ready* last time are now rated *Needs work*.

---

## 1. Summary

| Story ID | Title | Backlog status | Review status | Main issue |
|---|---|---|---|---|
| [FR-001](../backlog/FR-001.md) | Classify free-text return reasons | Ready | ⚠️ Needs work (minor) | Labeled test set for AC3 still not available (DoR #6); no outcome when the nightly job fails |
| [FR-002](../backlog/FR-002.md) | Fit hint on the product detail page | Ready | ⚠️ Needs work (minor) | AC1 and AC2 both apply at exactly 60 %; no outcome when "too tight / too long / too short" dominate |
| [FR-003](../backlog/FR-003.md) | Review and approve fit hints | Ready | ⚠️ Needs work (minor) | "My categories" mapping still undefined; no rule when an approved hint changes after new returns |
| [FR-004a](../backlog/FR-004a.md) | Import supplier size charts | New | ❌ Needs work | Open questions unresolved for 25 days (R1 risk); no R1 story actually uses the imported measurements |
| [FR-005](../backlog/FR-005.md) | A/B test for fit hint impact | Ready | ⚠️ Needs work (minor) | 3 SP not yet re-estimated; dependencies missing; AC4 withholds fit hints because of *analytics* consent; hints approved mid-test not handled |
| [FR-006](../backlog/FR-006.md) | Personal size recommendation | Refined | ❌ Needs work | No tracking for KPIs "recommendation adoption / accuracy"; AC2b exception can never trigger; conflicting size history undefined |
| [FR-007](../backlog/FR-007.md) | Explain the size recommendation | Refined | ✅ Ready | Minor: behavior of "Manage my fit data" for guests (session-only profile) not defined |
| [FR-008a](../backlog/FR-008a.md) | Size recommendation – menswear | New | ❌ Needs work | No outcome if the quality gate fails; backtest method and letter → numeric size conversion undefined; placeholder SP |
| [FR-008b](../backlog/FR-008b.md) | Size recommendation – shoes (length) | New | ❌ Needs work | Same gaps as FR-008a (quality gate, backtest, EU/UK/US conversion); 8 SP placeholder at the upper limit |
| [FR-009](../backlog/FR-009.md) | Fit profile for new customers | Refined | ❌ Needs work | Weight required in AC2 but optional in AC3; "supported category" undefined; no outcome if no size can be calculated; entry point conflicts with FR-006 AC5 |
| [FR-011](../backlog/FR-011.md) | Consent and opt-out | Refined | ⚠️ Needs work (minor) | DPO sign-off still pending (DoR #6); re-ask behavior after "Not now" undefined |
| [FR-012](../backlog/FR-012.md) | Multi-size warning in the cart | Refined | ⚠️ Needs work (minor) | AC6 links to a size chart that does not exist (story rejected); recommended size not in cart / sold out undefined |
| [FR-013a](../backlog/FR-013a.md) | Top fit problems in my category | New | ❌ Needs work | AC1 ranks by total return rate although the story promises size-related returns; not estimated; low-volume articles distort the ranking |
| [FR-014](../backlog/FR-014.md) | "Did it fit?" feedback | Refined | ❌ Needs work | Legal basis for the e-mail unclear; conflict between feedback and a later return undefined; 3-option answer does not match the 1–5 KPI scale |
| [FR-015a](../backlog/FR-015a.md) | Spike: wrong size recommendations | New | ✅ Ready (spike) | Meets the spike rules; note: AC1 requires the recommended size per order line, which FR-006 does not store yet |

**Result (15 active items):** 2 Ready · 6 Needs work (minor) · 7 Needs work

**Not reviewed as stories:**

| ID | Type / status | Note |
|---|---|---|
| [FR-008](../backlog/FR-008.md) | Epic | Goal and KPIs clear; never pulled into a sprint. Children FR-008a/b reviewed above. |
| [FR-013](../backlog/FR-013.md) | Epic | Goal and KPIs clear. Only one child (FR-013a); "Recommendations which articles should be delisted" in the remaining scope is still a solution idea without validated value and could go to discovery later. |
| [FR-004](../backlog/FR-004.md), [FR-010](../backlog/FR-010.md), [FR-015](../backlog/FR-015.md) | Closed / replaced | Archived, no action. |

**Key observations**

- **3 of 4 R1 stories marked *Ready* do not meet the Definition of Ready** (FR-001: DoR #6; FR-002: DoR #3/#4; FR-003: DoR #4/#8; FR-005: DoR #5/#7). Together with FR-004a, R1 currently has **no story that fully meets the DoR**.
- **KPI measurement gap:** The KPIs *recommendation adoption* and *recommendation accuracy* require the recommended size to be stored per order line. No story does this – yet FR-008a/b (quality gate) and FR-015a (spike) rely on it.
- **Cross-story inconsistencies:** FR-006 AC5 vs. FR-009 AC1 (who sees the fit profile entry point); FR-003 and FR-013a both depend on an undefined "my categories" mapping; FR-012 AC6 refers to the rejected size-chart story.

---

## 2. Stories that need work – problems and improved versions

Unchanged acceptance criteria are listed by title only and marked *(unchanged)*. New or changed text is the proposal.

### FR-001 – Classify free-text return reasons into fit categories

**Problems**
- The labeled test set needed for AC3 still does not exist and has no owner or due date (DoR #6 – FR-001 is named explicitly there). The story should not be *Ready* until it is available.
- AC1 says "exactly one fit category", while AC2 introduces an 8th value "unclear" – inconsistent.
- No outcome when the nightly classification job fails (DoR #4). FR-002, FR-003 and FR-013a all depend on its output.
- AC3 only checks overall accuracy – a model could reach 85 % while being weak on "too small / too large", the two categories that drive the fit hints.

**Improved version**

> **As a** Category Manager,
> **I want** free-text return comments to be automatically classified into fit categories ("too small", "too large", "too tight", "too long", "too short", "true to size", "not fit-related"),
> **so that** I can see the real fit problems of an article instead of only the generic reason codes – as the data basis for fit hints that reduce size-related returns.
>
> **AC1 – Classification of new return comments**
> - **Given** a return with a free-text comment is registered in the returns system
> - **When** the nightly classification job runs
> - **Then** the comment is assigned exactly one of the 7 fit categories or "unclear" (see AC2), plus a confidence score between 0 and 1
> - **And** the result is stored together with article ID, size and return date
>
> **AC2 – Low confidence** *(unchanged)*
>
> **AC3 – Quality threshold**
> - **Given** the manually labeled test set of 1,000 return comments
> - **When** the model is evaluated against the test set
> - **Then** it reaches an overall accuracy of at least 85 %
> - **And** a precision of at least 85 % for "too small" and "too large" *(threshold to be confirmed in refinement)*
>
> **AC4 – Personal data** *(unchanged)*
>
> **AC5 – Job failure**
> - **Given** the nightly classification job fails or does not finish by 06:00
> - **When** downstream jobs (fit hint generation, FR-003) start
> - **Then** they use the last successful classification result, no fit hint changes status
> - **And** the team receives an alert
>
> **Dependencies:** Access to returns data in the DWH · **Labeled test set – owner: Customer Service lead, due date: [to be set], status: not available** · Consumers: FR-002, FR-003, FR-013a

---

### FR-002 – Show fit hint on the product detail page

**Problems**
- **Overlapping thresholds:** AC1 applies at "at least 60 %", AC2 applies when "no category exceeds 60 %". At exactly 60 % "too small", both ACs are true – the result is not testable.
- **Undefined case:** If e.g. 65 % of size-related returns are "too long", AC1 does not apply and AC2 does not apply either → no defined outcome (DoR #4). Showing "True to size" would be misleading.
- "Size-related returns" is not defined in terms of the FR-001 categories (open point from 2026-11-12).

**Improved version**

> **As a** customer browsing a product page,
> **I want** to see a short hint on how the item fits (e.g. "Runs small – most customers recommend one size up"),
> **so that** I can choose the right size before ordering and avoid a return.
>
> *Definition:* **size-related returns** = returns classified (FR-001) as "too small", "too large", "too tight", "too long" or "too short". "True to size", "not fit-related" and "unclear" are not counted.
>
> **AC1 – Hint for articles running small or large**
> - **Given** an article has at least 30 size-related returns
> - **And** at least 60 % of them are "too small" (or "too large")
> - **When** I open the product detail page
> - **Then** I see "Runs small – we recommend one size up" (or "Runs large – we recommend one size down") directly above the size selector
>
> **AC2 – True to size**
> - **Given** an article has at least 30 size-related returns
> - **And** every single category is below 60 %
> - **When** I open the product detail page
> - **Then** I see the hint "True to size"
>
> **AC2b – Other dominant fit problem**
> - **Given** an article has at least 30 size-related returns
> - **And** "too tight", "too long" or "too short" reaches at least 60 %
> - **When** the fit hint is generated
> - **Then** no hint is shown to customers in R1
> - **And** the article appears in the FR-003 review list with the label "other fit problem" for the Category Manager
>
> **AC3 – Not enough data** *(unchanged)*
> **AC4 – Only approved hints** *(unchanged)*
> **AC5 – Mobile** *(unchanged)*
>
> **Dependencies:** FR-001 (classification), FR-003 (approval workflow)

---

### FR-003 – Review and approve fit hints before publishing

**Problems**
- How articles are mapped to "my categories" is still not described (open point from 2026-11-12); the same gap affects FR-013a.
- Fit hints are regenerated daily. There is no rule for what happens when an **already approved** hint changes (e.g. "Runs small" → "True to size") – DoR #4.
- The "so that" focuses on supplier relationships; the link to the product goal (fewer size-related returns) is implicit.

**Improved version**

> **As a** Category Manager,
> **I want** to review AI-generated fit hints for my categories before they go live,
> **so that** customers only see hints that I consider correct – which keeps trust in the hints high (and with it their effect on size-related returns) and protects our supplier relationships.
>
> **AC1 – Review list**
> - **Given** I am logged in to the backoffice with the role "Category Manager"
> - **And** categories are assigned to my user in the backoffice user management
> - **When** I open the "Fit Hints" view
> - **Then** I see all pending fit hints for articles in my assigned categories with article, brand, proposed hint, number of underlying returns and distribution of fit categories
>
> **AC1b – Articles without a Category Manager**
> - **Given** an article belongs to a category that is not assigned to any Category Manager
> - **When** a fit hint is generated for it
> - **Then** the hint stays "pending" and appears in the list "Unassigned" for the role "Head of Category Management"
>
> **AC2 – Approve** *(unchanged)*
> **AC3 – Reject with reason** *(unchanged)*
> **AC4 – Edit** *(unchanged)*
> **AC5 – Notification** *(unchanged – e-mail only sent if at least 1 hint is pending)*
>
> **AC6 – Approved hint changes**
> - **Given** a fit hint is "approved" and live
> - **When** the daily generation job calculates a different hint type for this article
> - **Then** the new hint is added to the review list as "pending – changed" next to the current hint
> - **And** the current hint stays live until the new one is approved or rejected *(alternative for PO decision: hide the current hint immediately)*
>
> **Out of scope:** Free-text editing of hints (only predefined texts in R1)
> **Dependencies:** FR-001, FR-002 · category–user mapping in backoffice user management (to be confirmed with backoffice team)

---

### FR-004a – Import supplier size charts per article

**Problems**
- The three open questions (categories in scope, mandatory measurements, CSV template agreed?) are unchanged since 2026-11-12. The decision log planned to clarify them with the data team *before the next sprint planning* – this has not been documented (DoR #6, #8). **FR-004a remains the R1 risk.**
- **No consumer in R1:** The "so that" says fit hints and size recommendations will be based on garment measurements – but FR-002 uses only return data and FR-006 only purchase history. No story in R1 or R2 uses the measurements. The most likely consumers are FR-009 (fit profile → size in a brand the customer does not know) and FR-008a/b (size-system conversion).
- Edge cases missing: size chart not delivered at all, values in inches, existing articles (backfill).
- No dependencies section; 5 SP is still a placeholder.

**Improved version**

> **As a** Category Manager,
> **I want** the garment measurements of each size (e.g. chest, waist, length in cm) to be imported from the supplier's size chart for every new article in my category,
> **so that** the fit profile recommendation (FR-009) can recommend a size for brands the customer has never bought – reducing size-related returns of first orders.
>
> *Scope:* new articles in [R1/R2 categories – to be decided] · mandatory measurements per category as listed in [table – to be agreed with the data team] · supplier CSV template v1.
>
> **AC1 – Import of valid size chart**
> - **Given** a supplier delivers a size chart in the agreed CSV template v1 for a new article
> - **When** the article is created in the PIM
> - **Then** the measurements per size are stored with the article and are visible in the backoffice article view
>
> **AC2 – Size chart missing**
> - **Given** no size chart has been delivered for a new article in a category in scope
> - **When** the article is created in the PIM
> - **Then** the article is flagged "size data missing" and appears in the Category Manager's size data list
>
> **AC3 – Missing mandatory measurements**
> - **Given** the size chart is missing a mandatory measurement for the article's category
> - **When** the import runs
> - **Then** the article is flagged "size data incomplete" and appears in the size data list
>
> **AC4 – Implausible values**
> - **Given** a measurement does not increase from a smaller to the next larger size, or lies outside the plausible range defined per measurement
> - **When** the import runs
> - **Then** the article is flagged "size data implausible" and its values are not used for recommendations
>
> **AC5 – Coverage reporting** *(unchanged)*
>
> **Out of scope:** backfill / cleanup of existing articles · conversion from inches
> **Dependencies:** CSV template v1 agreed with suppliers (external, DoR #6) · PIM import interface · Consumer: FR-009 (to be confirmed)

---

### FR-005 – Track fit hint impact with an A/B test

**Problems**
- The note "team to re-estimate 3 SP" from 2026-11-12 is still open – the story is *Ready* without a confirmed estimate (DoR #7).
- No dependencies section (DoR #5): the test needs FR-002, FR-003 and the experimentation tool.
- AC4 hides the fit hint from every visitor without **analytics** consent. Analytics consent should decide about measurement, not about whether a customer gets a product feature – and it is not stated whether this applies only during the test.
- Articles whose hint is approved **during** the test are not handled – order lines before approval would dilute the primary metric.
- The guardrail is defined twice in different ways ("≥ 2.9 %" absolute vs. "no decrease vs. group A").

**Improved version**

> **As a** Product Owner,
> **I want** fit hints to be rolled out as a 50/50 A/B test with tracking of hint views, orders and returns per test group,
> **so that** I can prove that fit hints reduce the item return rate of affected articles (hypothesis: –3 pp) without lowering PDP conversion.
>
> *Guardrail (single definition):* PDP conversion of group B is not lower than group A by more than the non-inferiority margin [to be agreed, e.g. 0.1 pp].
>
> **AC1 – Group assignment** *(unchanged)*
> **AC2 – Event tracking** *(unchanged)*
> **AC3 – Order and return attribution** *(unchanged)*
>
> **AC4 – Visitors without analytics consent**
> - **Given** a visitor has not given analytics consent
> - **When** they open a product page while the test is running
> - **Then** they are not assigned to a test group, no tracking event is sent, and they see the control experience (no fit hint)
> - **And** after the test ends, fit hints are shown to them regardless of analytics consent
>
> **AC5 – Test documentation** *(unchanged)*
>
> **AC6 – Hint approved during the test**
> - **Given** an article's fit hint is approved after the test has started
> - **When** the A/B report is calculated
> - **Then** only order lines placed after the approval timestamp are included for this article
>
> **Dependencies:** FR-002 (fit hint display), FR-003 (approval timestamp) · experimentation tool · DWH order/return tables
> **Estimation:** team to confirm or re-estimate 3 SP before the story stays *Ready*.

---

### FR-006 – Personal size recommendation for logged-in customers

**Problems**
- **KPI tracking missing (DoR #9):** The KPIs *recommendation adoption* (ordered size = recommended size) and *recommendation accuracy* (kept / ordered in recommended size) can only be measured if the recommended size is stored with the order line. No AC does this – and FR-008a/b and FR-015a depend on it.
- **AC2b exception can never trigger:** A fit hint shifts the size by exactly one step, so "a difference of more than one size" cannot occur. The case that *can* occur – the adjusted size does not exist in the article's size range – is not covered.
- **Conflicting history undefined:** e.g. kept one M and one L of the same brand in the category.
- AC4: "the page still loads" – what the customer sees on timeout is not stated.
- AC5 shows the fit profile entry point to customers with *some* history, while FR-009 AC1 shows it only to customers with *no* order history – contradictory.

**Improved version**

> **As a** logged-in customer with previous orders,
> **I want** to see a personal size recommendation on the product page,
> **so that** I can order the size that fits me without ordering several sizes.
>
> **AC1 – Recommendation shown** *(unchanged)*
> **AC2 – Based on kept and returned items** *(unchanged)*
>
> **AC2b – Article fit hint is considered**
> - **Given** my history-based size is L and the article has the approved fit hint "Runs large"
> - **When** the recommendation is calculated
> - **Then** the recommendation is M (one size down)
> - **And** if the adjusted size does not exist in the article's size range, no personal recommendation is shown and AC5 applies
>
> **AC2c – Conflicting history**
> - **Given** I kept items of the same brand and category in different sizes within the last 24 months
> - **When** the recommendation is calculated
> - **Then** the size I kept most often is used; on a tie, the most recently kept size
>
> **AC3 – Size not available** *(unchanged)*
>
> **AC4 – Performance and timeout**
> - **Given** a recommendation is requested for a product page
> - **When** the page is loaded
> - **Then** the recommendation is displayed within 300 ms (p95)
> - **And** if the service does not respond within 300 ms, the page loads without a personal recommendation and the fallback from AC5 applies
>
> **AC5 – Not enough data (fallback)** *(unchanged – the fit profile entry point uses the same condition as FR-009 AC1, see FR-009)*
>
> **AC6 – Tracking for adoption and accuracy**
> - **Given** a personal recommendation is shown
> - **When** I add the article to the cart and place the order
> - **Then** the event `size_reco_shown` (article, recommended size, source: history / fit profile) is tracked if analytics consent is given
> - **And** the recommended size and its source are stored with the order line in the DWH, so that the KPIs "recommendation adoption" and "recommendation accuracy" can be calculated
>
> **Dependencies:** FR-001, FR-002, FR-009, FR-011
> **Note:** With AC2c and AC6, 8 SP is likely exceeded – if so, split into (a) calculation + tracking (backend) and (b) display (frontend), as already noted on 2026-11-12.

---

### FR-008a – Personal size recommendation for menswear

**Problems**
- **Quality gate without outcome (DoR #4):** AC3 defines an 80 % threshold but not what happens if the backtest stays below it.
- **Backtest method undefined:** "historical items ordered in the recommended size" – recommendations did not exist historically; it must be a simulated recommendation on a hold-out period.
- **Size conversion:** AC2 shows numeric sizes, but if the customer's history is in letter sizes (M/L), a conversion table is needed (brand size chart → FR-004a?). Shirts with collar sizes (39/40) are a third system and are not mentioned.
- No tracking AC; 5 SP placeholder not yet re-estimated (DoR #7).

**Improved version**

> **As a** logged-in customer buying menswear,
> **I want** to see a personal size recommendation on menswear product pages,
> **so that** I order the right size the first time and do not need to return the item.
>
> *Scope:* tops, trousers, jackets. *Out of scope:* suits, shirts with collar sizes (later slice in epic FR-008).
>
> **AC1 – Recommendation in menswear** *(unchanged)*
>
> **AC2 – Menswear size systems**
> - **Given** the article uses a numeric size system (e.g. 48/50/52 or waist/length 32/34)
> - **When** the recommendation is calculated
> - **Then** the recommended size is shown in the article's own size system
> - **And** if my history is in a different size system and no conversion exists for this brand, no personal recommendation is shown and AC4 applies
>
> **AC3 – Quality gate before go-live**
> - **Given** a backtest in which the model is trained on menswear orders before a cut-off date and predicts sizes for the 3 months after it
> - **When** the model is evaluated
> - **Then** at least 80 % of items ordered in the predicted size were kept
>
> **AC3b – Quality gate not met**
> - **Given** the backtest result is below 80 %
> - **When** the go-live decision is made
> - **Then** the recommendation is not activated for menswear, the result is documented per sub-category and the PO decides on next steps
>
> **AC4 – Fallback** *(unchanged)*
>
> **AC5 – Tracking**
> - **Given** a menswear recommendation is shown
> - **Then** tracking and order-line storage work as in FR-006 AC6, with category "menswear"
>
> **Dependencies:** FR-006 (incl. AC6 tracking), FR-011 · brand size conversion table (FR-004a or manual mapping – to be clarified)

---

### FR-008b – Personal size recommendation for shoes (length only)

**Problems**
- Same gaps as FR-008a: no outcome if the quality gate fails, backtest method undefined, no tracking AC.
- Conversion between EU, UK and US sizes (incl. half sizes) differs per brand – the source of the conversion is not defined.
- 8 SP placeholder is at the upper limit before refinement; the review estimate was 5–8.

**Improved version**

> **As a** logged-in customer buying shoes,
> **I want** to see a personal shoe size recommendation on shoe product pages,
> **so that** I order the right shoe size the first time and do not need to return shoes because they are too small or too large.
>
> **AC1 – Recommendation for shoes** *(unchanged)*
>
> **AC2 – Shoe size systems**
> - **Given** the article uses EU, UK or US sizes (including half sizes)
> - **When** the recommendation is calculated
> - **Then** the recommended size is shown in the article's own size system, converted with the brand's conversion table
> - **And** if no conversion table exists for this brand, no personal recommendation is shown and AC5 applies
>
> **AC3 – Length only** *(unchanged)*
>
> **AC4 – Quality gate before go-live**
> - **Given** a backtest in which the model is trained on shoe orders before a cut-off date and predicts sizes for the 3 months after it
> - **When** the model is evaluated
> - **Then** at least 80 % of pairs ordered in the predicted size were kept
>
> **AC4b – Quality gate not met**
> - **Given** the backtest result is below 80 %
> - **When** the go-live decision is made
> - **Then** the recommendation is not activated for shoes, the result is documented per shoe type and brand and the PO decides on next steps
>
> **AC5 – Fallback** *(unchanged)*
>
> **AC6 – Tracking**
> - **Given** a shoe recommendation is shown
> - **Then** tracking and order-line storage work as in FR-006 AC6, with category "shoes"
>
> **Dependencies:** FR-006 (incl. AC6 tracking), FR-011 · brand conversion tables EU/UK/US (source to be clarified)

---

### FR-009 – Fit profile for new customers

**Problems**
- **Contradiction:** AC2 lists weight as an input, AC3 makes it optional (open point from 2026-11-12, unchanged).
- **"Supported category" undefined.**
- **No outcome if no size can be calculated** – e.g. the "known brand" is not in our data, or the article has no size data (DoR #4).
- **Logged-in customer without consent** to store body data: AC4 covers only the consent case.
- **Entry point conflict with FR-006 AC5:** FR-009 shows the link only to customers with *no* order history; FR-006 shows it to everyone without a personal recommendation.
- How the recommendation is calculated for a brand the customer does not know is not described – likely a dependency on garment measurements (FR-004a), which is not listed.

**Improved version**

> **As a** new customer without enough order history for a personal recommendation,
> **I want** to enter a few details about my body and fit preferences,
> **so that** I also receive a size recommendation for my first order and do not need to order several sizes.
>
> *Supported categories (R2):* [to be decided – e.g. womenswear dresses, tops, trousers].
>
> **AC1 – Entry point**
> - **Given** no personal recommendation is available for me (no or insufficient order history, or no consent – see FR-006 AC5) and I have no fit profile
> - **When** I open a product page in a supported category
> - **Then** I see the link "Find your size in 30 seconds"
>
> **AC2 – Short questionnaire**
> - **Given** I opened the fit profile questionnaire
> - **When** I enter my height and my usual size in one known brand (mandatory), and optionally my weight and fit preference ("tight", "regular", "loose")
> - **Then** I see a size recommendation for the current product immediately after submitting
>
> **AC3 – Validation**
> - **Given** I am filling in the questionnaire
> - **When** I enter a height outside 140–210 cm or a weight outside 35–200 kg
> - **Then** I see an inline error message and cannot submit
>
> **AC4 – Save profile** *(unchanged)*
>
> **AC4b – Logged in without consent**
> - **Given** I am logged in but have not given consent to store body data
> - **When** I submit the questionnaire
> - **Then** my data is used only for the current session (as in AC5) and I am offered the consent option from FR-011
>
> **AC5 – Guest usage** *(unchanged)*
>
> **AC6 – No recommendation possible**
> - **Given** my "known brand" is not in our data or the article has no usable size data
> - **When** I submit the questionnaire
> - **Then** I see "We can't recommend a size for this item yet" and the article's fit hint (FR-002), if available
>
> **Dependencies:** FR-011 (consent) · FR-002 (fit hint in AC6) · FR-004a (garment measurements – to be confirmed as calculation basis)

---

### FR-011 – Consent and opt-out for personalized size recommendations

**Problems**
- DPO sign-off on the consent text is still pending (DoR #6; open point from 2026-11-12).
- Re-ask behavior after "Not now" is undefined – asking on every product page would hurt the PDP conversion guardrail; never asking again would hurt recommendation adoption.
- AC3 does not say what happens to "Did it fit?" feedback (FR-014) after withdrawal.
- Role "customer" is generic; the story only applies to logged-in customers.

**Improved version**

> **As a** logged-in customer,
> **I want** to decide whether my order, return and body data is used for size recommendations,
> **so that** I stay in control of my personal data (GDPR guardrail) and can still benefit from personal recommendations if I choose to.
>
> **AC1 – Ask for consent**
> - **Given** I am logged in and have not yet decided on personalized size recommendations
> - **When** a personal recommendation could be shown for the first time
> - **Then** I see a short, non-blocking consent prompt next to the size selector explaining which data is used, with the options "Allow" and "Not now"
>
> **AC1b – Re-ask after "Not now"**
> - **Given** I selected "Not now"
> - **When** I open further product pages
> - **Then** I am not asked again for [90 days – to be confirmed]
> - **And** I can switch on personalized recommendations at any time in my privacy settings
>
> **AC2 – No consent** *(unchanged)*
>
> **AC3 – Withdraw consent**
> - **Given** I have given consent
> - **When** I switch off "Personalized size recommendations" in my account privacy settings
> - **Then** my data, including fit feedback (FR-014), is no longer used for recommendations from the next page load on
> - **And** my fit profile (body data) is deleted within 30 days
>
> **AC4 – Audit** *(unchanged)*
>
> **Dependencies:** DPO sign-off on consent text v1 (external – must be available before sprint start)

---

### FR-012 – Warn when the same item is ordered in several sizes

**Problems**
- AC6 links to "the size chart" – the size-chart story was rejected on 2026-11-12, so the link target does not exist (open point from the decision log).
- AC1/AC2: the case "recommended size is not among the sizes in the cart" (e.g. cart M + L, recommendation S) and "recommended size is sold out" are undefined.

**Improved version**

> **As a** customer who is unsure about the size,
> **I want** to be informed when I have the same item in my cart in several sizes and get help choosing one,
> **so that** I can avoid an unnecessary return.
>
> **AC1 – Warning in the cart** *(unchanged)*
> **AC2 – One-click size choice** *(unchanged)*
>
> **AC2b – Recommended size not in the cart**
> - **Given** my recommended size is not among the sizes in my cart and is in stock
> - **When** the hint is displayed
> - **Then** the button reads "Replace with size [size]" and replaces all sizes of this article with one item in the recommended size
> - **And** if the recommended size is sold out, the hint behaves as in AC4 / AC6
>
> **AC3 – Customer keeps all sizes** *(unchanged)*
> **AC4 – No personal recommendation, but fit hint available** *(unchanged)*
> **AC5 – Different colors** *(unchanged)*
>
> **AC6 – Neither recommendation nor fit hint**
> - **Given** neither a personal recommendation nor an approved fit hint is available
> - **When** the cart contains the article in several sizes
> - **Then** the hint shows "You have this item in [n] sizes." with a link to the fit profile questionnaire (FR-009)
>
> **AC7 – Tracking** *(unchanged)*
>
> **Dependencies:** FR-002, FR-006, FR-009

---

### FR-013a – Top fit problems in my category

**Problems**
- **Story vs. AC mismatch:** The story promises "the highest share of size-related returns"; AC1 ranks by total item return rate.
- **Ranking distortion:** Without a minimum volume, an article with 2 shipped and 2 returned items (100 %) tops the list.
- Not estimated (DoR #7).
- Depends on the same undefined "my categories" mapping as FR-003; dependency not listed.

**Improved version**

> **As a** Category Manager,
> **I want** to see the articles in my categories with the highest share of size-related returns, including the distribution of fit categories,
> **so that** I can address fit problems with suppliers during the season instead of waiting for the monthly report – and lower the size-related return rate of my category.
>
> **AC1 – Article ranking**
> - **Given** I am logged in to the backoffice with the role "Category Manager"
> - **When** I open "Return Insights"
> - **Then** I see the 50 articles of my assigned categories with the highest share of size-related returns (definition as in FR-002) in the last 30 days, considering only articles with at least [100] shipped items
> - **And** the columns are: article, brand, supplier, shipped items, item return rate, share of size-related returns
>
> **AC2 – Fit category distribution** *(unchanged)*
> **AC3 – Filter** *(unchanged)*
> **AC4 – Data freshness** *(unchanged)*
>
> **AC5 – Minimum data**
> - **Given** an article has fewer than 30 size-related returns in the selected period
> - **When** it is listed
> - **Then** it is marked "low data" and the fit distribution is shown greyed out
>
> **Dependencies:** FR-001 (classification) · category–user mapping (same as FR-003 AC1)
> **Estimation:** to be estimated by the team; split off AC3 (filters) if > 8 SP.

---

### FR-014 – "Did it fit?" feedback after delivery

**Problems**
- **Legal basis unclear:** "marketing / service e-mails" mixes two legal bases (open point from 2026-11-12, DPO not yet involved).
- **Conflict with returns:** If I click "fits well" and later return the item as "too large", AC3 does not say which signal wins.
- **Consent for usage:** AC3 uses the feedback for recommendations without checking FR-011 consent.
- **KPI mismatch:** The KPI "customer satisfaction with fit ≥ 4.2 / 5" is measured via the "Did it fit?" survey – but the survey has 3 options, not a 1–5 scale. Either the KPI definition or the story must change (PO decision).
- AC2 saves feedback "without login" – link security (tamper-proof, expiring) is not specified.

**Improved version**

> **As a** customer who received an order,
> **I want** to quickly tell the shop how the items fit,
> **so that** my future size recommendations become more accurate and I need to return fewer items.
>
> **AC1 – Feedback request**
> - **Given** my order was delivered 5 days ago
> - **And** I may receive post-purchase service e-mails (legal basis confirmed by the DPO)
> - **When** the daily feedback job runs
> - **Then** I receive an e-mail asking "Did it fit?" for up to 3 fashion items of the order
>
> **AC2 – One-click feedback**
> - **Given** I opened the feedback e-mail
> - **When** I click "too small", "fits well" or "too large" for an item
> - **Then** my feedback is saved via a personal, signed link (valid 30 days) without requiring a login, and I see a thank-you page
> - **And** if I click again for the same item, the latest answer is stored
>
> **AC3 – Usage in recommendations**
> - **Given** I gave fit feedback for an item and have consented to personalized recommendations (FR-011)
> - **When** my next size recommendation is calculated
> - **Then** "fits well" counts like a kept item and "too small / too large" like a return with this reason
> - **And** if I later return the item, the return reason replaces my feedback
>
> **AC4 – Returned items** *(unchanged)*
>
> **AC5 – KPI reporting**
> - **Given** feedback has been collected
> - **When** the KPI report runs
> - **Then** the share of "fits well" answers per category is available *(KPI definition "≥ 4.2 / 5" to be aligned by the PO – see recommendation 3)*
>
> **Dependencies:** FR-006 (recommendation logic), FR-011 (consent) · DPO decision on legal basis (external)

---

## 3. Top 3 recommendations for the next refinement meeting

### 1. Close the 7 open points from 2026-11-12 – R1 currently has no story that fully meets the DoR
No backlog file has changed in 25 days. FR-001, FR-002, FR-003 and FR-005 are marked *Ready* but fail the Definition of Ready the team adopted on 2026-11-12. Suggested agenda (≈ 30 min):
- **FR-001:** name an owner and due date for the labeled test set.
- **FR-002:** agree the definition of "size-related returns" and the 60 % boundary (see improved version).
- **FR-003 / FR-013a:** agree how articles are mapped to Category Managers – one decision fixes both stories.
- **FR-005:** team re-estimate (3 SP).

Until these points are closed, set the affected stories back to *Refined* so that the backlog status reflects the DoR.

### 2. Decide where FR-004a belongs – and bring the data team to the meeting
The open questions of FR-004a were supposed to be clarified before the next sprint planning; nothing has been documented. In addition, **no R1 story uses the imported measurements** – fit hints are based on returns, recommendations on purchase history. The real consumers are FR-009 (fit profile for unknown brands) and FR-008a/b (size-system conversion).
**Proposal:** either (a) move FR-004a to R2 as a dependency of FR-009 – which removes the R1 risk – or (b) keep it in R1 and name the R1 consumer explicitly. Either way, the data team should answer the three open questions in the meeting.

### 3. Make the recommendation KPIs measurable before building more on them
- Add a tracking AC to **FR-006** that stores the recommended size and its source per order line (AC6 above). Without it, *recommendation adoption* and *recommendation accuracy* cannot be measured, the FR-015a spike has no data and the FR-008a/b quality gates cannot be monitored after go-live.
- Align the KPI **"customer satisfaction with fit ≥ 4.2 / 5"** with FR-014: either add a 1–5 rating to the feedback e-mail or redefine the KPI (e.g. "≥ 75 % of feedback = fits well").
- Add an explicit outcome for failed quality gates (FR-008a/b) so that the team knows what "done" means when the model is not good enough.
