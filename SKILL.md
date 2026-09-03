---
name: geo-framework
description: Apply a 5-stage GEO diagnostic framework to audit AI visibility, diagnose why a brand isn't appearing in AI answers, and build AEO/GEO strategy for clients.
instructions: When this skill is invoked, apply the five-stage GEO framework below as the primary methodology. Diagnose which stage is the bottleneck before recommending fixes. Default output format depends on the request — audit table for client reports, diagnostic summary for proposals, stakeholder narrative for decks. Always distinguish between being cited and being recommended.
triggers:
  - /geo-framework
    - geo audit
      - aeo audit
        - ai visibility audit
          - why isn't my brand in AI answers
            - GEO strategy

# GEO Framework Skill

## What This Skill Does

Applies a **Generative Engine Optimization (GEO) five-stage diagnostic framework** to audit, diagnose, or build AI visibility strategy for a brand or website. Tailored for SEO agency work — client audits, proposal decks, and stakeholder reporting.

---

## Framework Overview

GEO is a **diagnostic** framework, not a linear checklist. Each stage identifies a specific failure condition that prevents brands from appearing in AI-generated answers. Diagnose which stage is the bottleneck first, then fix it before moving to the next.

**Key distinction:** Being *cited* (AI references you as a source) is not the same as being *recommended* (AI says you're the better choice). The goal is recommendation, not just citation.

---

## The Five Stages

### Stage 1 — GET FOUND
**Diagnostic question:** "Can AI find the right source about you?"

**What it means:** AI crawlers must be able to access, render, and index your important pages. If they can't get in, nothing else matters.

**Check for:**
- HTTP 200 status on priority URLs
- JavaScript rendering (pages that require JS may not be fully crawled)
- robots.txt not blocking AI crawlers (GPTBot, Google-Extended, ClaudeBot, etc.)
- Sitemap coverage of priority pages
- Page speed and stability issues

**Metric:** % of priority URLs that are crawlable, renderable, and indexed.

**Priority order for fixes:** Owned pages first, then external sources.

---

### Stage 2 — GET UNDERSTOOD
**Diagnostic question:** "Can AI tell who you are and what you do?"

**What it means:** AI must be able to extract a clear, consistent identity from your content. If your messaging is ambiguous or inconsistent across pages, AI will form a fuzzy or wrong picture of your brand.

**Check for:**
- Consistent entity name across all pages and profiles
- Explicit relationships stated (who makes what, who serves whom, what category you belong to)
- Names, offers, audiences, and locations agree across all properties
- Schema markup (describes existing visible content — does not create new AI-specific signals)
- Clear information architecture (AI can infer what you do from page structure alone)

**Metric:** % of entity/relationship signals correctly extracted by AI.

**Common mistake:** llms.txt is voluntary and not a universal ranking control. Schema helps describe content but doesn't replace clear on-page language.

---

### Stage 3 — GET CORROBORATED
**Diagnostic question:** "Is the claim supported beyond the brand?"

**What it means:** A brand can say anything about itself. AI needs third-party validation to trust and amplify those claims. This is the most overlooked stage.

**Evidence sources (in order of AI trust weight):**
1. Customers — reviews, testimonials with firsthand experience
2. Experts — industry analysts, academics, professionals citing you
3. Journalists — earned media, press coverage, news articles
4. Creators — YouTubers, bloggers, podcasters referencing you
5. Communities — Reddit threads, forums, social discussions

**Check for:**
- Are key brand claims backed by external sources?
- Are review platforms active and recent?
- Does press coverage use the right entity name?
- Do third-party sites reference your brand in topically relevant context?

**Metric:** % of key brand claims that have external corroboration.

---

### Stage 4 — GET SELECTED
**Diagnostic question:** "Does AI include you in the answer?"

**What it means:** Even if AI understands you, it may not include you in its answers to real buyer questions. Test this directly.

**How to test:**
- Choose a small set of real buyer questions your target audience would ask
- Keep the wording fixed across tests
- Run them across ChatGPT, Perplexity, Google AI Overviews, Claude
- Check: Is the brand named? Is its role described correctly? Is it cited?

**What to optimize:**
- Answerability — does your content directly answer the question?
- Extractability — can AI lift a clear answer from your page without paraphrasing?
- Relevance — is your content topically aligned with the query?
- Citation-worthiness — is the page authoritative enough to be referenced?

**Metric:** % of tracked buyer prompts where the brand is included in the AI answer.

---

### Stage 5 — GET PREFERRED
**Diagnostic question:** "Does AI choose you over the alternatives?"

**What it means:** Inclusion is not enough. The goal is recommendation — AI should name your brand as the better choice with clear reasoning.

**What to optimize:**
- Comparative positioning: AI must be able to compare you to alternatives on specific criteria
- Evidence-backed claims: AI won't recommend without supporting evidence
- Reputation signals: Reviews, ratings, outcomes, case studies
- Unique criteria ownership: Own a specific dimension of the category

**Test:** Ask AI comparative questions ("Which is better for X: Brand A or Brand B?") and check whether your brand wins and why.

**Metric:** % of comparison-type prompts where the brand is selected and the reasoning is accurate.

---

## Prioritization Logic

Work in this sequence when fixing gaps:

1. **Owned pages** — pages you control fully (fix these first)
2. **Competitor pages** — understand what AI is citing instead of you
3. **Editorial sources** — news, reviews, publications
4. **Review platforms** — G2, Trustpilot, Google Reviews, etc.
5. **Social/video** — YouTube, LinkedIn, Instagram references
6. **Communities/forums** — Reddit, Quora, niche forums

---

## Myth Corrections (Use When Educating Clients)

| Myth | Reality |
|------|---------|
| llms.txt controls AI rankings | It's voluntary and not universally supported |
| Schema creates new AI-specific signals | Schema describes existing visible content only |
| GEO replaces SEO | GEO complements SEO; technical foundations still matter |
| Being cited = being recommended | Citation and recommendation are two different outcomes |

---

## Output Formats

### Audit Table (for client reports)
For each stage: Current status | Gap identified | Recommended action | Priority

### Diagnostic Summary (for proposals)
Identify which stage is the primary bottleneck, explain why, outline the fix, project the outcome.

### Stakeholder Narrative (for decks / senior stakeholders)
Frame each stage as a business question. Use the diagnostic questions directly as section headers.

---

## Industry-Specific Notes

Adjust corroboration sources and test queries to match the client's industry. Key adaptations by sector:

**B2B / Enterprise**
- Prioritize analyst citations (Gartner, Forrester, IDC) and LinkedIn thought leadership
- Focus Stage 4 queries on decision-maker intent ("best [category] software for enterprise")
- Stage 5 comparison queries should mirror how procurement teams evaluate vendors

**Consumer Brands**
- Review platform saturation matters most (Google Reviews, Trustpilot, Reddit)
- Creator and influencer mentions carry high corroboration weight
- Stage 4: Test product comparison and "best [category] for [use case]" queries

**Financial / Legal / Medical**
- EEAT signals are critical — regulatory body mentions and credential verification carry the highest trust weight
- AI applies extra scrutiny to YMYL claims; third-party expert validation is non-negotiable
- Stage 3 corroboration must include licensed professionals or accredited institutions

**Manufacturing / Industrial**
- Technical specification accuracy is the primary Stage 2 signal
- Trade publication coverage and partner/supplier mentions are key corroboration sources
- Stage 4: Test queries around certifications, compliance standards, and industry use cases

**Conglomerates / Holding Groups**
- AI must be able to map the group structure: each subsidiary entity needs to be clearly linked to the parent brand with consistent naming
- Stage 2: Ensure group/subsidiary relationships are explicit on all brand properties
- Stage 5: Run both parent-brand and subsidiary-brand comparison queries — gaps often appear at subsidiary level

**Education / Higher Education**
- Programme names must be exact and consistent — AI confuses similar-sounding degree titles
- Student testimonials, industry partner mentions, and news coverage are the highest-trust corroboration sources
- Stage 4: Test queries like "best [field] university in [location]" and "which university has [specific strength]"
- Stage 5: Run comparative queries between your institution and key competitors — identify which criteria each institution "owns" in AI responses
