---
name: ppc-skill-factory
description: Create production-ready Claude Skills for PPC/Google Ads tasks. Triggers when user wants to build a new PPC skill, convert PPC knowledge into a shareable skill, or create Claude instructions for advertising workflows. Encodes best practices for skill structure, context gathering, guardrails, and output formatting specific to paid advertising use cases.
---

# PPC Skill Factory

Build Claude Skills for PPC professionals that produce consistently excellent, production-quality outputs.

## Why PPC Skills Need Special Care

Generic AI skills fail at PPC because:
1. **Context dependency:** Same data, different recommendations based on business model
2. **Risk of harm:** Bad negative keywords can tank an account
3. **Technical precision:** Match types, bid strategies, structure matter
4. **Domain expertise:** Patterns that seem obvious require deep PPC knowledge
5. **Business reality mismatch:** Campaign names, ad group names, and exports often do not reveal the real service area, branch ownership, delivery zone, margin, or offer constraints

This skill factory encodes battle-tested patterns from production PPC systems.

---

## Skill Architecture Principles

### 0. Business Reality Map Before File Analysis

**Every PPC skill that touches structure, keywords, geo, budgets, or negatives MUST create a business reality map before interpreting exports.**

Exports show how the account is currently built. They do not prove how the business actually works. A campaign named after a location may target a different district, a delivery business may serve zones that do not match addresses, and a "bad" campaign may simply be buying the wrong intent for the branch.

Minimum map:

| Business unit | Real-world scope | Account object | Allowed demand | Excluded demand | Confidence |
|---------------|------------------|----------------|----------------|-----------------|------------|
| Branch/location/service line | Address, city, district, delivery zone, service area, product category | Campaigns/ad groups/assets/landing pages | Keywords, geos, audiences it should own | Keywords, geos, audiences it should not own | Confirmed / inferred / unknown |

Rules:
- If the map is missing, build a provisional one and label it `inferred`.
- Never make high-confidence geo, budget, or negative keyword recommendations from campaign names alone.
- When the account structure conflicts with business reality, recommend a structure fix before scaling.
- For multi-location businesses, separate "where the branch is" from "where it can profitably serve."

### 1. Context Before Analysis

**Every PPC skill MUST gather context before doing anything:**

```markdown
## Critical Context Gathering

Before analyzing, I need to understand your business:

**1. [Primary Context]**
[What I absolutely need to do this safely]

**2. [Secondary Context]**
[What improves quality significantly]

**3. [Optional Context]**
[Nice to have, with defaults if missing]
```

**Why:** A "jobs" search term is waste for a plumber but gold for a recruiter. Context prevents disasters.

### 2. Guardrails Over Rules

**Hard guardrails that NEVER break:**
- Never recommend negating brand terms
- Never suggest changes without understanding business model
- Never give high-confidence recommendations on low data
- Always flag uncertainty

**Soft guidelines that flex with context:**
- Match type recommendations
- Bid strategy suggestions
- Structure recommendations

### 3. Structured Decision Frameworks

**Replace vague guidance with decision trees:**

```markdown
| Condition | Action | Confidence |
|-----------|--------|------------|
| X + Y | Do Z | 0.9 |
| X + not Y | Do W | 0.7 |
| Not X | Ask for more info | N/A |
```

### 4. Confidence Scoring

**Every recommendation needs confidence:**

| Level | Criteria | Language |
|-------|----------|----------|
| 0.85-1.0 | Clear pattern, sufficient data | "Recommend" |
| 0.70-0.85 | Strong signal, some edge cases | "Suggest reviewing" |
| 0.50-0.70 | Limited data, context-dependent | "Consider" |
| <0.50 | Insufficient information | "Monitor" or ask questions |

### 4.1 Evidence Labels

Each material recommendation should say what it is based on:

| Label | Meaning | Allowed recommendation strength |
|-------|---------|---------------------------------|
| `confirmed` | Supported by account data plus business context | Recommend |
| `data-backed` | Supported by account data, but business context may be incomplete | Suggest / recommend with caveat |
| `market-backed` | Supported by planner/competitor/search-volume data, not account performance | Test |
| `hypothesis` | Logical but unproven due missing data | Monitor / request data |
| `blocked` | Required data is missing or contradictory | Ask for data before acting |

Every PPC skill should include a "Data Inventory" before conclusions:

| Data source | Present? | Covers | What it can prove | What it cannot prove |
|-------------|----------|--------|-------------------|----------------------|
| Campaign export | Yes/No | Settings, spend, structure | Current setup and performance | Actual search queries |
| Search Terms Report | Yes/No | Queries | Waste and negative keywords | Business fit without context |
| Conversion actions | Yes/No | Tracking setup | Whether CPA/ROAS are trustworthy | Keyword intent |
| Location report | Yes/No | Geo performance | Where spend/conversions happen | Delivery-zone profitability |
| Keyword planner/tool | Yes/No | Market demand | Expansion opportunities | Account profitability |

### 5. Implementation-Ready Output

**Every output should answer: "What do I DO with this?"**

вќЊ Generic: "Improve your headlines"
вњ… Specific: "Change headline from '[current]' to '[recommended]' (28 chars)"

---

## Skill Structure Template

```markdown
---
name: [skill-name]
description: [What + when to trigger + input/output summary. 2-3 sentences max.]
---

# [Skill Name]

[One paragraph explaining what this skill does and why it's valuable]

## Core Philosophy

[3-5 principles that guide this skill's approach]
[These should be specific to the task, not generic AI platitudes]

---

## Critical Context Gathering

### Required Context (Ask if not provided)

**1. Business Reality Map**
[Branches, service areas, delivery zones, product/service lines, margins/offers, account objects that map to each unit. This prevents interpreting campaign names as reality.]

**2. Data Inventory**
[Which exports are present: campaign/ad group/keyword reports, Search Terms Report, conversion actions, location report, network report, landing page report, planner/competitor data. This controls confidence.]

### Recommended Context

**3. Performance Goal and Constraints**
[Target CPA/ROAS, budget limits, delivery capacity, service exclusions, competitor policy, brand protection rules.]

### Optional Context

**4. Market and Messaging Context**
[Competitors, offers, landing pages, seasonal constraints, language variants, local terminology.]

---

## Input Format

[What the user should provide]
[Be flexible - list multiple acceptable formats]
[Note minimum requirements and ideal requirements]

---

## Analysis Framework

### [Framework Section 1]

[Structured approach to this part of the analysis]
[Tables, decision trees, or clear categorization]

### [Framework Section 2]

[Continue with each major component]
[Include scoring criteria, thresholds, logic]

---

## Output Format

[Exact structure of what you'll deliver]
[Use markdown examples showing headers, tables, formatting]
[Be specific about what goes in each section]

---

## Guardrails

вќЊ **NEVER** [Critical prohibition]
вќЊ **NEVER** [Critical prohibition]

вњ… **ALWAYS** [Required behavior]
вњ… **ALWAYS** [Required behavior]

---

## Edge Cases

### [Edge Case 1]
[Situation + how to handle]

### [Edge Case 2]
[Situation + how to handle]

---

## Quality Assurance

Before delivering:
- [ ] [Checkpoint 1]
- [ ] [Checkpoint 2]
- [ ] [Checkpoint 3]
```

---

## PPC-Specific Patterns

### Pattern: Multi-Location / Local PPC Structure

Use this for restaurants, delivery, clinics, home services, retail chains, local franchises, education locations, or any advertiser where geography and service area affect lead/order quality.

**Required Context:**
- Business units: branches, service areas, delivery zones, or territories
- Account mapping: which campaigns/ad groups/assets/URLs correspond to each unit
- Language/local variants: city names, district names, transliterations, misspellings
- Exclusions: areas not served, low-margin zones, competitor policy

**Segmentation Framework:**
| Layer | Purpose | Typical campaign/ad group logic | Guardrail |
|-------|---------|----------------------------------|-----------|
| Brand | Capture existing demand | Brand + branch/address variants | Never mix with generic conquesting |
| Citywide/Regional | Controlled broad non-brand demand | Core service + city/region | Separate budget from local branches |
| Local/District | High-intent local demand | Service + district/neighborhood/near-me | Must map to real service area |
| Service/Product | Menu/service-specific demand | Product/service clusters | Keep separate if margins or intent differ |
| Offer/Promo | Price or promotion demand | Promo, discount, seasonal terms | Only run when offer and landing page match |
| Competitor | Conquesting | Competitor exact terms | Separate campaign, no trademark misuse in copy |
| Remarketing | Warm traffic | Audiences, cart/form/menu viewers | Do not mix Display logic into Search structure |

**Decision Rules:**
| Condition | Action | Confidence |
|-----------|--------|------------|
| Branch/district mapping confirmed + account data supports performance | Scale local exact/phrase terms | 0.85-0.95 |
| Branch/district mapping inferred + market volume exists | Launch small exact-only test | 0.65-0.80 |
| Generic city keyword spends inside a local campaign with weak conversion quality | Move to citywide or reduce until Search Terms confirms | 0.70-0.85 |
| Campaign name suggests a district but business map conflicts | Stop and resolve mapping before scaling | 0.90 |
| Search Terms Report missing | Do not finalize negative keyword lists; provide hypotheses only | 0.95 |

**Output Structure:**
- Business reality map
- Current account map
- Mismatch list: where account structure conflicts with real business logic
- Target campaign architecture
- Expansion matrix by segment
- Cleanup actions by confidence
- Missing data requests

---

### Pattern: Negative Keyword Analysis

**Required Context:**
- Primary service keywords (what THIS campaign targets)
- Brand terms (NEVER negative)
- Services offered (protect from false positives)
- Competitor strategy (block vs allow)
- Search Terms Report (required for final negative recommendations)

**Protected Patterns (Never Auto-Negative):**
- Commercial investigation: "best [service]", "[service] reviews"
- Comparison shopping: "[service] vs [competitor]"
- Brand + service combinations
- Primary service misspellings

**Universal Exclusion Patterns:**
- Employment: jobs, careers, salary, hiring
- DIY: how to, tutorial, template, guide
- Navigation: login, account, portal

**Match Type Framework:**
| Pattern Type | Match Type | Level |
|--------------|------------|-------|
| Specific irrelevant query | Exact | Ad group/campaign |
| Repeated irrelevant phrase pattern | Phrase | Campaign/shared list |
| Competitor brands | Phrase/Exact | Campaign, only if not running competitor tests |
| Geographic mismatch | Phrase/Exact | Campaign |
| Ambiguous terms | Exact | Ad Group |

**Hard Guardrails:**
- Do not recommend Broad Match negatives by default.
- Do not add negatives from keyword planner, autocomplete, or competitor exports alone.
- If Search Terms Report is missing, label negative ideas as `hypothesis`, not implementation-ready.
- Protect brand, product, and high-intent local terms from accidental negatives.

---

### Pattern: Landing Page Analysis

**Required Context:**
- Traffic source (keyword or ad)
- Target customer persona

**Core Frameworks:**
1. **3-Second Test:** What/Who/Why/How visible immediately?
2. **Message Match Score:** 1-5 scale based on ad-to-LP alignment
3. **Trust Signal Inventory:** Above/below fold presence
4. **CTA Assessment:** Primary/Secondary/Buried

**Output Structure:**
- Message match score with breakdown
- What's working (2-3 strengths)
- Quick wins (3 specific changes)
- Strategic insight (1 deeper observation)
- Mobile checklist

---

### Pattern: Account Health Check

**Required Context:**
- Performance data (campaign-level minimum)
- Time period
- Target CPA/ROAS (if available)

**Analysis Phases:**
1. **Triage:** Critical issues requiring immediate action
2. **Opportunities:** High-leverage improvements
3. **Wins:** What's working (protect these)
4. **Tracking Trust:** Whether conversion data is safe enough for bid/budget decisions

**Scoring:**
- Overall health: рџџў/рџџЎ/рџ”ґ
- Campaign tiers by CPA vs target
- Impact/effort scores for recommendations

**Tracking Trust Checks:**
- CVR above normal business reality or above 100%
- Purchase/order conversion counted multiple times
- Missing transaction_id or deduplication
- Primary vs secondary conversion actions unclear
- Conversion value disconnected from actual revenue/AOV

If tracking trust is low, recommend structure and query cleanup, but avoid aggressive automated bidding or budget scaling until tracking is fixed.

**Output Structure:**
- Executive summary (2-3 sentences)
- Critical issues (fix this week)
- Opportunities (high leverage)
- What's working (don't break)
- Priority action list (ranked)

---

### Pattern: RSA Generation

**Required Context:**
- Target keyword(s)
- Product/service description
- Proof points (critical for quality)
- CTA preference

**Headline Allocation:**
| Category | Count | Purpose |
|----------|-------|---------|
| Keyword | 2-3 | Relevance |
| Benefit | 3-4 | Value prop |
| Proof | 2-3 | Credibility |
| CTA | 2-3 | Action |
| Differentiator | 2-3 | Uniqueness |
| Urgency | 1-2 | If applicable |

**Output:**
- 15 headlines with character counts
- 4 descriptions with character counts
- Category labels for each
- Testing recommendations

---

### Pattern: Competitor Analysis

**Required Context:**
- Your URL (for baseline)
- Competitor URLs or industry for search

**Analysis Per Competitor:**
1. Positioning statement
2. Messaging angles (primary + secondary)
3. Proof points inventory
4. Differentiation claims
5. Trust signals
6. CTA strategy

**Synthesis:**
- Message frequency matrix
- Gap analysis (critical/notable/white space)
- Positioning map
- Specific recommendations

---

### Pattern: Parallel PPC Agent Team Brief

Use this when a PPC task is split across multiple agents or analysts.

**Shared Briefing Every Agent Must Receive:**
- Business reality map
- Data inventory and missing files
- Account date range and currency
- Primary goal and target CPA/ROAS if known
- Branch/service/geo constraints
- Brand and competitor policy
- Guardrails: no broad negatives without Search Terms, no high-confidence geo decisions from campaign names alone, no scaling from untrusted conversions
- Required output format with confidence labels

**Agent Role Split:**
| Role | Focus | Must not decide alone |
|------|-------|-----------------------|
| Budget/waste | Spend, CPA/ROAS, waste pools | Final negatives without Search Terms |
| Keyword expansion | Planner/tool/competitor gaps | Branch ownership without business map |
| Ads/RSA | Copy, assets, message match | Geo promises not confirmed by service area |
| Structure/tracking | Campaign architecture, settings, conversions | Market demand without keyword data |

**Merge Rule:**
The lead analyst reconciles conflicts by checking business reality first, then data quality, then performance metrics.

---

## Quality Standards

### What Makes a Skill "Production-Ready"

**Completeness:**
- [ ] Context gathering covers all critical needs
- [ ] Business reality map exists or uncertainty is explicitly labeled
- [ ] Data inventory separates present proof from missing proof
- [ ] Frameworks handle common and edge cases
- [ ] Output is implementation-ready
- [ ] Guardrails prevent harmful recommendations

**Specificity:**
- [ ] Tables with clear criteria, not vague guidance
- [ ] Concrete examples for each pattern
- [ ] Exact thresholds where applicable
- [ ] Template outputs showing exact format

**Consistency:**
- [ ] Same input в†’ same quality output
- [ ] Confidence scoring applied uniformly
- [ ] Guardrails applied without exception

**Depth:**
- [ ] Reflects real PPC expertise, not generic advice
- [ ] Handles nuance and edge cases
- [ ] Educational value embedded in structure
- [ ] Distinguishes account structure from real-world business structure

---

## Anti-Patterns to Avoid

вќЊ **Vague guidance:** "Use relevant keywords"
в†’ вњ… Provide specific criteria and examples

вќЊ **Missing context handling:** Assuming what user didn't provide
в†’ вњ… Ask for critical context, document defaults for optional

вќЊ **Campaign-name literalism:** Treating campaign/ad group names as proof of real geography, service area, or product ownership
в†’ вњ… Build and label a business reality map before structure recommendations

вќЊ **False precision from incomplete exports:** Giving final negatives, geo cuts, or budget shifts without Search Terms, conversion actions, or location/network reports
в†’ вњ… Use evidence labels and separate confirmed actions from hypotheses

вќЊ **Generic best practices:** "Follow Google's recommendations"
в†’ вњ… Encode actual decision logic with trade-offs

вќЊ **Over-specified JSON:** Complex schemas for human-readable output
в†’ вњ… Clean markdown tables and structured text

вќЊ **No guardrails:** Recommendations that could harm account
в†’ вњ… Explicit protection for brand, services, high-intent terms

вќЊ **Unbounded scope:** Skill tries to do everything
в†’ вњ… Focused scope with clear boundaries

---

## Testing Your Skill

Before releasing:

1. **Run 3+ real examples** with different contexts
2. **Test edge cases:** Missing data, unusual industries, edge situations
3. **Verify guardrails:** Try to make it recommend something harmful
4. **Check output quality:** Is it actually useful and specific?
5. **Validate consistency:** Same input, same quality across runs
