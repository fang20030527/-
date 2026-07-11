# Realtime Voice API Cost Calculator MVP Design

Date: 2026-07-11
Status: Approved design; implementation not started
Product: Realtime AI Voice Lab
Domain: gptlive.us
Market: United States, English
Timebox: one working day from implementation start to public deployment

## 1. Decision summary

Realtime AI Voice Lab replaces the earlier consumer voice-companion direction.
The first release is not a content directory or a full Voice Agent platform. It
is one public, indexable calculator page that estimates audio API costs for
three realtime voice SKUs:

- OpenAI gpt-realtime-2.1
- OpenAI gpt-realtime-2.1-mini
- Google gemini-3.1-flash-live-preview

The primary SEO entry intent is “OpenAI Realtime API Pricing Calculator.”
The broader “Voice AI cost calculator” intent is secondary because its current
results generally promise STT, LLM, TTS, orchestration, and telephony costs that
this MVP intentionally excludes.

The MVP validates one proposition:

> Developers arriving from organic search will use an auditable calculator to
> compare public audio API costs for a real workload.

It does not validate affiliate revenue, a complete model-selection platform, or
full production total cost of ownership.

## 2. Evidence status

Measured on 2026-07-10:

- US Google Autocomplete contains exact OpenAI Realtime pricing, calculator,
  cost-per-minute, and Gemini Live pricing language.
- Visible search results for broad Voice AI cost queries contain mature
  full-stack calculators.
- Narrow OpenAI Realtime and Gemini Live pricing results contain official
  pricing pages, articles, and generic token calculators; the sampled results
  did not reveal a directly equivalent cross-provider native speech-to-speech
  calculator with editable audio workload and public context-cost formulas.

Not measured:

- US monthly keyword volume
- keyword difficulty
- domain authority
- conversion benchmarks

No Keyword Planner, Ahrefs, Semrush, or DataForSEO source is available.
Therefore this design has a conditional GO for an SEO smoke test. It must not be
described as proven search demand.

The detailed evidence is recorded in:

    memory/research/keyword-research/2026-07-10-realtime-voice-api-cost.md

## 3. Target user and job

The target user is an English-speaking developer in the United States who is
building a native realtime speech-to-speech experience for a browser or mobile
application.

The calculator helps that user answer:

- What is the estimated monthly audio API cost for this workload?
- How much comes from user audio, assistant audio, and repeated conversation
  context?
- How do the public list prices of the selected OpenAI and Google SKUs compare?
- Which obvious API constraints might make a result inapplicable?

The calculator does not claim to choose the best model.

## 4. Day-one scope

### Included

- One English, indexable page at the root URL
- Four editable workload inputs
- Three SKU results
- OpenAI cached-prefix lower bound and uncached upper bound
- Gemini input/output minute-price estimate
- Per-SKU cost breakdowns
- Public formulas and assumptions
- Official source links and Last verified dates
- Five compatibility facts per SKU:
  - accurate API/SKU name
  - browser or application connection method
  - function/tool-calling support
  - documented session limitation
  - official source and verification date
- Independent, unofficial disclosure above the fold
- Search Console, Umami Cloud, robots.txt, sitemap, canonical metadata, and
  WebApplication structured data

### Excluded

- latency claims, benchmarks, or rankings
- a “best model” or overall recommendation
- PSTN, SIP, telephone numbers, transfers, or telephony fees
- modular STT + LLM + TTS pipelines
- text tokens, system prompts, transcription, tool calls, caching storage,
  retries, network, hosting, observability, and other infrastructure costs
- taxes, credits, free tiers, promotions, negotiated pricing, and committed-use
  discounts
- login, accounts, saved scenarios, email capture, and payment
- affiliate links and display advertising
- model profile pages, comparison pages, guides, news, and directories
- runtime calls to vendor APIs
- a database, CMS, backend calculation endpoint, or administration UI
- Hermes automation in the day-one release

## 5. User journey

    Organic search
      -> root calculator page
      -> server-rendered default inputs and results
      -> visitor changes at least one input
      -> browser recalculates all three SKUs
      -> visitor opens a breakdown or official source
      -> optional visit to official vendor documentation

A valid calculation is recorded only when all of these occur during one page
visit:

1. at least one default input is changed;
2. the three-SKU result is generated successfully;
3. at least one cost breakdown or official source is opened.

The valid_calculation event fires at most once per page visit.

## 6. Inputs and defaults

| Input | Default | Validation |
| --- | ---: | --- |
| Monthly sessions | 1,000 | integer from 1 to 10,000,000 |
| User speech minutes per session | 3 | decimal from 0 to 240 |
| Assistant speech minutes per session | 2 | decimal from 0 to 240 |
| Assistant response turns per session | 10 | integer from 1 to 500 |

User and assistant speech minutes cannot both be zero.

A turn means one user input that triggers one assistant response. Speech
minutes mean actual spoken audio, not wall-clock connection time. Silence is
not estimated.

The standardized workload assumes that user and assistant audio are evenly
distributed across the response turns. This is a visible assumption, not an
industry-average claim.

If a workload exceeds a documented per-session limitation for a SKU, the
calculator still estimates aggregate audio cost but shows:

> This workload may require session continuation or reconnection.

## 7. Pricing source and current rates

The production data file contains rates, units, official sources, and
verification dates. Rates must be reverified immediately before launch.

Rates verified on 2026-07-10:

| SKU | Audio input | Cached audio input | Audio output |
| --- | ---: | ---: | ---: |
| gpt-realtime-2.1 | $32.00 / 1M tokens | $0.40 / 1M tokens | $64.00 / 1M tokens |
| gpt-realtime-2.1-mini | $10.00 / 1M tokens | $0.30 / 1M tokens | $20.00 / 1M tokens |
| gemini-3.1-flash-live-preview | $0.005 / minute | not used | $0.018 / minute |

Official sources:

- https://developers.openai.com/api/docs/pricing
- https://developers.openai.com/api/docs/guides/realtime-costs
- https://developers.openai.com/api/docs/guides/realtime-webrtc
- https://ai.google.dev/gemini-api/docs/pricing
- https://ai.google.dev/gemini-api/docs/live-api
- https://ai.google.dev/gemini-api/docs/live-api/tools

No third provider is included. AWS Nova 2 Sonic lacks a verified official
speech-token-to-duration mapping in the reviewed material. Providers that bill
connection or session minutes are not directly comparable with user and
assistant active-speech minutes.

## 8. Cost formulas

Let:

- N = monthly sessions
- U = user speech minutes per session
- A = assistant speech minutes per session
- T = assistant response turns per session

### OpenAI audio-token conversion

OpenAI documents:

    user audio: 1 token per 100 ms = 600 tokens per minute
    assistant audio: 1 token per 50 ms = 1,200 tokens per minute

Therefore:

    userTokens = U * 600
    assistantTokens = A * 1,200

With speech distributed evenly across turns:

    previousContextTokens
      = (userTokens + assistantTokens) * (T - 1) / 2

    allUncachedInputTokens
      = userTokens * (T + 1) / 2
      + assistantTokens * (T - 1) / 2

The lower bound assumes every previous conversation prefix is billed at the
cached-audio-input rate while newly added user audio is billed at the standard
input rate:

    lowerBound
      = N * (
          userTokens * inputPrice
          + previousContextTokens * cachedInputPrice
          + assistantTokens * outputPrice
        ) / 1,000,000

The upper bound assumes the full audio context is billed at the standard input
rate on every response:

    upperBound
      = N * (
          allUncachedInputTokens * inputPrice
          + assistantTokens * outputPrice
        ) / 1,000,000

These bounds represent full cached-prefix and fully uncached audio-input
assumptions. They are not guaranteed best- and worst-case invoices. Small
special-token variations and every excluded cost remain outside the estimate.

### Gemini minute-price formula

    monthlyCost
      = N * (
          U * audioInputPricePerMinute
          + A * audioOutputPricePerMinute
        )

The turn count does not alter the current Gemini formula.

### Approved default fixtures

For N = 1,000, U = 3, A = 2, and T = 10:

| SKU | Expected result |
| --- | ---: |
| gpt-realtime-2.1 | $218.76–$816.00 per month |
| gpt-realtime-2.1-mini | $71.67–$255.00 per month |
| gemini-3.1-flash-live-preview | $51.00 per month |

Calculations retain full precision internally and round only for display.
Results are ordered by lower-bound monthly estimate; Gemini’s point estimate
serves as both lower and upper bound. No result receives a Best or Recommended
label.

## 9. Architecture

The application uses the latest patched stable Next.js 16 App Router release,
React 19.2.4 or later, TypeScript, and pnpm. It deploys to Vercel Hobby.

The page is statically generated at build time. There are no Route Handlers,
Server Actions, runtime price fetches, service SDKs, or environment-dependent
data clients in the day-one application.

### Components

1. Static page shell
   - Server Component
   - reads and validates versioned pricing data at build time
   - computes default results
   - emits visible content, metadata, canonical, sitemap, robots, and
     WebApplication JSON-LD

2. Calculator client island
   - contains the four controlled inputs and interaction state
   - receives validated pricing data and default results as serializable props
   - recalculates locally
   - keeps the client boundary as low as possible in the component tree

3. Versioned pricing data
   - one JSON document
   - contains schema version, SKU, pricing strategy, rates, units, sources,
     verifiedAt, and compatibility facts
   - contains no executable formulas

4. Pure calculation modules
   - one explicit OpenAI contextual-audio strategy
   - one explicit Gemini per-audio-minute strategy
   - shared validated input and normalized result types
   - no speculative universal provider rule engine

5. Analytics adapter
   - isolates Umami integration
   - emits event names only
   - becomes a no-op if analytics is unavailable

### Data flow

    Versioned pricing JSON
      -> build-time schema validation
      -> pure default calculations
      -> static HTML and serialized calculator props
      -> Vercel static deployment

    Visitor input
      -> client-side input validation
      -> same pure calculation functions
      -> three updated results
      -> optional anonymous event

This Server Component plus narrow Client Component boundary preserves
indexable default content while shipping client JavaScript only for the
calculator interaction.

## 10. Pricing-data validation

Build-time validation must enforce:

- unique, allowlisted SKU IDs
- finite positive prices
- cached input price not greater than standard input price
- an explicit known pricing strategy and unit
- valid HTTPS official sources on allowlisted OpenAI or Google hosts
- a valid verifiedAt date that is not in the future
- all required compatibility facts

Unknown SKUs, units, pricing strategies, or structural changes fail the build.
A failure prevents a new Vercel deployment and leaves the last successful
deployment live.

Data older than 14 days does not take the site offline. It:

- produces a build warning;
- displays Pricing may be outdated on the page;
- remains visible with its exact Last verified date.

Partial publication is forbidden. If any one SKU fails validation, the entire
new deployment fails.

## 11. Page and SEO structure

Metadata:

- title: OpenAI Realtime API Pricing Calculator
- H1: Realtime Voice API Cost Calculator
- language: en-US
- canonical: https://gptlive.us/
- target visible English copy: 800 to 1,200 useful words

Page order:

1. Realtime AI Voice Lab brand
2. above-fold independent, unofficial disclosure
3. H1, scope statement, and Last verified
4. four calculator inputs
5. three results with expandable breakdowns
6. How the calculation works
7. What is not included
8. compatibility facts
9. four visible question-and-answer sections
10. official sources, non-affiliation statement, and trademark notice

The above-fold disclosure is:

> Independent, unofficial calculator. Not affiliated with OpenAI or Google.

The visible questions are:

- How much does the OpenAI Realtime API cost per minute?
- Why does OpenAI show a cost range?
- How is Gemini Live pricing calculated?
- Does this include telephony, STT, TTS, or infrastructure?

Technical SEO:

- exactly one indexable URL
- root canonical for all visits
- no parameter-generated indexable variants
- server-rendered default results, formulas, exclusions, and sources
- robots.txt and a one-URL sitemap
- WebApplication JSON-LD without ratings, reviews, or fabricated offers
- no FAQ rich-result promise
- no year-based URLs

## 12. Analytics

Vercel Hobby Web Analytics cannot provide the required custom events, so the
MVP uses Umami Cloud.

Allowed events:

- calculator_input_changed
- breakdown_opened
- official_source_opened
- valid_calculation

The analytics adapter must not send:

- input values
- calculated prices
- session counts or turns
- custom IP or identity fields
- free text

Analytics blocking or failure never blocks calculation or page rendering.

Search Console query data remains aggregate. The project must not pretend that
an individual visitor’s search query can be joined to their calculator events.

## 13. Error handling

Invalid input:

- shows a field-specific accessible message;
- does not update results;
- does not emit valid_calculation.

Calculation returning NaN, Infinity, or a negative number:

- suppresses the affected result;
- displays Unable to calculate;
- records only a non-sensitive application error.

JavaScript unavailable:

- default results, formulas, exclusions, and sources remain readable;
- the input area explains that JavaScript is required for recalculation.

Umami unavailable:

- the analytics adapter becomes a no-op;
- the calculator continues normally.

Official source unavailable during manual verification:

- the existing price remains;
- the page can become visibly stale;
- zero, null, or an inferred price is never substituted.

## 14. Price maintenance

Before Hermes exists:

- reverify all prices immediately before launch;
- manually verify every official source once per week;
- update the JSON through a reviewed Git commit;
- display Last verified and the 14-day stale warning.

Hermes is a separate post-launch task. Its approved future behavior is:

- check official allowlisted sources daily;
- require two independent consistent reads;
- modify only numeric price fields and verifiedAt;
- reject a single price change greater than 25%;
- never modify SKU, unit, source, schema, or formula;
- commit versioned JSON to Git;
- rely on the full build and test gate before Vercel publication;
- retain the previous Git version for rollback;
- fail closed and alert when any guard fails.

Hermes is not currently configured to run on a schedule or write to Git and
must not delay day-one publication.

## 15. Testing

### Formula unit tests

- default inputs equal the three approved fixtures
- T = 1 produces identical OpenAI lower and upper bounds
- zero user audio and zero assistant audio work independently
- lower bound never exceeds upper bound
- calculations retain precision until display formatting
- invalid and extreme boundary inputs never produce invalid numeric results

### Data tests

- exactly three approved SKUs exist and are unique
- current data passes the schema
- unknown units, nonofficial hosts, future dates, negative prices, and invalid
  cached prices fail
- data older than 14 days produces stale state
- current data reproduces default fixture results

### Page acceptance

- default results and sources are present in HTML without JavaScript
- every input has a programmatic label and associated error text
- the full flow works by keyboard
- mobile layouts have no horizontal overflow
- result changes use a non-disruptive accessible status announcement
- error, stale, and cost states do not rely only on color

### SEO and quality acceptance

- HTML contains title, H1, canonical, default results, formulas, and sources
- robots.txt, sitemap, and valid WebApplication JSON-LD are reachable
- only the root page is indexable
- Lighthouse targets:
  - SEO: 100
  - Performance: at least 90
  - Accessibility: at least 95

### Analytics acceptance

- valid_calculation fires once at most per page visit
- the event does not fire before the complete behavior chain
- event payloads contain no workload values, prices, or identifiers
- blocking analytics does not affect the calculator

Required local checks:

    pnpm lint
    pnpm typecheck
    pnpm test
    pnpm build

After deployment, verify HTTPS, canonical, mobile layout, source links, and
Umami events on the production domain before submitting the sitemap and
requesting root-page indexing in Search Console.

## 16. SEO decision gates

These thresholds are pre-registered management rules, not industry benchmarks.

### Month 2

- root page indexed with the correct canonical
- at least 20 US non-brand relevant impressions in the latest 28 days
- impressions span at least five relevant queries

If indexing fails, repair technical indexing. If the indexed page has zero
relevant impressions, stop treating the isolated single-page SEO route as
promising.

### Month 3

- at least 100 relevant impressions in the latest 28 days
- at least one relevant query in the top 30
- at least five organic valid calculations cumulatively

If relevant impressions exist but ranking stalls, add two to four supporting
pages selected from actual Search Console queries. Do not batch-publish pages
before this trigger.

### Month 6

- at least 200 de-botted organic sessions cumulatively
- valid-calculation rate at least 15%, approximately 30 valid calculations

Interpretation:

- below 5%: tool-value failure
- 5% to below 15%: gray zone
- at least 15%: initial tool-value pass
- fewer than 200 sessions: SEO acquisition remains unvalidated; do not label
  the calculator itself a failure, but stop the isolated single-page approach

## 17. Rejected alternatives

### OpenAI-only calculator

Rejected because adding Gemini with an official per-minute formula has low
implementation cost and preserves the cross-provider differentiation.

### Six providers and multiple model pages

Rejected because pricing mechanisms are not uniformly comparable and the
content fan-out creates maintenance work before tool demand is proven.

### Full Voice Agent TCO

Rejected because telephony, orchestration, STT/TTS pipelines, infrastructure,
and application-specific usage would require a different input model and a
larger product.

### Runtime price scraping

Rejected because source availability and parsing errors would affect every
visitor and remove build-time auditability.

### Backend, database, and administration UI

Rejected because static versioned data and pure local calculation satisfy the
day-one goal.

### Immediate affiliate monetization

Rejected because it would contaminate the tool-value experiment and create
trust concerns around result ordering.

## 18. Implementation preflight

Implementation may start only after confirming:

- control of gptlive.us DNS
- access to a Git remote and Vercel Hobby project
- access to an Umami Cloud site
- access to Google Search Console for gptlive.us
- current official prices and model availability
- current official browser connection, tool-calling, and session-limit facts

If domain, deployment, analytics, or Search Console access is unavailable, the
application can still be built and tested locally, but the public SEO smoke
test is not considered launched.
