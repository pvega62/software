# Introduction

> Portfolio of software documentation samples in Markdown and MDX, covering developer guides, hand-written and OpenAPI-based API references, and Sweepy product documentation.

## Software documentation samples

This portfolio covers developer guides, API references, and case studies across six projects. Each page has a Markdown or MDX source file in the repository so you can compare the rendered output with the source.

## Portfolio navigation

Browse the samples by deliverable type and domain:

### Developer and system guides
- [Installing and Applying a Theme to Google Chrome](/docs/google-chrome-theme-installation). A step-by-step browser customization walkthrough featuring interactive UI tabs and responsive layout.
- [Microsoft Word to GitHub Wiki Workflow with Writage](/docs/word-github-wiki-writage). A guide to writing Markdown in Word, then committing wiki revisions with GitHub Desktop.
- [Using Postman to Connect to the Stripe API](/docs/stripe-api/using-postman). A guide for authenticating and making API requests in Postman.
- [Create a Postman Mock Server](/docs/data-pipelines/creating-postman-mock-server). A practical tutorial for configuring mock servers to test webhook integrations and API schemas.
- [Route cloud app logs into a pipeline](/docs/data-pipelines/route-cloud-app-logs-guide). An operational procedure for ingesting and filtering cloud app telemetry.
- [How to Fetch Object Data](/docs/typescript-tutorial/sui-data-fetcher). A tutorial explaining RPC read queries with the Sui TypeScript SDK.
- [Using Write Operation to Send a Transaction](/docs/typescript-tutorial/write-transaction-tutorial). A developer guide for signing and broadcasting programmable transactions.

### Sweepy job search documentation
[Sweepy](https://github.com/pvega62/sweepy) queries applicant tracking systems and job boards across 79 boards in 42 countries, then ranks each posting against a resume. This open source Python project includes a 16-page documentation set. The set covers installation, profile setup, 23 job sectors, and PDF or CSV exports. It also documents a Model Context Protocol (MCP) server that runs sweeps from an AI assistant.

#### Get started
- [Meet Sweepy](/docs/sweepy/intro). Explains what a sweep does, the five pipeline stages, and how Sweepy scores a resume.
- [Installing Sweepy](/docs/sweepy/installation). Walks through Python, Git, and repository setup on Windows, macOS, and Linux.
- [Setting up Sweepy](/docs/sweepy/setup). Builds a search profile with the setup wizard or a YAML file.
- [Running your first sweep](/docs/sweepy/first-sweep). Follows a first sweep from profile creation to the progress readout.

#### Read the results
- [Understanding your results](/docs/sweepy/understanding-results). Breaks down PDF card anatomy, match percentages, posting badges, and CSV tracking columns.
- [Can you trust a Sweepy result outside the United States?](/docs/sweepy/locale-caveats). Explains the local-market settings and the coverage limits that bound a sweep abroad.
- [Resumes and match scores](/docs/category/resumes-and-match-scores). Covers resume formatting for the parser and the scoring path from resume to match percentage.
- [How Sweepy scores a resume](/docs/sweepy/guides/scoring-and-limits). Explains the vocabulary match behind each percentage and what the score can't measure.

#### Reference and integrations
- [Sweepy command and configuration reference](/docs/category/command-and-configuration-reference). Lists every command, profile setting, and supported job source.
- [Sweepy job sectors](/docs/sweepy/reference/sectors). Covers the 23 SOC-based sector files and the 190 queries and 1,005 role names they supply.
- [Sweepy MCP integration](/docs/sweepy/reference/mcp-integration). Connects the built-in MCP server to Antigravity, Claude Desktop, or VS Code.
- [Sweepy MCP tool reference](/docs/sweepy/reference/mcp-tool-reference). Documents all seventeen tools, their parameters, and their return payloads.

The [Sweepy documentation index](/docs/category/automated-job-search-with-sweepy) collects every page, including installation, the first sweep, developer notes, and the UX writing case study.

### API references
- [Stripe API](/docs/category/stripe-api). Hand-written reference for payment infrastructure with one page per endpoint. Separate sections cover concepts and quickstarts.
  - [Balance APIs](/docs/category/balance-apis)
  - [Payment Intent APIs](/docs/category/payment-intent-apis)
  - [Refund APIs](/docs/category/refund-apis)
- [Blüdhaven Pets API](/docs/platform-api/intro). Enterprise companion animal management, municipal licensing, and retail inventory, documented from an OpenAPI 3.1 contract.
  - [Interactive API reference](/docs/platform-api/reference)
  - [Domain model](/docs/platform-api/domain-model)
  - [Authentication and scopes](/docs/platform-api/authentication)
  - [Errors and problem details](/docs/platform-api/errors)
  - [Pagination](/docs/platform-api/pagination)
  - [Rate limits and backoff](/docs/platform-api/rate-limits)
  - [Versioning and change policy](/docs/platform-api/versioning)
  - [Webhooks and signatures](/docs/platform-api/webhooks)
  - [Test requests](/docs/platform-api/test-requests)
  - [Troubleshooting](/docs/platform-api/troubleshooting)
  - [Adoption holds and concurrency](/docs/platform-api/holds-and-concurrency)
  - [Fees and refunds](/docs/platform-api/fees-and-refunds)
  - [Compliance and licensing](/docs/platform-api/compliance-and-licensing)
- [Datadog Log Ingestion API](/docs/data-pipelines/api-ingest-stream). Streaming API reference for submitting batch telemetry data.
- Sui TypeScript SDK reference:
  - [`SuiClient.getObject`](/docs/typescript-tutorial/api-reference/api-get-object)
  - [`SuiClient.multiGetObjects`](/docs/typescript-tutorial/api-reference/api-get-multi-objects)
  - [`SuiClient.getOwnedObjects`](/docs/typescript-tutorial/api-reference/api-get-owned-objects)

### Architecture and conceptual documentation
- [Introduction to the Stripe API](/docs/stripe-api/intro). Conceptual overview of the payment lifecycle, keys, retries, pagination, and versioning.
- [Stripe API concepts](/docs/category/concepts). How money moves through Stripe, plus the shared behavior behind every endpoint: authentication, idempotency, errors, pagination, expansion, versioning, and test mode.
- [Stripe API quickstart](/docs/category/quickstart). End-to-end walkthroughs that accept a card payment, then fulfill the order from a verified webhook.
- [Event Streams and Observability Pipelines](/docs/data-pipelines/concept-observability-pipelines). Architectural overview of stream processing, edge routing, and data transformation.
- [Parallel observability for cloud and AI](/docs/data-pipelines/before-you-begin). Architectural guide comparing log routing models for enterprise systems.
- [The SuiClient](/docs/typescript-tutorial/sui-client-concept). Explains how distributed RPC clients route state queries.

### Commit messages and pull requests
- [Fixing protobuf round-trips of F-ordered arrays](/docs/cm-pr/numpy-f-ordered-arrays). Commit message and pull request description from a take-home writing exercise, with the supplied patch reproduced for context.
- [Making ak.mean differentiable under JAX](/docs/cm-pr/ak-mean-jax). Commit message and pull request description from a take-home writing exercise, with the supplied patch reproduced for context.

### Case studies
- [Designing Artie, an AI documentation assistant](/docs/artie-case-study). An engineering case study analyzing prompt engineering, OWASP LLM security, and RAG retrieval architecture.
- [When 92% means different things](/docs/sweepy/case-study). A UX writing case study on score labels, status lines, and prompt hints in Sweepy's terminal interface.

To inspect the raw Markdown sources for these documents, browse the **[GitHub repository](https://github.com/pvega62/software/tree/main/docs/raw-md-files)**.

## Docs-as-code workflow
- Authoring in Markdown and MDX using VS Code and Antigravity
- Prose and style guide linting with Vale
- Internationalization and translation with DeepL and Lara
- System architecture diagramming with Mermaid
- Writing product documentation for a command-line tool and its MCP server as part of each release
- Version control and collaborative code review with Git and GitHub
- API exploration and validation with Postman and Swagger/OpenAPI
- OpenAPI 3.1 contract authoring with shared schemas and Scalar rendering
- Continuous deployment with Docusaurus

## Technical stack
- **Docusaurus**. Generates static sites, navigation sidebars, and localized versions.
- **VS Code**. Provides the primary editing surface for Markdown and MDX authoring.
- **Postman**. Validates API endpoints and generates request/response examples.
- **OpenAPI 3.1 and Scalar**. Defines the Blüdhaven Pets contract and renders it as an interactive three-pane reference.
- **Vale**. Lints technical prose to enforce Google Developer Documentation guidelines.
- **Git and GitHub**. Tracks changes on branches and deploys the site.
- **Mermaid**. Renders flowcharts and data pipeline diagrams.
- **Python and MCP**. Runs the Sweepy sweep engine and the tool server that connects it to AI assistants.
- **DeepL and Lara**. Automate documentation translation into other languages.

Each page has a Markdown or MDX file in the same repository. Compare the rendered output with the text that produced it.

> Every sample follows the same path from research and drafting to testing against real output, review, and publishing.
