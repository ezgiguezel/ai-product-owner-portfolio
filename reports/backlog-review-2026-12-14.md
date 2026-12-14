# FitRight – Backlog Review (2026-12-14)

This is the weekly automated quality review of [`/backlog`](../backlog/README.md), run before the next refinement meeting.
The story files were **not** changed. Everything below is a proposal for the Product Owner and the team. Following the [PO decision log](../docs/po-decision-log.md): *AI suggests, the PO decides.*

**Review criteria**

1. **Format**: written as *As a … I want … so that …* with a concrete persona or role
2. **Acceptance criteria**: clear and testable *Given / When / Then*, with edge cases and fallbacks defined
3. **Size**: fits into one sprint (INVEST; ≤ 8 SP, estimated by the team)
4. **Business value**: the benefit is clear and linked to a FitRight KPI (see [Product Goal & KPIs](../README.md#product-goal--kpis))

**What changed in the method:** the [Definition of Ready](../docs/definition-of-ready.md) (DoR) was introduced on 2026-11-12, so this review applies it strictly. A story counts as **Ready** only if it meets every DoR criterion. A story with an unmet criterion is **Needs work**, even when the gap is small. Each gap is labelled *(minor)* or *(major)*. For that reason, some stories that are labelled "Ready" in the backlog appear here as "Needs work".

**Backlog activity since the last review:** none. The last commit to `/backlog` was on 2026-11-12, 32 days ago. None of the 7 open points in the [decision log](../docs/po-decision-log.md#open-points--not-decided-in-this-round) has been closed, and FR-004a, the only R1 item that is not Ready, is still *New*.

---

## 1. Summary

| Story ID | Title | Status | Main issue |
|---|---|---|---|
| [FR-001](../backlog/FR-001.md) | Classify free-text return reasons | ⚠️ Needs work *(minor)* | The labelled test set for AC3 still doesn't exist (DoR #6). The category "unclear" (AC2) is missing from the category list in AC1 |
| [FR-002](../backlog/FR-002.md) | Fit hint on the product detail page | ⚠️ Needs work *(minor)* | The 60 % threshold rules overlap at exactly 60 % and leave "too tight / too long / too short" majorities undefined (open since 2026-11-12) |
| [FR-003](../backlog/FR-003.md) | Review and approve fit hints | ⚠️ Needs work *(minor)* | It doesn't say how articles map to "my categories". No AC covers what happens to an approved hint when the underlying data changes |
| [FR-004a](../backlog/FR-004a.md) | Import supplier size charts per article | ❌ Needs work *(major)* | Its 3 open questions are still unanswered (R1 risk). No R1 story actually uses the measurements, so its R1 value is unclear. No AC covers "no size chart delivered" |
| [FR-005](../backlog/FR-005.md) | A/B test for fit hint impact | ⚠️ Needs work *(minor)* | The team still hasn't re-estimated the 3 SP (flagged 2026-11-12; DoR #7). It doesn't define how group assignment stays persistent across devices or logins |
| [FR-006](../backlog/FR-006.md) | Personal size recommendation | ❌ Needs work *(major)* | The recommended size isn't logged, so the adoption and accuracy KPIs can't be measured. The "more than one size" rule in AC2b can never trigger. 8 SP with 7 ACs makes it a split candidate |
| [FR-007](../backlog/FR-007.md) | Explain the size recommendation | ✅ Ready | Small note: add an example reason for fit-profile-based recommendations. Can be promoted from *Refined* to *Ready* once the team confirms |
| [FR-008](../backlog/FR-008.md) | Expand FitRight recommendations (Epic) | ➖ Epic, OK | Meets the epic rules (goal, KPIs, remaining scope). Not pulled into a sprint |
| [FR-008a](../backlog/FR-008a.md) | Personal size recommendation, menswear | ⚠️ Needs work *(minor)* | The SP is still a placeholder. The "2 kept menswear items" rule doesn't match FR-006's "same category" rule. Whether the fit hint (FR-006 AC2b) applies is undefined |
| [FR-008b](../backlog/FR-008b.md) | Personal size recommendation, shoes (length) | ❌ Needs work *(major)* | It doesn't define how sizes convert when a customer's history uses a different size system (EU/UK/US). The 8 SP placeholder is at the limit, so it's a split candidate |
| [FR-009](../backlog/FR-009.md) | Fit profile for new customers | ⚠️ Needs work *(minor)* | Its entry-point rule (AC1: "no order history") conflicts with FR-006 AC5. Required vs. optional fields are inconsistent. "Supported category" is undefined. The case of a logged-in customer without consent is undefined |
| [FR-011](../backlog/FR-011.md) | Consent and opt-out | ⚠️ Needs work *(minor)* | The DPO hasn't signed off the consent text yet (DoR #6). It doesn't say when the customer is asked again after "Not now" (open since 2026-11-12) |
| [FR-012](../backlog/FR-012.md) | Multi-size warning in the cart | ⚠️ Needs work *(minor)* | AC6 links to a "size chart" that no longer exists in scope. AC1 doesn't cover a recommended size that isn't one of the sizes in the cart |
| [FR-013](../backlog/FR-013.md) | Return insights for Category Management (Epic) | ➖ Epic, OK | Meets the epic rules. Not pulled into a sprint |
| [FR-013a](../backlog/FR-013a.md) | Top fit problems in my category | ❌ Needs work *(major)* | Not estimated. AC1 ranks by *overall* return rate, but the story promises the articles with the highest *size-related* share. The order/shipment data dependency isn't listed |
| [FR-014](../backlog/FR-014.md) | "Did it fit?" feedback | ❌ Needs work *(major)* | Its 3-option answer can't produce the KPI "customer satisfaction with fit ≥ 4.2 / 5". The legal basis for the e-mails is unclear (DPO). It doesn't say which wins when feedback and a later return disagree |
| [FR-015a](../backlog/FR-015a.md) | Analyze wrong size recommendations (Spike) | ⚠️ Needs work *(minor)* | Needs the recommended size logged at order time, which FR-006 doesn't yet do. It also needs ≥ 3 months of live R2 data, so its earliest start date should be stated |
| FR-004, FR-010, FR-015 | *(replaced / closed)* | ➖ Not reviewed | Archived items |

**Result:** 1 Ready · 9 Needs work *(minor)* · 5 Needs work *(major)* · 2 epics OK · 3 closed/replaced

**Cross-cutting observations**

- **The recommendation KPIs can't be measured yet.** Two KPIs depend on knowing which size was recommended when the customer ordered: *Recommendation adoption* ("ordered size = recommended size") and *Recommendation accuracy* ("kept / ordered in recommended size"). FR-006, FR-008a and FR-008b don't store or track that. The spike FR-015a depends on the same data. This breaks DoR #9 (tracking defined) for the core R2 feature.
- **Labels don't match the DoR.** Four stories are marked *Ready* (FR-001, FR-002, FR-003, FR-005), but each one still fails at least one DoR criterion. They are all small gaps, but they should be closed or explicitly accepted before sprint planning.
- **Two stories need the same undefined rule.** FR-003 and FR-013a both rely on "my categories" (which articles belong to which Category Manager), and neither defines it. Define it once, for example as a shared technical story or an AC on FR-003.
- **Some placeholder estimates have never been re-estimated:** FR-004a, FR-005 (re-estimate requested), FR-008a and FR-008b. FR-013a has no estimate at all.

---

## 2. Stories that need work: problems and improved versions

Unchanged ACs are marked *unchanged* and are not repeated. **[PO decision]** marks a point where the proposal is only one option and the PO has to choose.

### FR-001 – Classify free-text return reasons into fit categories *(minor)*

**Problems**
- **DoR #6:** AC3 needs a labelled test set of 1,000 comments. The dependency section still says "to be created together with Customer Service". This has been open since the last review.
- AC1 says each comment gets "exactly one fit category" from a list of 7, but AC2 introduces an eighth value, "unclear". A tester can't tell whether AC1 or AC2 wins.
- No AC defines what happens if the nightly job fails (DoR #4, "service not available").

**Improved version**

> **As a** Category Manager,
> **I want** free-text return comments to be automatically classified into fit categories ("too small", "too large", "too tight", "too long", "too short", "true to size", "not fit-related"),
> **so that** I can see the real fit problems of an article instead of only the generic reason codes.

- **AC1 – Classification of new return comments**
  - **Given** a return with a free-text comment is registered in the returns system
  - **When** the nightly classification job runs
  - **Then** the comment is assigned exactly one of the 7 fit categories **or "unclear" (see AC2)**, plus a confidence score between 0 and 1
  - **And** the result is stored together with article ID, size and return date
- **AC2 – Low confidence**: *unchanged*
- **AC3 – Quality threshold**: *unchanged*. **Prerequisite before sprint start:** the labelled test set (1,000 comments, labelled by Customer Service) exists, with a named owner and a delivery date.
- **AC4 – Personal data**: *unchanged*
- **AC5 – Job failure (new)**
  - **Given** the nightly classification job fails or does not finish by 06:00
  - **When** the failure is detected
  - **Then** the data team gets an alert, the results from the previous run stay valid, and no fit hint is recalculated on incomplete data

---

### FR-002 – Show fit hint on the product detail page *(minor)*

**Problems**
- **Overlapping thresholds:** AC1 applies at "at least 60 %" and AC2 applies when "no category exceeds 60 %". At exactly 60 % "too small", both are true.
- **Undefined outcome (DoR #4):** if 65 % of returns are "too tight", "too long" or "too short", AC1 doesn't apply and AC2 doesn't apply either, so the expected behaviour is undefined. This has been an open point since 2026-11-12.
- It isn't stated whether "unclear" and "not fit-related" count toward the 30-return minimum.
- There's no reference to the A/B test (FR-005). Visitors in control group A must not see the hint.

**Improved version**

> **As a** customer browsing a product page,
> **I want** to see a short hint on how the item fits (e.g. "Runs small – most customers recommend one size up"),
> **so that** I can choose the right size before ordering and avoid a return.

- **Definition (applies to all ACs):** *size-related returns* are returns classified as "too small", "too large", "too tight", "too long", "too short" or "true to size". Returns classified as "unclear" or "not fit-related" are not counted.
- **AC1 – Runs small / runs large**
  - **Given** an article has at least 30 size-related returns
  - **And** at least 60 % of them are "too small" (or "too large")
  - **When** I open the product detail page
  - **Then** I see "Runs small – we recommend one size up" (or "Runs large – we recommend one size down") directly above the size selector
- **AC2 – True to size**
  - **Given** an article has at least 30 size-related returns
  - **And** **no** fit category reaches 60 %
  - **When** I open the product detail page
  - **Then** I see the hint "True to size"
- **AC2b – Other dominant fit problem (new) [PO decision]**
  - **Given** an article has at least 30 size-related returns
  - **And** "too tight", "too long" or "too short" reaches at least 60 %
  - **When** the hint is generated
  - **Then** no hint is shown automatically. The article appears in the FR-003 review list with the note "dominant fit problem: [category]", so the Category Manager can choose a predefined text (e.g. "Cut is narrow")
- **AC3 – Not enough data**: *unchanged*
- **AC4 – Only approved hints**: *unchanged*
- **AC5 – Mobile**: *unchanged*
- **AC6 – A/B test (new)**
  - **Given** the fit hint A/B test (FR-005) is active and I am in control group A or excluded from the test
  - **When** I open the product detail page
  - **Then** no fit hint is shown
- **Dependencies:** FR-001, FR-003, **FR-005**

---

### FR-003 – Review and approve fit hints before publishing *(minor)*

**Problems**
- AC1 shows hints for "my categories", but nothing says how articles are mapped to a Category Manager. FR-013a has the same gap. This has been open since 2026-11-12.
- **Lifecycle gap (DoR #4):** new returns arrive every night, so an approved "Runs small" hint can stop matching the data. Nothing says whether it stays live, is re-reviewed or is withdrawn.
- AC5 doesn't say whether an e-mail is sent when there are no pending hints.

**Improved version**

> **As a** Category Manager,
> **I want** to review AI-generated fit hints for my category before they go live,
> **so that** customers only see hints that I consider correct and that do not damage the relationship with our suppliers.

- **AC1 – Review list**
  - **Given** I am logged in to the backoffice with the role "Category Manager"
  - **And** I am assigned as the responsible Category Manager for one or more categories in **[source to be defined: PIM category ownership / backoffice user management]**
  - **When** I open the "Fit Hints" view
  - **Then** I see all new fit hints for articles in those categories, with article, brand, proposed hint, number of underlying returns and the distribution of fit categories
- **AC2 – Approve**, **AC3 – Reject with reason**, **AC4 – Edit**: *unchanged*
- **AC5 – Notification**
  - **Given** the daily generation job has finished
  - **When** at least one new fit hint is pending for my categories
  - **Then** I receive one summary e-mail with the number of pending hints and a link to the review list
  - **And** no e-mail is sent if there are no pending hints
- **AC6 – Data change on an approved hint (new) [PO decision]**
  - **Given** a fit hint is approved and live
  - **When** the nightly calculation produces a different hint for the article (e.g. "True to size" instead of "Runs small") or the article falls below the data threshold
  - **Then** a new proposal with status "pending – changed" appears in my review list
  - **And** the current hint stays live until I approve or reject the new proposal

---

### FR-004a – Import supplier size charts per article *(major)*

**Problems**
- **DoR #8:** the story's 3 open questions (categories in scope, mandatory measurements, CSV template) are still unanswered. The 2026-11-12 decision log required them to be clarified "before the next sprint planning".
- **Unclear R1 value (DoR #2):** the "so that" says fit hints and recommendations will use garment measurements. But FR-002 is based only on classified returns, and FR-006 only on purchase history. No story in R1 or R2 consumes the measurements, so the story produces data nobody uses yet.
- **Missing edge case (DoR #4):** there's no AC for a new article that arrives with **no** size chart at all.
- The 5 SP is still a placeholder (DoR #7).

**Recommendation [PO decision]:** First decide whether FR-004a is really an R1 item. If no R1 story uses the measurements, move it to R2 or R3 as an enabler for FR-009 (questionnaire-based recommendation) and FR-008a/b. That would remove the R1 risk. If it stays in R1, name the story that will consume the data.

**Improved version** (assuming it stays, with consumers named explicitly)

> **As a** Category Manager,
> **I want** the measurements of each size (e.g. chest, waist, length in cm) to be imported from the supplier's size chart for every new article in the in-scope categories,
> **so that** size recommendations for customers without enough order history (FR-009) can be based on real garment measurements, reducing size-related returns.

- **Scope (to be confirmed with the data team):** categories = **[TBD, e.g. womenswear tops and trousers]**, mandatory measurements per category = **[TBD]**, template = **[agreed CSV v1, TBD]**
- **AC1 – Import of valid size chart**: *unchanged*
- **AC2 – Missing mandatory measurements**: *unchanged*
- **AC3 – Implausible values**: *unchanged*
- **AC4 – Coverage reporting**: *unchanged*
- **AC5 – No size chart delivered (new)**
  - **Given** a new article in an in-scope category is created in the PIM without a size chart
  - **When** the import runs
  - **Then** the article is flagged "size data missing" and shown in the Category Manager's list from AC2
  - **And** the article can still go live (the size chart is not a blocker for publishing)
- **Dependencies:** PIM import interface, agreed CSV template with suppliers, **consuming story [FR-009 / FR-008a, PO to confirm]**

---

### FR-005 – Track fit hint impact with an A/B test *(minor)*

**Problems**
- **DoR #7:** on 2026-11-12 the story itself noted that 3 SP looks low for persistent assignment, event tracking and order/return attribution across systems. The team hasn't re-estimated it, yet the story is marked *Ready*.
- AC1 says "persistently assigned", but doesn't say whether this is per cookie or per customer. If a visitor browses logged out and later orders logged in on another device, they could land in different groups, which would contaminate the return-rate comparison.
- There's no AC for ending the test (rolling out the winner or switching it off).

**Improved version**

> **As a** Product Owner,
> **I want** fit hints to be rolled out as a 50/50 A/B test with tracking of hint views, orders and returns per test group,
> **so that** I can prove that fit hints reduce the item return rate of affected articles (hypothesis: –3 pp) without lowering PDP conversion (guardrail: ≥ 2.9 %).

- **AC1 – Group assignment**
  - **Given** a visitor with analytics consent opens a product page for the first time
  - **When** the A/B test is active
  - **Then** the visitor is randomly assigned to group A (no fit hint) or group B (fit hint) in a 50/50 split
  - **And** the group is stored per visitor ID and, once the visitor logs in, per customer ID, so a logged-in customer stays in the same group on every device
- **AC2–AC5**: *unchanged*
- **AC6 – End of test (new)**
  - **Given** the planned runtime and return window have passed
  - **When** the PO decides "roll out" or "stop" in the experimentation tool
  - **Then** all visitors get the chosen variant without a deployment, and the final A/B report is archived
- **Refinement:** the team re-estimates the story. If it comes out above 8 SP, split it into (a) assignment and view tracking (AC1, AC2, AC4, AC5) and (b) order/return attribution, report and test end (AC3, AC6).

---

### FR-006 – Personal size recommendation for logged-in customers *(major)*

**Problems**
- **The KPIs can't be measured (DoR #9).** *Recommendation adoption* and *recommendation accuracy* both need to know which size was recommended when the customer ordered. No AC stores or tracks the recommended size, so FR-015a and the R2 success measurement are both blocked.
- **AC2b can never trigger as written.** A fit hint shifts the size by exactly one ("one size up/down"), so the result can never differ from the history-based size by "more than one size". This rule was proposed in the 2026-11-12 review, which was a mistake in that review. What actually needs defining is the case where the shifted size isn't offered for the article.
- **AC3 hides a dependency.** "Get notified when it is back in stock" assumes a back-in-stock feature exists. It isn't listed as a dependency.
- **The consent states don't match FR-011.** AC5 treats "no consent" as one case. FR-011 AC1 distinguishes "not yet decided" (show the consent dialog) from "Not now / withdrawn" (no recommendation).
- **Size:** 8 SP with 7 ACs, covering backend logic, frontend, performance and fallback, is at the DoR limit. The 2026-11-12 note already suggested splitting it.

**Improved version**: recommended split into two stories

> **FR-006a – Calculate and show a personal size recommendation**
> **As a** logged-in customer with previous orders,
> **I want** to see a personal size recommendation on the product page,
> **so that** I can order the size that fits me without ordering several sizes.

- **AC1 – Recommendation shown**: *unchanged*
- **AC2 – Based on kept and returned items**: *unchanged*
- **AC2b – Article fit hint is considered**
  - **Given** my history-based size is L
  - **And** the article has the approved fit hint "Runs large"
  - **When** the recommendation is calculated
  - **Then** the recommendation is M (one size down)
  - **And** if the shifted size is not offered for this article (e.g. "Runs small" and my size is already the largest size), no personal recommendation is shown and only the fit hint is displayed
- **AC4 – Performance**: *unchanged*
- **AC5 – Not enough data or no consent (fallback)**
  - **Given** I am logged in but have kept fewer than 2 items in this category in the last 24 months, **or** I selected "Not now" / withdrew consent (FR-011 AC2)
  - **When** I open a product page
  - **Then** no personal recommendation is shown
  - **And** the non-personal fit hint (FR-002) is shown if available
  - **And** if I have no fit profile, I see the entry point to the fit profile questionnaire (FR-009)
- **AC5b – Consent not yet decided (new)**
  - **Given** I meet the data requirements of AC1 but have not yet decided on consent
  - **When** I open a product page in this category
  - **Then** the consent dialog from FR-011 AC1 is shown instead of the recommendation
- **AC6 – Tracking of the recommended size (new)**
  - **Given** a personal recommendation is shown
  - **When** the recommendation becomes visible
  - **Then** the event `size_reco_shown` is sent with article ID, recommended size and basis (history / fit profile / fit-hint adjusted), if analytics consent is given
  - **And** when I add the article to the cart and order it, the order line in the data warehouse stores `recommended_size`, so that *recommendation adoption* and *recommendation accuracy* can be calculated

> **FR-006b – Recommended size is sold out**
> **As a** logged-in customer whose recommended size is sold out,
> **I want** to be told that my size is not available and get notified when it is back,
> **so that** I don't order a size that is likely to be returned.

- **AC1 – Sold-out message**
  - **Given** my recommended size is sold out
  - **When** I open the product page
  - **Then** I see "Your recommended size [size] is currently sold out", and the other sizes are **not** highlighted as an alternative
- **AC2 – Back-in-stock notification**
  - **Given** the sold-out message is shown
  - **When** I click "Notify me"
  - **Then** I am subscribed to the existing back-in-stock notification for this size
- **Dependencies:** back-in-stock notification service (**confirm it exists**; if not, AC2 becomes its own story)

---

### FR-008a – Personal size recommendation for menswear *(minor)*

**Problems**
- **DoR #7:** the 5 SP is still a placeholder and the team hasn't re-estimated it.
- AC1 requires "2 kept menswear items", but FR-006 requires 2 kept items **in the same category**. It isn't clear whether 2 kept shirts are enough for a trouser recommendation.
- AC1 limits scope to tops, trousers and jackets, but nothing says what happens on other menswear pages (e.g. suits, knitwear).
- It isn't stated whether the fit-hint adjustment (FR-006 AC2b) and the tracking (proposed FR-006 AC6) apply.

**Improved version**

> **As a** logged-in customer buying menswear,
> **I want** to see a personal size recommendation on menswear product pages,
> **so that** I order the right size the first time and do not need to return the item.

- **AC1 – Recommendation in menswear**
  - **Given** I am logged in, have given consent (FR-011) and kept at least 2 items **in the same menswear sub-category** (tops, trousers or jackets) in the last 24 months
  - **When** I open a product page in that sub-category
  - **Then** I see "Your recommended size: [size]" next to the size selector, with the same logic as FR-006, including the fit-hint adjustment (AC2b) and recommended-size tracking (AC6)
- **AC2 – Menswear size systems**: *unchanged*
- **AC3 – Quality gate before go-live**: *unchanged*
- **AC4 – Fallback**: *unchanged*
- **AC5 – Out-of-scope sub-categories (new)**
  - **Given** I open a menswear product page outside tops, trousers and jackets
  - **When** the page loads
  - **Then** no personal recommendation is shown, and the FR-006 AC5 fallback applies

---

### FR-008b – Personal size recommendation for shoes (length only) *(major)*

**Problems**
- **Size system conversion is undefined.** AC2 shows the recommendation in the article's size system. It doesn't say what happens when my kept shoes are in EU sizes and the article is in UK or US sizes. Shoe sizes don't convert 1:1 across brands, so this is the hardest part of the story and has no AC.
- **Size:** the 8 SP placeholder (review estimate 5–8) is at the limit even before conversion logic is added. That makes it a split candidate.
- The same tracking gap as FR-006 applies.

**Improved version**: recommended split

> **FR-008b-1 – Shoe size recommendation (EU sizes, length only)**
> **As a** logged-in customer buying shoes,
> **I want** to see a personal shoe size recommendation on shoe product pages that use EU sizes,
> **so that** I order the right shoe size the first time and do not need to return shoes because they are too small or too large.

- **AC1 – Recommendation for shoes**: *unchanged*, but limited to articles in EU sizes (including half sizes) and based on kept pairs in EU sizes
- **AC2 – Length only**: *unchanged (was AC3)*
- **AC3 – Quality gate before go-live**: *unchanged (was AC4)*
- **AC4 – Fallback**: *unchanged (was AC5)*. It also applies to articles in UK or US sizes until FR-008b-2 is done
- **AC5 – Tracking**: same as the proposed FR-006 AC6

> **FR-008b-2 – Shoe size recommendation across size systems**
> **As a** logged-in customer buying shoes,
> **I want** to get a shoe size recommendation even if the shoe uses a different size system than the shoes I kept,
> **so that** I can buy international brands without guessing the conversion.

- **AC1 – Conversion**
  - **Given** my kept shoes use EU sizes and the article uses UK or US sizes
  - **When** the recommendation is calculated
  - **Then** the size is converted with the **brand-specific** conversion table and shown in the article's size system
- **AC2 – No conversion table**
  - **Given** no conversion table exists for the article's brand
  - **When** I open the product page
  - **Then** no personal recommendation is shown and the FR-006 AC5 fallback applies
- **Dependencies:** brand conversion tables (data source **TBD**; candidate input from FR-004a)

---

### FR-009 – Fit profile for new customers *(minor)*

**Problems**
- **Conflict with FR-006 AC5.** FR-006 shows the questionnaire entry point to logged-in customers with *fewer than 2 kept items*. FR-009 AC1 only shows it to customers with *no order history*. A customer with one kept item falls between the two.
- **Required vs. optional fields.** AC2 lists weight as an input, while AC3 says only height and usual size are required (open since 2026-11-12).
- "Supported category" is not defined.
- **Missing case (DoR #4):** a logged-in customer who completes the questionnaire but **doesn't** consent to storing body data. AC4 covers only the consent case.
- There's no quality gate for questionnaire-based recommendations, although FR-008a and FR-008b define one (≥ 80 % accuracy).

**Improved version**

> **As a** customer without enough order history for a personal recommendation,
> **I want** to enter a few details about my body and fit preferences,
> **so that** I also receive a size recommendation for my first orders in a category.

- **AC1 – Entry point**
  - **Given** I have no fit profile and do not meet the data requirements for a history-based recommendation (FR-006 AC1)
  - **When** I open a product page in a supported category (**R2: [TBD, e.g. womenswear tops, trousers, dresses]**)
  - **Then** I see the link "Find your size in 30 seconds"
- **AC2 – Short questionnaire**
  - **Given** I opened the fit profile questionnaire
  - **When** I enter at least my height and my usual size in one known brand (optional: weight, fit preference "tight / regular / loose")
  - **Then** I see a size recommendation for the current product immediately after submitting
- **AC3 – Validation**: *unchanged* (range checks for height and weight; only height and usual size are mandatory)
- **AC4 – Save profile**: *unchanged*
- **AC4b – Logged in without consent (new)**
  - **Given** I am logged in and complete the questionnaire
  - **And** I do not give consent to store my body data
  - **When** I submit the questionnaire
  - **Then** I see the recommendation for the current product, and my data is handled as in AC5 (session only)
- **AC5 – Guest usage**: *unchanged*
- **AC6 – Quality gate before go-live (new)**
  - **Given** a test group of customers with known kept sizes who fill in the questionnaire
  - **When** questionnaire-based recommendations are compared with their kept sizes
  - **Then** at least 80 % match (KPI "recommendation accuracy")

---

### FR-011 – Consent and opt-out for personalized size recommendations *(minor)*

**Problems**
- **DoR #6:** the consent text still needs the Data Protection Officer's sign-off. That's mentioned only in the story's notes, with no owner or date.
- **Undefined re-ask behaviour (DoR #4):** after "Not now", it isn't defined whether the dialog appears again on the next page, the next session or never (open since 2026-11-12).
- AC3 deletes the fit profile on withdrawal. It doesn't say whether "Did it fit?" feedback (FR-014) is also excluded from recommendations.

**Improved version**

> **As a** customer,
> **I want** to decide whether my order, return and body data is used for size recommendations,
> **so that** I stay in control of my personal data.

- **AC1 – Ask for consent**: *unchanged*
- **AC1b – After "Not now" (new) [PO decision on the interval]**
  - **Given** I selected "Not now"
  - **When** I open further product pages
  - **Then** the consent dialog is not shown again for **30 days**
  - **And** I can give consent at any time in my account privacy settings
- **AC2 – No consent**: *unchanged*
- **AC3 – Withdraw consent**
  - **Given** I have given consent
  - **When** I switch off "Personalized size recommendations" in my account privacy settings
  - **Then** my order, return **and fit feedback (FR-014)** data is no longer used for recommendations from the next page load on
  - **And** my fit profile (body data) is deleted within 30 days
- **AC4 – Audit**: *unchanged*
- **Prerequisite before sprint start:** consent text approved by the DPO (owner and date to be entered)

---

### FR-012 – Warn when the same item is ordered in several sizes *(minor)*

**Problems**
- **AC6 points at a size chart that's no longer in scope.** It links to a "size chart / fit profile questionnaire". The size chart story was rejected on 2026-11-12, so the link target is unclear (open point in the decision log).
- **Gap in AC1:** if the cart holds S and M but my recommended size is L, the outcome is undefined. Should it offer "Keep only size L"? Swap the size? Show nothing?
- AC2 removes the other sizes, but there's no undo if the customer clicks by mistake. This is a minor UX point.

**Improved version**

> **As a** customer who is unsure about the size,
> **I want** to be informed when I have the same item in my cart in several sizes and get help choosing one,
> **so that** I can avoid an unnecessary return.

- **AC1 – Warning in the cart**: *unchanged* (applies when the recommended size is **one of** the sizes in the cart)
- **AC1b – Recommended size not in the cart (new)**
  - **Given** my cart contains the same article in 2 or more sizes
  - **And** my personal recommended size is none of them
  - **When** I open the cart
  - **Then** I see "You have this item in [n] sizes. Based on your data, [size] should fit you best." with the button "Replace with size [size]"
  - **And** clicking it replaces all sizes of this article with one item in the recommended size (if in stock)
- **AC2 – One-click size choice**: *unchanged*, plus an "Undo" link shown for 10 seconds
- **AC3, AC4, AC5, AC7**: *unchanged*
- **AC6 – Neither recommendation nor fit hint**
  - **Given** neither a personal recommendation nor an approved fit hint is available
  - **When** the cart contains the article in several sizes
  - **Then** the hint shows "You have this item in [n] sizes." with a link to the **fit profile questionnaire (FR-009)**

---

### FR-013a – Top fit problems in my category *(major)*

**Problems**
- **The ranking doesn't match the story.** The story promises the articles "with the highest share of size-related returns", but AC1 ranks by overall **item return rate**. An article returned mostly for colour or quality reasons would come out on top, which isn't what the story asks for.
- **DoR #7:** the story has no estimate.
- **DoR #5:** it needs shipped-item data (order lines), not only FR-001 output, to calculate return rates. That dependency isn't listed. The "my categories" mapping is the same open point as in FR-003.
- AC4 calls the view a "dashboard", while AC1 calls it "Return Insights". The naming should be consistent.

**Improved version**

> **As a** Category Manager,
> **I want** to see the articles in my categories with the most size-related returns, including the distribution of fit categories per size,
> **so that** I can address fit problems with suppliers during the season instead of waiting for the monthly report, reducing size-related returns.

- **AC1 – Article ranking**
  - **Given** I am logged in to the backoffice with the role "Category Manager"
  - **When** I open "Return Insights"
  - **Then** I see the 50 articles in my categories (mapping as defined in FR-003 AC1) with the **highest number of size-related returns** in the last 30 days
  - **And** each row shows: article, brand, supplier, shipped items, item return rate, size-related returns and their share of all returns
  - **And** I can re-sort the list by item return rate or by share of size-related returns
- **AC2 – Fit category distribution**: *unchanged*
- **AC3 – Filter**: *unchanged*
- **AC4 – Data freshness**: *unchanged* ("dashboard" changed to "Return Insights")
- **AC5 – Minimum data**: *unchanged*
- **Dependencies:** FR-001 (classification), **order line / shipment data in the data warehouse**, **category-to-Category-Manager mapping (FR-003)**
- **Refinement:** the team estimates the story. If it comes out above 8 SP, split it into (a) ranking and filters and (b) fit distribution per size.

---

### FR-014 – "Did it fit?" feedback after delivery *(major)*

**Problems**
- **The KPI can't be produced.** The [product KPIs](../README.md#product-goal--kpis) define *Customer satisfaction with fit ≥ 4.2 / 5*, measured by the "post-delivery 'Did it fit?' survey". This story collects only "too small / fits well / too large", which can't give a 1–5 score. Either the story or the KPI definition has to change. **[PO decision]**
- **DoR #6:** "marketing / service e-mails" is ambiguous. The legal basis for the feedback e-mail has to be clarified with the DPO (open since 2026-11-12).
- **Conflicting data (DoR #4):** if I answer "fits well" and return the item later, or "too small" and keep it, the story doesn't say which signal wins.
- **Login-less feedback:** AC2 saves feedback without a login. The link has to be personal, safe against tampering, and time-limited. That's not specified.
- No AC tracks the response rate, which is needed to judge whether the data is usable.

**Improved version**

> **As a** customer who received an order,
> **I want** to quickly tell the shop how the items fit and how satisfied I am with the fit,
> **so that** my future size recommendations become more accurate and FitRight can measure customer satisfaction with fit.

- **AC1 – Feedback request**
  - **Given** my order was delivered 5 days ago
  - **And** I can be contacted on the legal basis confirmed by the DPO (**[service e-mail / marketing consent, TBD]**)
  - **When** the daily feedback job runs
  - **Then** I receive an e-mail asking "Did it fit?" for up to 3 fashion items of the order
- **AC2 – One-click feedback**
  - **Given** I opened the feedback e-mail
  - **When** I click "too small", "fits well" or "too large" for an item
  - **Then** my feedback is saved through a personal, signed link that is valid for 30 days, without requiring a login
  - **And** I am asked one optional follow-up question: "How satisfied are you with the fit? (1–5)"
  - **And** I see a thank-you page
- **AC3 – Usage in recommendations**: *unchanged*, if consent under FR-011 is given
- **AC3b – Feedback vs. return (new)**
  - **Given** I gave fit feedback for an item
  - **When** I later return this item with a return reason
  - **Then** the return reason replaces my feedback for this item in the recommendation calculation
- **AC4 – Returned items**: *unchanged*
- **AC5 – Tracking (new)**
  - **Given** feedback e-mails are sent
  - **When** the weekly KPI report is generated
  - **Then** it shows e-mails sent, response rate, the distribution of fit answers and the average satisfaction score (KPI "customer satisfaction with fit")
- **Dependencies:** FR-006 (recommendation calculation), FR-011 (consent), DPO sign-off

---

### FR-015a – Analyze wrong size recommendations (Spike) *(minor)*

**Problems**
- AC1 needs to know which size was recommended for each ordered item. FR-006 doesn't store that yet (see FR-006 AC6 above), so the spike can't deliver AC1 unless that's added first.
- "Order and return data of the last 3 months" needs at least 3 months of live R2 recommendations, plus the return window. The earliest possible start isn't stated, so the spike could be planned before it's possible to do.

**Improved version**

> **As a** Product Owner,
> **I want** to know in which categories, brands and customer segments the size recommendation is most often wrong,
> **so that** we invest model improvements where they reduce the most returns.

- **AC0 – Data available (new, prerequisite)**
  - **Given** FR-006 AC6 (recommended-size logging) has been live for at least 3 months plus the 30-day return window
  - **When** the spike is planned
  - **Then** the data team confirms that `recommended_size` is filled for ≥ 95 % of order lines that had a recommendation
- **AC1 – Accuracy baseline**: *unchanged*
- **AC2 – Root causes and follow-up**: *unchanged*
- **Dependencies:** FR-006 (AC6 tracking), R2 go-live date. **Earliest start:** R2 go-live + 4 months

---

## 3. Top 3 recommendations for the next refinement meeting

1. **Close the open points left over from the last review, starting with the R1 risk FR-004a.**
   Nothing in `/backlog` has changed in 32 days, and all 7 open points from the [decision log](../docs/po-decision-log.md#open-points--not-decided-in-this-round) are still open. Invite the data team to answer the 3 open questions of FR-004a. Before that, decide whether FR-004a belongs in R1 at all: no R1 story uses the measurements yet, and moving it to R2 or R3 would remove the only R1 risk. Then work through the small open points of the "Ready" stories: the FR-001 test set, the FR-002 threshold rules, and "my categories" for FR-003 and FR-013a.

2. **Make the recommendation KPIs measurable before R2 is built.**
   Add recommended-size logging and tracking to FR-006 (proposed AC6). FR-008a and FR-008b inherit it. Without it, the KPIs *recommendation adoption* and *recommendation accuracy* can't be measured, and the spike FR-015a has no data. In the same session, resolve the mismatch between FR-014 (3-option feedback) and the KPI *customer satisfaction with fit ≥ 4.2 / 5*. Either add the 1–5 question or change the KPI definition.

3. **Split and re-estimate the stories at the size limit, and align status labels with the DoR.**
   FR-006 (8 SP, 7 ACs) and FR-008b (8 SP placeholder plus size conversion) are split candidates (proposals FR-006a/b and FR-008b-1/2 above). FR-005, FR-008a and FR-013a still need a team estimate. After that, label as *Ready* only the stories that meet every DoR criterion. Today only FR-007 does. FR-001, FR-002, FR-003 and FR-005 are labelled *Ready* but each fails at least one criterion.

---

*Generated by the weekly automated backlog review routine on 2026-12-14. Story files in `/backlog` were not modified. Previous report: [2026-11-12](backlog-review-2026-11-12.md).*
