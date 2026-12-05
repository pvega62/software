---
id: api-documentation-strategy
title: 'API documentation strategy'
sidebar_label: 'API Documentation Strategy'
sidebar_position: 6
slug: api-documentation-strategy
description: 'The reasoning behind the Stripe and Blüdhaven Pets API documentation sets, including rendering choices, domain modeling, style enforcement, and the verification workflow.'
draft: true
---

This page records the decisions behind the two API documentation sets on this site. It covers what each set proves, why they use different rendering approaches, and how the writing gets checked before publication.

## Starting condition

Both API sections began as endpoint references. Each page had a method badge, a cURL sample, a parameter table, and a response body. Every page described what an endpoint accepts and stopped there, so a reader had to guess when to choose one endpoint over another and what happens at a rate limit.

Diátaxis explains the gap. Reference documentation answers "what does this do." Tutorials answer "how do I finish a task." Explanation answers "why does it work this way." The site had only the first mode, repeated twenty-nine times.

That repetition hid a second problem. A sample API has no rules, so a writer has nothing to explain. The original contract accepted a name and a status on `POST /pet`. One true sentence covers it. Depth has to come from the subject, not from more prose about the same three fields.

## Deliberate rendering split

The site now documents Stripe in hand-written Docusaurus pages and Blüdhaven Pets through a published OpenAPI 3.1 contract. The split is deliberate, and it demonstrates two competencies that API teams hire for.

| Dimension | Stripe section | Blüdhaven Pets section |
|---|---|---|
| Source of truth | Markdown pages | OpenAPI 3.1 YAML |
| Rendering | Docusaurus theme | Scalar three-pane client |
| Strength shown | Narrative structure, conceptual scaffolding | Contract authoring, schema reuse, generative reference |
| Update cost | One page edit per change | One specification edit, every pane follows |

Writing the Stripe pages by hand lets me place a concept exactly where a reader needs it. A `PaymentIntent` page can interrupt the parameter table with a note about `client_secret` handling, because mishandling that value causes failed charges.

Writing the Blüdhaven contract as YAML proves a different skill. The contract's sixteen paths and twenty-one schemas draw shared components from `$ref`. Change the `Animal` schema and every operation, example, and generated code sample updates together. That's the argument for specification-first authoring, and the contract makes it visible.

## Rendering comparison

Each renderer of an OpenAPI document solves a different problem.

| Option | How it works | Why it lost or won |
|---|---|---|
| `docusaurus-plugin-openapi-docs` | Generates one MDX page per operation into the docs tree | Puts every operation in the sidebar. Ties the build to a Docusaurus major version and produces generic pages until hand-tuned. |
| Scalar | One React component on one route | Chosen. Modern three-pane reference, generated snippets, dark theme that matches the site, zero per-endpoint maintenance. |
| Redoc | Static bundle in an `iframe` | Readable layout, but the `iframe` stops the reader moving between routes and mobile scrolling degrades. Rejected. |

Scalar won because the reference and the guides do different jobs. The contract answers "what fields exist." The hand-written guides answer "why did my hold expire" and "who pays the license fee." Keeping the reference on one route keeps navigation honest. There's one place to look up a field, and a separate page for each workflow.

The site loads Scalar from a CDN through a React page at `/scalar-view` rather than a plugin. That choice avoids a dependency pinned to the Docusaurus version. The cost is a client-rendered page without static HTML. A crawler indexes less of the reference than generated pages would allow.

The order of the servers and the **Open API Client** button shape what a reader sees first. The contract lists the sandbox gateway ahead of the browser demo. Generated snippets then point at a host that answers over HTTP. The **Open API Client** button appears on every origin and hands the document address to client.scalar.com, which fetches the file itself. A private preview address fails that fetch. Test the import on the deployed site. The first version of the button failed for a duller reason: the contract file was still local, and the app imported a 404 page.

## Domain selection

Blüdhaven Pets exists because a realistic domain forces documentation that a sample can't.

| Sample constraint | Blüdhaven Pets constraint | Documentation it forces |
|---|---|---|
| A `status` enum | `INTAKE` → `VET_CLEARANCE` → `AVAILABLE` → `RESERVED_HOLD` → `ADOPTED`, with a quarantine branch | A state machine with legal and illegal transitions |
| No concurrency | Adopters can't reserve the same animal, and a hold expires after 30 minutes | Optimistic locking, `409 Conflict`, recovery flow |
| No money | Placement fee, non-refundable deposit, municipal license, supplies | A refund matrix measured from `submitted_at` |
| No jurisdiction | ISO 11784 microchip rules and municipal rabies observation | Compliance rules an integrator must encode |
| No time | A 48-hour full-refund window, then 50 percent | Time-bounded behavior that needs a schedule table |

Every row on the right produced a page. None of them came from adding words to a field description.

I wrote the domain model, the state machine, and the fee schedule before the specification, and the order shows in the result. Documentation-driven design means the contract describes a system someone reasoned about, which reads differently from prose wrapped around an existing sample.

## Voice and style system

Vale enforces the project style on every page. The configuration loads fifteen styles, covering Microsoft, Google, proselint, write-good, alex, Joblint, Std, Voices, Direct, the four Diátaxis styles, `ai-tells`, and A11y.

| Rule | Threshold | Reason |
|---|---|---|
| Active voice | 90 percent or more of sentences | Passive voice hides who performs an action |
| Sentence length | 25 words or fewer | Long sentences hide the main clause |
| Contractions | Required | Expanded forms read as formal distance |
| Banned vocabulary | Fixed list | Empty adjectives that assert value without evidence |
| Punctuation | Em-dashes and semicolons excluded | Both encourage two ideas in one sentence |
| Colon usage | Lowercase after a colon in list items | Sentence case in a fragment reads as a label |

The `ai-tells` rules go further than a word list. They flag sentence patterns that make prose feel machine-generated, including the tricolon and the count-then-list opener. The report suggests a plainer replacement for each flag.

Endpoint reference pages use a scoped override that disables Diátaxis genre rules. A reference page should list parameters, and the genre rule that pushes toward narrative conflicts with that job. The same block turns off the `ai-tells` figurative rules, because the vocabulary a contract defines reads as figurative to a prose linter. This page needs the same override for a different reason: the Diátaxis styles read a decision record as a tutorial it isn't.

## Verification workflow

Documentation rots when nobody checks it. Commands cover the repeatable checks, and the link audit needs a person.

1. **Vale** lints prose against the fifteen-style system. The target is zero findings at error severity. Both API reference sets and this page pass at that level. Each set needed a scoped override before that held, because the `ai-tells` figurative rules and the four Diátaxis styles read API vocabulary and reference structure as defects. Readability sits at warning level, where `Direct.Ease` reports a Flesch score per paragraph instead of failing the build. This page draws eight such warnings, because dense strategy prose scores low on Flesch.
2. **`check_contract.py`** walks the YAML with no network access. It resolves every `$ref` target. A duplicate `operationId` fails the check, and so does a missing summary. The script also rejects undeclared tags, unknown security schemes, and sample vocabulary. Run it from `docusaurus/` with `python sandbox-worker/scripts/check_contract.py`.
3. **The Worker test suite** sends 118 assertions through the real `fetch` handler. Routing, OAuth 2.0, scope ceilings, signed uploads, and webhook HMAC coverage all hit the same code that deploys.
4. **The generated table** rebuilds on a `pretest` hook, which runs before every test and every deploy. A table that drifts from the contract fails the run before it reaches production.
5. **The link audit** needs a person. Every slug and relative path gets read after a rename, including the six locale trees. Deleting a page means updating its inbound links in the same change.

Page builds run after a writing session rather than during it. That keeps the feedback loop on prose instead of toolchain noise.

## Verification standard

The site's strongest page came from close reproduction of a vendor page. Matching the vendor page sets a floor. It doesn't show that the writing deserves a call. New pages get judged against a harder question: can an integrator finish the task without filing a support ticket?

A page goes back for revision when it:

- Explains an endpoint without saying when to choose it over a sibling.
- Shows a successful request and no failure path.
- States a limit without saying what happens at that limit.
- Leaves the order of operations for the reader to infer.
- Repeats a schema instead of explaining the consequence.

## Localization plan

Spanish covers eleven Stripe pages, including every endpoint group in the Stripe set. Translation follows the English text and never leads it. That order keeps the glossary consistent.

The concept and quickstart pages remain English, and they come next.

The guardrail protocol defines a fixed glossary for terms that remain untranslated: `PaymentIntent`, idempotency key, webhook, decline code, test mode, balance transaction, payout, and `expand[]`. A translated technical term breaks the reader's ability to search vendor documentation.

The Blüdhaven guides start in English. The locale trees contain no stale copies of the old sample documentation. A reader gets the accurate English page instead of a translation describing a product that no longer exists.

## Revisions and tradeoffs

What I'd change with more time:

- **Add a generated-client example.** The contract supports codegen, and one real generated SDK would prove the schema bounds are tight.
- **Automate the contract diff.** The suite proves the contract behaves today. A generated diff between contract versions would show an integrator exactly what moved.
- **Translate the Blüdhaven guides.** Spanish coverage for the adoption domain would show that the glossary works in a second language.

Known costs:

- The Scalar reference renders client-side, which weakens search indexing for the contract.
- Hand-written Stripe pages require a manual edit per change, where a contract would propagate automatically.
- The 25-word limit occasionally splits a cause from its effect, which costs clarity in exchange for scanability.

## Related reading

- [Stripe API introduction](/docs/stripe-api/intro) - conceptual layer for the fintech set.
- [Stripe API concepts](/docs/category/concepts) - the shared behavior behind each endpoint.
- [Blüdhaven Pets introduction](/docs/platform-api/intro) - the entry point for the contract-based set.
- [Blüdhaven domain model](/docs/platform-api/domain-model) - the entity and state model the contract encodes.
- [Blüdhaven error catalog](/docs/platform-api/errors) - one RFC 9457 shape across nine error types.
- [Blüdhaven troubleshooting](/docs/platform-api/troubleshooting) - symptom, status, cause, and fix.
- [Designing Artie](/docs/artie-case-study) - the same decision-record approach applied to an AI assistant.
