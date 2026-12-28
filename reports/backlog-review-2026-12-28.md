# FitRight – Backlog Review (2026-12-28)

This is the weekly automated quality review of [`/backlog`](../backlog/README.md), run before the next refinement meeting.
The story files were **not** changed. Everything below is a proposal for the Product Owner and the team. As the [PO decision log](../docs/po-decision-log.md) puts it: *AI suggests, the PO decides.*

**Review criteria**

1. **Format**: written as *As a … I want … so that …* with a concrete persona or role
2. **Acceptance criteria**: clear, testable *Given / When / Then*, with edge cases and fallbacks defined
3. **Size**: fits into one sprint (INVEST; ≤ 8 SP, estimated by the team; see [DoR](../docs/definition-of-ready.md) #7)
4. **Business value**: the benefit is clear and linked to a FitRight KPI (see [Product Goal & KPIs](../README.md#product-goal--kpis))

**Method:** the [Definition of Ready](../docs/definition-of-ready.md) (DoR) is applied strictly. A story counts as **Ready** only if it meets every DoR criterion. Each gap is labelled *(minor)* or *(major)*. That's why some stories labelled "Ready" in the backlog show up here as "Needs work".

## ⚠️ Status of the review loop

| Signal | Finding |
|---|---|
| Last change to `/backlog` | **2026-11-12**, 46 days ago |
| Open review-report PRs | **6 unmerged, without review comments**: #4 (2026-11-16) to #9 (2026-12-21). This report replaces them all. |
| Decision log | No entry since 2026-11-12. All 7 "open points – not decided in this round" are still open. |
| R1 timing | R1 "Fit Insights" is planned for **Q1**, which starts in 4 days (assuming Q1 2027). None of the five R1 stories meets the DoR. |

**What's different from last week** ([PR #9](https://github.com/ezgiguezel/ai-product-owner-portfolio/pull/9)): the stories are the same, so most findings are carried over. Re-checking them turned up these new points, marked 🆕 in the summary:

- **R1 can't show its result in Q1 unless the A/B test starts by about 18 January** (FR-005: 6 weeks runtime + 30 days return window = 72 days).
- **The spike FR-015a probably doesn't fit in R3 (Q3)**. It needs about 4 months of data after the R2 go-live.
- **FR-002 can show "True to size" for articles that clearly run small.**
- **FR-009 processes guests' body data without asking for consent**, although the product guardrails require explicit consent.
- **FR-007 moves from Ready to Needs work *(minor)*.** Earlier reports missed a guest case and a dependency.

---

## 1. Summary

| Story ID | Title | Status | Main issue |
|---|---|---|---|
| [FR-001](../backlog/FR-001.md) | Classify free-text return reasons | ⚠️ Needs work *(minor)* | The labelled test set for AC3 still doesn't exist (DoR #6). "unclear" (AC2) is missing from AC1's category list. AC4 (personal-data removal) has no measurable pass criterion |
| [FR-002](../backlog/FR-002.md) | Fit hint on the product detail page | ⚠️ Needs work *(minor)* | 🆕 "True to size" can appear on articles that run small. The 60 % rules overlap at exactly 60 %. A "too tight / too long / too short" majority has no defined outcome. Control group A of FR-005 isn't excluded |
| [FR-003](../backlog/FR-003.md) | Review and approve fit hints | ⚠️ Needs work *(minor)* | "My categories" mapping undefined. Nothing says what happens to an approved hint when the data changes |
| [FR-004a](../backlog/FR-004a.md) | Import supplier size charts per article | ❌ Needs work *(major)* | 3 open questions unanswered with Q1 (R1) 4 days away. No R1/R2 story consumes the measurements. No AC for "no size chart delivered" |
| [FR-005](../backlog/FR-005.md) | A/B test for fit hint impact | ⚠️ Needs work *(minor)* | 🆕 Needs 72 days to give a result, which is most of Q1. The re-estimate requested on 2026-11-12 hasn't happened. Group persistence across devices/login is undefined. No AC for ending the test |
| [FR-006](../backlog/FR-006.md) | Personal size recommendation | ❌ Needs work *(major)* | The recommended size isn't logged, so the adoption and accuracy KPIs can't be measured. The AC2b "more than one size" rule can never trigger. 8 SP with 7 ACs makes it a split candidate |
| [FR-007](../backlog/FR-007.md) | Explain the size recommendation | ⚠️ Needs work *(minor)* | 🆕 "Manage my fit data" has no target for guests. 🆕 Dependency on FR-002 not listed. No example reason for fit-profile-based recommendations |
| [FR-008](../backlog/FR-008.md) | Expand FitRight recommendations (Epic) | ➖ Epic, OK | Meets the epic rules. Not pulled into a sprint |
| [FR-008a](../backlog/FR-008a.md) | Personal size recommendation, menswear | ⚠️ Needs work *(minor)* | Placeholder SP. "2 kept menswear items" doesn't match FR-006's "same category" rule. Fit-hint adjustment and tracking inheritance unstated |
| [FR-008b](../backlog/FR-008b.md) | Personal size recommendation, shoes (length) | ❌ Needs work *(major)* | Conversion between EU/UK/US sizes is undefined. The 8 SP placeholder is at the limit, so it's a split candidate |
| [FR-009](../backlog/FR-009.md) | Fit profile for new customers | ⚠️ Needs work *(minor)* | 🆕 No consent step for guests' body data. Entry-point rule conflicts with FR-006 AC5. Required vs. optional fields inconsistent. "Supported category" undefined. Case "logged in, no consent" missing |
| [FR-011](../backlog/FR-011.md) | Consent and opt-out | ⚠️ Needs work *(minor)* | DPO sign-off still missing (DoR #6). Re-ask behaviour after "Not now" undefined |
| [FR-012](../backlog/FR-012.md) | Multi-size warning in the cart | ⚠️ Needs work *(minor)* | AC6 links to a size chart that is out of scope. Case "recommended size isn't one of the sizes in the cart" undefined |
| [FR-013](../backlog/FR-013.md) | Return insights for Category Management (Epic) | ➖ Epic, OK | Meets the epic rules. Not pulled into a sprint |
| [FR-013a](../backlog/FR-013a.md) | Top fit problems in my category | ❌ Needs work *(major)* | Not estimated. AC1 ranks by *overall* return rate, but the story promises the *size-related* worst articles. Shipment-data dependency not listed |
| [FR-014](../backlog/FR-014.md) | "Did it fit?" feedback | ❌ Needs work *(major)* | The 3-option answer can't produce the KPI "satisfaction with fit ≥ 4.2 / 5". Legal basis for the e-mail unclear. Feedback-vs-return conflict undefined. It doesn't say which 3 items are asked about |
| [FR-015a](../backlog/FR-015a.md) | Analyze wrong size recommendations (Spike) | ⚠️ Needs work *(minor)* | Depends on recommended-size logging that FR-006 doesn't have. 🆕 Probably can't start within R3 (Q3), because it needs about 4 months of data after the R2 go-live |
| FR-004, FR-010, FR-015 | *(replaced / closed)* | ➖ Not reviewed | Archived items |

**Result:** 0 Ready · 10 Needs work *(minor)* · 5 Needs work *(major)* · 2 epics OK · 3 closed/replaced. Last week: 1 Ready · 9 minor · 5 major. The only change is FR-007, because of the stricter re-check, not because the story changed.

**Cross-cutting observations**

- **The core R2 KPIs can't be measured yet.** *Recommendation adoption* and *recommendation accuracy* both need the recommended size stored on the order line. FR-006, FR-008a/b and the spike FR-015a all depend on it, and no AC provides it (DoR #9).
- **Labels don't match the DoR.** FR-001, FR-002, FR-003 and FR-005 are labelled *Ready*, but each fails at least one DoR criterion.
- **One undefined rule is shared by two stories.** "My categories" (which articles belong to which Category Manager) is needed by FR-003 and FR-013a. Define it once.
- **Estimates are still missing.** FR-004a, FR-008a and FR-008b have placeholders, FR-005 has an estimate that was flagged as too low, and FR-013a has no estimate.
- **External prerequisites have no owners or dates.** The FR-001 test set, the FR-011 / FR-014 DPO sign-offs and the FR-004a CSV template are all mentioned, but none has a named owner or a due date. With R1 due in Q1, the test set (FR-001) is on the critical path, and so is the template if FR-004a stays in R1.

---

## 2. Stories that need work: problems and improved versions

Unchanged ACs are marked *unchanged* and aren't repeated. **[PO decision]** marks a point where the proposal is one option and the PO has to choose.

### FR-001 – Classify free-text return reasons into fit categories *(minor)*

**Problems**
- **DoR #6:** AC3 needs a labelled test set of 1,000 comments. It's still "to be created together with Customer Service", with no owner or date. This blocks R1.
- AC1 requires "exactly one fit category" from 7, but AC2 adds an eighth value, "unclear". The two ACs contradict each other.
- **AC4 isn't testable as written.** "Personal data is removed" has no pass criterion. A tester needs a defined sample and a threshold.
- No AC covers a failed or late nightly job (DoR #4).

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
- **AC3 – Quality threshold**: *unchanged*. **Prerequisite before sprint start:** the labelled test set exists, with a named owner in Customer Service and a delivery date.
- **AC4 – Personal data**
  - **Given** a test sample of 200 comments that contain names, phone numbers, e-mail or postal addresses
  - **When** the comments are processed
  - **Then** 100 % of phone numbers and e-mail addresses and at least 95 % of names and addresses are removed before any comment is sent to the classification model
- **AC5 – Job failure (new)**
  - **Given** the nightly job fails or hasn't finished by 06:00
  - **When** the failure is detected
  - **Then** the data team gets an alert, the previous results stay valid, and no fit hint is recalculated on incomplete data

---

### FR-002 – Show fit hint on the product detail page *(minor)*

**Problems**
- 🆕 **"True to size" can be wrong.** With 55 % "too small", or 35 % "too small" plus 35 % "too tight", no category exceeds 60 %, so AC2 shows "True to size" on an article that clearly runs small. That can cause the returns the hint should prevent.
- At exactly 60 % "too small", both AC1 ("at least 60 %") and AC2 ("no category exceeds 60 %") are true.
- If "too tight", "too long" or "too short" exceeds 60 %, neither AC1 nor AC2 applies, so the outcome is undefined (DoR #4; open since 2026-11-12).
- It isn't stated whether "unclear" and "not fit-related" returns count toward the 30-return minimum.
- Visitors in A/B control group A (FR-005) must not see the hint, but FR-002 doesn't say so.

**Improved version**

> **As a** customer browsing a product page,
> **I want** to see a short hint on how the item fits (e.g. "Runs small – most customers recommend one size up"),
> **so that** I can choose the right size before ordering and avoid a return.

- **Definition:** *size-related returns* are returns classified as "too small", "too large", "too tight", "too long", "too short" or "true to size". "unclear" and "not fit-related" don't count.
- **AC1 – Runs small / runs large**: as today, based on ≥ 30 *size-related* returns, with ≥ 60 % "too small" (or "too large")
- **AC2 – True to size [PO decision on the 40 % limit]**
  - **Given** an article has at least 30 size-related returns
  - **And** "too large", "too long" and "too short" are each below 40 %, and "too small" + "too tight" together are below 40 %
  - **When** I open the product detail page
  - **Then** I see the hint "True to size"
- **AC2b – No clear picture (new)**
  - **Given** an article has at least 30 size-related returns, but neither AC1 nor AC2 applies
  - **When** the hint is calculated
  - **Then** no hint is shown automatically
  - **And** the article appears in the FR-003 review list with its fit-category distribution, so the Category Manager can pick a predefined text
- **AC3 – Not enough data**, **AC4 – Only approved hints**, **AC5 – Mobile**: *unchanged*
- **AC6 – A/B test (new)**
  - **Given** the FR-005 test is active and I am in control group A or excluded from the test
  - **When** I open the product detail page
  - **Then** no fit hint is shown
- **Dependencies:** FR-001, FR-003, **FR-005**

---

### FR-003 – Review and approve fit hints before publishing *(minor)*

**Problems**
- Nothing defines how articles map to "my categories". FR-013a has the same gap.
- An approved hint can stop matching the data as new returns arrive. It isn't defined whether it stays live, is re-reviewed or is withdrawn (DoR #4).
- AC5 doesn't say whether an e-mail is sent when nothing is pending.

**Improved version**

> **As a** Category Manager,
> **I want** to review AI-generated fit hints for my category before they go live,
> **so that** customers only see hints that I consider correct and that do not damage the relationship with our suppliers.

- **AC1 – Review list**
  - **Given** I am logged in with the role "Category Manager"
  - **And** I am assigned to one or more categories in **[source TBD: PIM category ownership / backoffice user management]**
  - **When** I open the "Fit Hints" view
  - **Then** I see all new fit hints for articles in those categories, with article, brand, proposed hint, number of underlying returns and the fit-category distribution
- **AC2 – Approve**, **AC3 – Reject with reason**, **AC4 – Edit**: *unchanged*
- **AC5 – Notification**: *unchanged*, **and** no e-mail is sent if no hints are pending
- **AC6 – Data change on an approved hint (new) [PO decision]**
  - **Given** a hint is approved and live
  - **When** the nightly calculation produces a different hint or the article falls below the data threshold
  - **Then** a new proposal with status "pending – changed" appears in my review list
  - **And** the current hint stays live until I approve or reject the new proposal

---

### FR-004a – Import supplier size charts per article *(major)*

**Problems**
- **DoR #8:** the 3 open questions (categories in scope, mandatory measurements, CSV template) are unanswered. On 2026-11-12 they were due "before the next sprint planning". R1 starts in Q1, which is 4 days away.
- **Unclear value (DoR #2):** FR-002 uses only classified returns and FR-006 uses only purchase history. No story in R1 or R2 uses the measurements.
- **DoR #4:** no AC covers a new article that arrives with **no** size chart.
- **DoR #7:** 5 SP is still a placeholder.

**Recommendation [PO decision]:** revisit whether FR-004a is really R1. The decision of 2026-11-12 (#1) kept it there because "recommendations and fit hints depend on reliable size data", but the current ACs of FR-002 and FR-006 don't use it. If no R1 story consumes the data, move it to R2/R3 as an enabler for FR-009 and FR-008b-2. That takes the least-prepared story out of R1. If it stays in R1, name the consuming story.

**Improved version** (if kept, with the consumer named)

> **As a** Category Manager,
> **I want** the measurements of each size (e.g. chest, waist, length in cm) to be imported from the supplier's size chart for every new article in the in-scope categories,
> **so that** size recommendations for customers without enough order history (FR-009) can be based on real garment measurements, reducing size-related returns.

- **Scope (confirm with the data team):** categories = **[TBD]**, mandatory measurements per category = **[TBD]**, template = **[CSV v1, TBD]**
- **AC1–AC4**: *unchanged*
- **AC5 – No size chart delivered (new)**
  - **Given** a new in-scope article is created in the PIM without a size chart
  - **When** the import runs
  - **Then** the article is flagged "size data missing" and shown in the Category Manager's list from AC2
  - **And** the article can still go live
- **Dependencies:** PIM import interface, agreed CSV template, consuming story **[FR-009 / FR-008b-2, PO to confirm]**

---

### FR-005 – Track fit hint impact with an A/B test *(minor)*

**Problems**
- **DoR #7:** the story notes that 3 SP looks low, but the team hasn't re-estimated it. It's still labelled *Ready*.
- AC1 says "persistently assigned" but doesn't say whether that's per cookie or per customer. A customer who switches devices or logs in could change groups, which would contaminate the return-rate comparison.
- No AC covers ending the test.
- 🆕 **Timing:** 6 weeks runtime + 30 days return window = 72 days. For a result by 31 March, the test has to start by about 18 January, with FR-001, FR-002 and FR-003 already live. **[PO decision]:** define R1 as "test started in Q1, result in Q2", or cut R1 scope.

**Improved version**

> **As a** Product Owner,
> **I want** fit hints to be rolled out as a 50/50 A/B test with tracking of hint views, orders and returns per test group,
> **so that** I can prove that fit hints reduce the item return rate of affected articles (hypothesis: –3 pp) without lowering PDP conversion (guardrail: ≥ 2.9 %).

- **AC1 – Group assignment**
  - **Given** a visitor with analytics consent opens a product page for the first time
  - **When** the A/B test is active
  - **Then** the visitor is randomly assigned to group A or B (50/50)
  - **And** the group is stored per visitor ID and, after login, per customer ID, so a logged-in customer stays in the same group on every device
- **AC2–AC5**: *unchanged*
- **AC6 – End of test (new)**
  - **Given** the planned runtime and the return window have passed
  - **When** the PO chooses "roll out" or "stop" in the experimentation tool
  - **Then** all visitors get the chosen variant without a deployment, and the final report is archived
- **Refinement:** re-estimate. If it's above 8 SP, split into (a) assignment and view tracking (AC1, AC2, AC4, AC5) and (b) order/return attribution and test end (AC3, AC6).

---

### FR-006 – Personal size recommendation for logged-in customers *(major)*

**Problems**
- **DoR #9: the KPIs can't be measured.** *Recommendation adoption* ("ordered size = recommended size") and *recommendation accuracy* both need the recommended size at order time. No AC stores it. This also blocks FR-015a.
- **AC2b can never trigger.** A fit hint shifts the size by exactly one, so the result can never differ by "more than one size". The case that does need defining is when the shifted size doesn't exist for the article.
- **AC3 has a hidden dependency.** "Get notified when back in stock" assumes a back-in-stock service exists. It isn't listed.
- **Consent states don't match FR-011.** FR-011 separates "not yet decided" (show the dialog) from "Not now / withdrawn". AC5 treats them as one case.
- **Size:** 8 SP with 7 ACs covering backend, frontend, performance and fallback is at the DoR limit.

**Improved version**: split into two stories

> **FR-006a – Calculate and show a personal size recommendation**
> **As a** logged-in customer with previous orders,
> **I want** to see a personal size recommendation on the product page,
> **so that** I can order the size that fits me without ordering several sizes.

- **AC1**, **AC2**, **AC4**: *unchanged*
- **AC2b – Article fit hint is considered**
  - **Given** my history-based size is L and the article has the approved hint "Runs large"
  - **When** the recommendation is calculated
  - **Then** the recommendation is M
  - **And** if the shifted size isn't offered for this article, no personal recommendation is shown and only the fit hint is displayed
- **AC5 – Not enough data or consent declined**: as today, for customers with fewer than 2 kept items in the category **or** who chose "Not now" / withdrew consent
- **AC5b – Consent not yet decided (new)**
  - **Given** I meet the data requirements of AC1 but haven't decided on consent
  - **When** I open a product page in this category
  - **Then** the FR-011 consent dialog is shown instead of the recommendation
- **AC6 – Recommended-size tracking (new)**
  - **Given** a personal recommendation is shown
  - **When** it becomes visible
  - **Then** `size_reco_shown` is sent with article ID, recommended size and basis (history / fit profile / fit-hint adjusted), if analytics consent is given
  - **And** when the article is ordered, the order line stores `recommended_size`, so adoption and accuracy can be calculated

> **FR-006b – Recommended size is sold out**
> **As a** logged-in customer whose recommended size is sold out,
> **I want** to be told my size isn't available and be notified when it's back,
> **so that** I don't order a size that's likely to be returned.

- **AC1 – Sold-out message**
  - **Given** my recommended size is sold out
  - **When** I open the product page
  - **Then** I see "Your recommended size [size] is currently sold out", and no other size is highlighted as an alternative
- **AC2 – Back-in-stock notification**
  - **Given** the sold-out message is shown
  - **When** I click "Notify me"
  - **Then** I'm subscribed to the back-in-stock notification for this size
- **Dependencies:** back-in-stock service (**confirm it exists**; if not, AC2 becomes its own story)

---

### FR-007 – Explain the size recommendation *(minor)*

**Problems**
- 🆕 **DoR #4:** guests can get a recommendation through FR-009 AC5, but AC3 sends everyone to "my fit profile and privacy settings", which guests don't have.
- 🆕 **DoR #5:** the example reason "This item runs small" comes from the approved fit hint, but FR-002 isn't listed as a dependency.
- AC1 has no example reason for recommendations based on the fit profile.

**Improved version**

> **As a** customer who sees a size recommendation,
> **I want** to understand why this size is recommended to me,
> **so that** I can trust the recommendation and decide confidently, without ordering several sizes.

- **AC1 – Explanation on demand**
  - **Given** a personal size recommendation is shown on the product page
  - **When** I tap on "Why this size?"
  - **Then** I see 1 to 3 reasons that were actually used in the calculation, e.g. "You kept 3 items from this brand in size L", "This item runs small" or "Based on your fit profile"
- **AC2 – No sensitive data shown**, **AC4 – Tracking**: *unchanged*
- **AC3 – Link to settings**: *unchanged*, for logged-in customers
- **AC3b – Guests (new)**
  - **Given** I am not logged in and the recommendation is based on the questionnaire (FR-009)
  - **When** the explanation is open
  - **Then** I see "Change my answers" instead of "Manage my fit data", and it reopens the questionnaire with my answers from this session
- **Dependencies:** FR-006, FR-009, **FR-002**

---

### FR-008a – Personal size recommendation for menswear *(minor)*

**Problems**
- **DoR #7:** 5 SP is a placeholder.
- AC1 requires "2 kept menswear items", but FR-006 requires 2 kept items **in the same category**. It's unclear whether 2 shirts are enough for a trouser recommendation.
- It isn't defined what happens on menswear pages outside tops, trousers and jackets.
- It doesn't say whether FR-006 AC2b (fit-hint adjustment) and the proposed AC6 (tracking) apply.

**Improved version**

> **As a** logged-in customer buying menswear,
> **I want** to see a personal size recommendation on menswear product pages,
> **so that** I order the right size the first time and do not need to return the item.

- **AC1 – Recommendation in menswear**
  - **Given** I am logged in, have consented (FR-011) and kept at least 2 items **in the same menswear sub-category** (tops, trousers or jackets) in the last 24 months
  - **When** I open a product page in that sub-category
  - **Then** I see "Your recommended size: [size]", using the FR-006 logic including the fit-hint adjustment (AC2b) and recommended-size tracking (AC6)
- **AC2–AC4**: *unchanged*
- **AC5 – Out-of-scope sub-categories (new)**
  - **Given** I open a menswear product page outside tops, trousers and jackets
  - **When** the page loads
  - **Then** no personal recommendation is shown, and the FR-006 AC5 fallback applies

---

### FR-008b – Personal size recommendation for shoes (length only) *(major)*

**Problems**
- **Conversion between size systems is undefined.** AC2 shows the article's own size system, but nothing says what happens when my kept shoes are EU and the article is UK or US. Shoe sizes don't convert 1:1 across brands. This is the hardest part of the story, and it has no AC.
- **Size:** the 8 SP placeholder is at the limit before conversion is counted.
- It has the same tracking gap as FR-006.

**Improved version**: split into two stories

> **FR-008b-1 – Shoe size recommendation (EU sizes, length only)**
> **As a** logged-in customer buying shoes,
> **I want** to see a personal shoe size recommendation on shoe product pages that use EU sizes,
> **so that** I order the right shoe size the first time and do not need to return shoes because they are too small or too large.

- **AC1**: as today, limited to EU-size articles (including half sizes) and EU-size kept pairs
- **AC2 – Length only** (was AC3), **AC3 – Quality gate** (was AC4): *unchanged*
- **AC4 – Fallback** (was AC5): *unchanged*. Also applies to UK/US-size articles until FR-008b-2 is done.
- **AC5 – Tracking**: as proposed for FR-006 AC6

> **FR-008b-2 – Shoe size recommendation across size systems**
> **As a** logged-in customer buying shoes,
> **I want** a shoe size recommendation even if the shoe uses a different size system than the shoes I kept,
> **so that** I can buy international brands without guessing the conversion.

- **AC1 – Conversion**
  - **Given** my kept shoes use EU sizes and the article uses UK or US sizes
  - **When** the recommendation is calculated
  - **Then** the size is converted with the **brand-specific** conversion table and shown in the article's size system
- **AC2 – No conversion table**
  - **Given** no conversion table exists for the brand
  - **When** I open the product page
  - **Then** no personal recommendation is shown and the FR-006 AC5 fallback applies
- **Dependencies:** brand conversion tables (source **TBD**; possibly FR-004a)

---

### FR-009 – Fit profile for new customers *(minor)*

**Problems**
- **Conflict with FR-006 AC5.** FR-006 shows the questionnaire link to customers with *fewer than 2 kept items*. FR-009 AC1 shows it only to customers with *no order history*. A customer with one kept item falls between the two.
- AC2 lists weight as an input, but AC3 makes everything except height and usual size optional (open since 2026-11-12).
- "Supported category" is undefined.
- **DoR #4:** the case of a logged-in customer who declines to store body data is missing.
- 🆕 **Guest consent is missing.** AC5 uses guests' body data for the session without asking. The product guardrails require explicit consent for body data, and not storing the data doesn't replace that. To be confirmed with the DPO.
- There's no quality gate, although FR-008a/b have one (≥ 80 % accuracy).

**Improved version**

> **As a** customer without enough order history for a personal recommendation,
> **I want** to enter a few details about my body and fit preferences,
> **so that** I also receive a size recommendation for my first orders in a category.

- **AC1 – Entry point**
  - **Given** I have no fit profile and don't meet the requirements of FR-006 AC1
  - **When** I open a product page in a supported category (**R2: [TBD]**)
  - **Then** I see the link "Find your size in 30 seconds"
- **AC2 – Short questionnaire**
  - **Given** the questionnaire is open
  - **When** I enter at least height and usual size in one known brand (optional: weight, fit preference)
  - **Then** I see a size recommendation for the current product immediately after submitting
- **AC3 – Validation**, **AC4 – Save profile**: *unchanged*
- **AC4b – Logged in, storage declined (new)**
  - **Given** I am logged in, agree to one-time use of my body data (AC5) but don't consent to storing it
  - **When** I submit the questionnaire
  - **Then** I see the recommendation, and my data is only used for the current session
  - **Note:** FR-011 AC2 says no personal recommendation is shown after "Not now". Add an exception there for this one-time use **[PO decision, with DPO]**
- **AC5 – Guest usage**
  - **Given** I am not logged in and have ticked "Use my details for a size recommendation in this session"
  - **When** I submit the questionnaire
  - **Then** my data is only used for the current session and is deleted when the session ends
  - **And** without the tick I can't submit, and no body data is sent
- **AC6 – Quality gate before go-live (new)**
  - **Given** a test group of customers with known kept sizes fills in the questionnaire
  - **When** their recommendations are compared with their kept sizes
  - **Then** at least 80 % match (KPI "recommendation accuracy")

---

### FR-011 – Consent and opt-out for personalized size recommendations *(minor)*

**Problems**
- **DoR #6:** DPO sign-off on the consent text is mentioned only in the notes, with no owner or date.
- After "Not now", it isn't defined when the dialog appears again (open since 2026-11-12).
- AC3 doesn't say whether "Did it fit?" feedback (FR-014) is also excluded after consent is withdrawn.

**Improved version**

> **As a** customer,
> **I want** to decide whether my order, return and body data is used for size recommendations,
> **so that** I stay in control of my personal data.

- **AC1**, **AC2**, **AC4**: *unchanged*
- **AC1b – After "Not now" (new) [PO decision on the interval]**
  - **Given** I selected "Not now"
  - **When** I open further product pages
  - **Then** the dialog isn't shown again for **30 days**
  - **And** I can give consent at any time in my privacy settings
- **AC3 – Withdraw consent**: as today, **plus** fit feedback (FR-014) is no longer used from the next page load on
- **Prerequisite before sprint start:** consent text approved by the DPO (owner and date to be entered)

---

### FR-012 – Warn when the same item is ordered in several sizes *(minor)*

**Problems**
- AC6 links to a "size chart". The size-chart story was rejected on 2026-11-12, so the link target is undefined.
- If the cart holds S and M but my recommended size is L, the outcome isn't defined.
- AC2 has no undo for an accidental click (minor UX point).

**Improved version**

> **As a** customer who is unsure about the size,
> **I want** to be informed when I have the same item in my cart in several sizes and get help choosing one,
> **so that** I can avoid an unnecessary return.

- **AC1**: *unchanged* (applies when the recommended size is one of the sizes in the cart)
- **AC1b – Recommended size not in the cart (new)**
  - **Given** my cart has the article in 2 or more sizes and my recommended size is none of them
  - **When** I open the cart
  - **Then** I see "You have this item in [n] sizes. Based on your data, [size] should fit you best." with "Replace with size [size]"
  - **And** clicking it replaces all sizes of this article with one item in the recommended size, if it's in stock
- **AC2**: *unchanged*, plus an "Undo" link for 10 seconds
- **AC3, AC4, AC5, AC7**: *unchanged*
- **AC6 – Neither recommendation nor fit hint**: as today, but the link goes to the **fit profile questionnaire (FR-009)** only

---

### FR-013a – Top fit problems in my category *(major)*

**Problems**
- **The ranking doesn't match the story.** The story promises the articles with the highest share of *size-related* returns, but AC1 ranks by *overall* item return rate, so articles returned for colour or quality reasons can come out on top. The proposal ranks by the *number* of size-related returns, because a pure share would favour articles with very few returns. **[PO decision]**
- **DoR #7:** not estimated.
- **DoR #5:** return rates need shipment / order-line data, not only FR-001 output. That dependency isn't listed, and "my categories" is the same open point as FR-003.
- Naming is inconsistent: "Return Insights" (AC1) vs. "dashboard" (AC4).

**Improved version**

> **As a** Category Manager,
> **I want** to see the articles in my categories with the most size-related returns, including the distribution of fit categories per size,
> **so that** I can address fit problems with suppliers during the season instead of waiting for the monthly report, reducing size-related returns.

- **AC1 – Article ranking**
  - **Given** I am logged in with the role "Category Manager"
  - **When** I open "Return Insights"
  - **Then** I see the 50 articles in my categories (mapping as in FR-003 AC1) with the **highest number of size-related returns** in the last 30 days
  - **And** each row shows article, brand, supplier, shipped items, item return rate, size-related returns and their share of all returns
  - **And** I can re-sort by item return rate or by size-related share
- **AC2, AC3, AC5**: *unchanged*
- **AC4**: *unchanged*, with "dashboard" replaced by "Return Insights"
- **Dependencies:** FR-001, **order-line / shipment data in the DWH**, **category-to-Category-Manager mapping (FR-003)**
- **Refinement:** estimate. If it's above 8 SP, split into (a) ranking and filters and (b) fit distribution per size.

---

### FR-014 – "Did it fit?" feedback after delivery *(major)*

**Problems**
- **The KPI can't be produced.** *Customer satisfaction with fit ≥ 4.2 / 5* is measured by this survey, but the story collects only "too small / fits well / too large". That can't produce a 1–5 score. **[PO decision]:** change the story or change the KPI.
- **DoR #6:** "marketing / service e-mails" is ambiguous. The legal basis has to be confirmed with the DPO.
- **DoR #4:** if I say "fits well" and then return the item, or "too small" and keep it, the story doesn't say which signal wins.
- The login-less link in AC2 has to be personal, tamper-proof and time-limited. That isn't specified.
- AC1 asks about "up to 3 fashion items", but doesn't say **which** 3 when an order has more.
- No tracking of the response rate.

**Improved version**

> **As a** customer who received an order,
> **I want** to quickly tell the shop how the items fit and how satisfied I am with the fit,
> **so that** my future size recommendations become more accurate and FitRight can measure customer satisfaction with fit.

- **AC1 – Feedback request**
  - **Given** my order was delivered 5 days ago
  - **And** I can be contacted on the legal basis confirmed by the DPO (**[TBD]**)
  - **When** the daily feedback job runs
  - **Then** I receive an e-mail asking "Did it fit?" for up to 3 kept fashion items. If there are more, the items that had a personal recommendation come first, then the highest price.
- **AC2 – One-click feedback**
  - **Given** I opened the e-mail
  - **When** I click "too small", "fits well" or "too large" for an item
  - **Then** my answer is saved through a personal, signed link valid for 30 days, without login
  - **And** I'm asked one optional question: "How satisfied are you with the fit? (1–5)"
  - **And** I see a thank-you page
- **AC3 – Usage in recommendations**: *unchanged*, if consent under FR-011 is given
- **AC3b – Feedback vs. return (new)**
  - **Given** I gave fit feedback for an item
  - **When** I later return it with a return reason
  - **Then** the return reason replaces my feedback in the recommendation calculation
- **AC4 – Returned items**: *unchanged*
- **AC5 – Tracking (new)**
  - **Given** feedback e-mails are sent
  - **When** the weekly KPI report is generated
  - **Then** it shows e-mails sent, response rate, the distribution of fit answers and the average satisfaction score
- **Dependencies:** FR-006, FR-011, DPO sign-off

---

### FR-015a – Analyze wrong size recommendations (Spike) *(minor)*

**Problems**
- AC1 needs the recommended size per ordered item, which FR-006 doesn't store yet.
- It needs ≥ 3 months of live R2 data plus the 30-day return window, but no earliest start date is given.
- 🆕 **Roadmap conflict:** the spike is planned for R3 (Q3). If R2 goes live at the end of Q2, the data is complete at the end of October, in Q4. It only fits into Q3 if R2 goes live in May or earlier. **[PO decision]:** move it after R3, or run a smaller first analysis on early data.

**Improved version**

> **As a** Product Owner,
> **I want** to know in which categories, brands and customer segments the size recommendation is most often wrong,
> **so that** we invest model improvements where they reduce the most returns.

- **AC0 – Data available (new, prerequisite)**
  - **Given** FR-006 AC6 (recommended-size logging) has been live for at least 3 months plus the 30-day return window
  - **When** the spike is planned
  - **Then** the data team confirms that `recommended_size` is filled for ≥ 95 % of order lines that had a recommendation
- **AC1**, **AC2**: *unchanged*
- **Dependencies:** FR-006 AC6, R2 go-live. **Earliest start:** R2 go-live + 4 months

---

## 3. Top 3 recommendations for the next refinement meeting

1. **Fix the R1 plan before Q1 starts.**
   Decide three things: is R1 done when the A/B test *starts* or when it has a *result* (a result in Q1 needs a start by about 18 January)? Does FR-004a stay in R1? Who delivers the labelled test set for FR-001, and by when? Then close the small gaps in FR-001, FR-002, FR-003 and FR-005, starting with the "True to size" rule in FR-002, because it affects what customers see.

2. **Settle consent and KPI measurement for R2.**
   Take one list to the DPO: the consent text (FR-011), guest body data (FR-009) and the legal basis for the feedback e-mail (FR-014). Add recommended-size logging to FR-006 (proposed AC6). Without it, *recommendation adoption* and *accuracy* can't be measured and the spike FR-015a has no data. Split FR-006 into FR-006a/b.

3. **Work through the open decisions once, then restart the review loop.**
   Record accept / reject / partly for the points below in the [decision log](../docs/po-decision-log.md) and close PRs #4–#9 as superseded. Consider pausing this weekly routine until the backlog changes, because it otherwise repeats mostly the same list.

**Decision list for the meeting**

| # | Decision | Story | Proposal |
|---|---|---|---|
| 1 | Is R1 done at test start or at test result? | FR-005 | Test started in Q1, result in Q2 |
| 2 | Keep the size chart import in R1? | FR-004a | Move to R2/R3 unless an R1 story uses the data |
| 3 | When may "True to size" be shown? | FR-002 | Only if no fit problem reaches 40 % |
| 4 | What happens to an approved hint when the data changes? | FR-003 | Stays live, new proposal goes to review |
| 5 | When is the consent dialog shown again after "Not now"? | FR-011 | After 30 days |
| 6 | One-time use of body data without storing it? | FR-009, FR-011 | Yes, with an explicit tick, after DPO check |
| 7 | How is "satisfaction with fit ≥ 4.2 / 5" measured? | FR-014 | Add one optional 1–5 question |
| 8 | Rank articles by number or share of size-related returns? | FR-013a | By number, re-sortable by share |
| 9 | When does the accuracy spike run? | FR-015a | R2 go-live + 4 months |

---

*Generated by the weekly automated backlog review routine on 2026-12-28. Story files in `/backlog` were not modified. Previous reports: [2026-11-12](backlog-review-2026-11-12.md) (merged); 2026-11-16 to 2026-12-21 in open PRs #4–#9.*
