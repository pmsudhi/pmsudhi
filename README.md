# Sudheesh PM

**Technocrat, 0-to-1 company builder and platform architect.**  
**I make data infrastructure smaller, faster and measurable.**

Co-founder and CTO at [<img src="icons/datahq.png" width="14" height="14" align="absmiddle" alt="" /> DataHQ](https://datahq.ai). 26 years architecting platforms, building
engineering organisations from scratch, and still writing the core engines myself. Kochi, India.

[<img src="icons/linkedin.svg" width="14" height="14" align="absmiddle" alt="" /> LinkedIn](https://www.linkedin.com/in/sudhi/) · [<img src="icons/datahq.png" width="14" height="14" align="absmiddle" alt="" /> DataHQ](https://datahq.ai) · [<img src="icons/cameleer.svg" width="14" height="14" align="absmiddle" alt="" /> Cameleer](https://cameleer.ing/) · [<img src="icons/x.svg" width="14" height="14" align="absmiddle" alt="" /> X](https://x.com/pmsudhi) · [<img src="icons/gmail.svg" width="14" height="14" align="absmiddle" alt="" /> pmsudhi@gmail.com](mailto:pmsudhi@gmail.com)

| | |
| --- | --- |
| **0-to-1 builds** | Co-founded [<img src="icons/datahq.png" width="14" height="14" align="absmiddle" alt="" /> DataHQ](https://datahq.ai); architected [<img src="icons/zilmoney.png" width="14" height="14" align="absmiddle" alt="" /> Zil Money](https://zilmoney.com/)'s cloud platform and India R&D centre; started [<img src="icons/wasp3d.png" width="14" height="14" align="absmiddle" alt="" /> Beehive](https://www.wasp3d.com/)'s SaaS unit |
| **Organisations built** | Scaled multi-team centres and EM benches from **4 to 143** ([<img src="icons/zilmoney.png" width="14" height="14" align="absmiddle" alt="" /> Zil Money](https://zilmoney.com/)) and startup to **150+ technical staff** ([<img src="icons/wasp3d.png" width="14" height="14" align="absmiddle" alt="" /> Beehive Systems](https://www.wasp3d.com/)) |
| **Enterprise and fintech** | **22+ global brands in 8 countries** ([<img src="icons/datahq.png" width="14" height="14" align="absmiddle" alt="" /> DataHQ](https://datahq.ai)); **VISA** issuance and settlement rails ([<img src="icons/ewire.jpg" width="14" height="14" align="absmiddle" alt="" /> eWire](https://www.ewiresofttech.com/)); **90% lower** cloud cost ([<img src="icons/zilmoney.png" width="14" height="14" align="absmiddle" alt="" /> Zil.US](https://zil.us/)) |
| **Real-time systems** | **Up to 500k tx/s** market data engine (**Finwiz**, CNBC); real-time 3D broadcast IP in **160+ countries** ([<img src="icons/wasp3d.png" width="14" height="14" align="absmiddle" alt="" /> **WASP3D**](https://www.wasp3d.com/), 1 of 3 globally) |
| **Open-source engines** | [<img src="icons/github.svg" width="14" height="14" align="absmiddle" alt="" /> **Cameleer**](https://github.com/pmsudhi/cameleer) (2.5 ms startup, 7 MB RAM, 41.6k MCP calls/s, 0 deps); [<img src="icons/helixdb.jpg" width="14" height="14" align="absmiddle" alt="" /> **HelixDB**](https://github.com/HelixDB/helix-db) PRs (83.7% smaller DBs, 2.5x edge writes) |

## Architecture and platform principles

Most enterprise and AI infrastructure assumes gigabytes of idle memory, seconds of warm-up or moving
operational data into an external warehouse. On-premise enterprises, payment rails, serverless
functions, edge devices and AI agents fit none of those assumptions. Across commercial platforms and
open-source engines, I design around three rules:

- **Compatible.** Implement the protocols, DSLs and standards teams already run (SQL/Arrow, JDBC,
  ODBC and ADBC, Apache Camel routes, MCP, ISO 20022, OCEL 2.x) and read existing operational systems
  in place, so adoption needs no rewrite and OEMs, partners or agents can build on top.
- **Smaller and faster.** Engineer storage layout, state and execution from first principles so
  high-volume workloads run on commodity on-premise hardware, edge nodes or a small serverless
  footprint.
- **Proven.** Every architectural choice ties to unit economics or a measured gate, names its costs
  alongside its gains, and ships with an auditable ledger or a benchmark harness in the repo.

| Layer | System | Interfaces and standards | Status |
| --- | --- | --- | --- |
| Enterprise ledger | **DataFabric** ([<img src="icons/datahq.png" width="14" height="14" align="absmiddle" alt="" /> DataHQ](https://datahq.ai)) | POS, ERP, WMS, TMS, HRMS, aggregators, banks | In production: 22+ brands, 8 countries |
| Integration and agents | [<img src="icons/cameleer.svg" width="14" height="14" align="absmiddle" alt="" /> **Cameleer**](https://github.com/pmsudhi/cameleer) | Apache Camel YAML/XML DSLs, MCP, HTTP | Public, v0.5; TEE attestation next |
| Storage | [<img src="icons/helixdb.jpg" width="14" height="14" align="absmiddle" alt="" /> **HelixDB**](https://github.com/HelixDB/helix-db) (upstream) | Existing database files open unchanged | 2 PRs merged |
| Process mining | **pm-engine** | OCEL 2.x, OCEL-Graph RFC, pm4py target | Private; phase gates measured |
| Connectivity | **karez** | PG, MySQL, MSSQL, SQLite, Arrow, JDBC/ODBC/ADBC | Private; design stage |
| Web runtime | **simoom** | HTTP/1.1, HTTP/2, HTTP/3 (std-only) | Private; powers Cameleer |
| Personal data | [<img src="icons/github.svg" width="14" height="14" align="absmiddle" alt="" /> **KnowDB**](https://github.com/pmsudhi/PKC) | Email, calendar, contacts (local-first) | Private; pre-build |

## Platforms and organisations built

### [<img src="icons/datahq.png" width="16" height="16" align="absmiddle" alt="" /> DataHQ](https://datahq.ai): Co-founder and CTO (2021 to present)

Enterprise data usually has to be copied into cloud data-warehouse software before finance or
operations can use it. I co-founded [DataHQ](https://datahq.ai) to keep that data inside the
enterprise on commodity hardware, with finance as the single operational model. **DataFabric** runs in
production across **22+ global brands in 8 countries**.

- **Ledger Lake.** An event-sourced ledger converts every POS bill, aggregator order, recipe draw,
  purchase order, stock move and payroll run into financial ledger entries in one deterministic model.
  Process discovery (procure-to-pay, order-to-cash) is read from the event stream, not drawn by hand.
- **CFO close and unit P&L.** Produces near real-time P&L at outlet, menu, category and aggregator
  granularity, automates order-to-settlement reconciliation, shortens monthly MIS close, and maps
  Annual Operating Plans (AOP) directly to departmental P&Ls.
- **Fabric, Spyke, Pilot.** Fabric builds the ledger and graph, Spyke serves live P&Ls, anomaly alerts
  and board MIS, and Pilot pairs per-outlet ML models with grounded SLM/LLM agents that simulate
  plans, answer questions in plain English and write approved plans back with a row-level audit trail.
- **Physical operations.** Deployed across multi-format F&B chains (COCO, COFO and FOFO), retail,
  manufacturing and logistics, tracking procurement and recipe inventory (`RecipeMaster`) through to
  final serving across outlets, stores, plants and depots.

### Fintech and payment rails (2021 to 2022)

- **[<img src="icons/zilmoney.png" width="14" height="14" align="absmiddle" alt="" /> Zil Money](https://zilmoney.com/) / [Zil.US](https://zil.us/): CTO, then Consultant CTO.**
  Architected the US neobanking and white-label API banking platform and its fraud-detection
  methodology. Delivered the first new product MVP in one month on shared components so subsequent
  products launched without disrupting live traffic. Moved the stack to serverless AWS compute,
  database and Redis caching, cutting cloud infrastructure cost by **90%** (100x scalability ceiling),
  and built the India R&D centre from **4 to 143 engineers**.
- **[<img src="icons/ewire.jpg" width="14" height="14" align="absmiddle" alt="" /> eWire Softtech](https://www.ewiresofttech.com/): Fractional CTO (plus CTO advisory to three firms).**
  Guided architecture, security policy and deployment enabling small and cooperative banks to connect
  to the **VISA** network: IBAN management, KYC, prepaid instruments, card issuance, real-time card
  settlement, custom ATM settlement frameworks and **ISO 20022** messaging.

### Broadcast and capital-market platforms: [<img src="icons/wasp3d.png" width="16" height="16" align="absmiddle" alt="" /> Beehive Systems](https://www.wasp3d.com/) (2000 to 2020)

Joined as an early programmer and progressed through **Lead Programmer (team of 12)**, **.NET Product
Architect** and **Head of Product Delivery and Third-Party Integration** as the company grew to
**150+ technical staff** with deployments in **160+ countries** (leading 35 developers and a 10-person
test team directly).

- **WASP3D and OEM platform.** Built core workflow and services, studio hardware integrations (PTZ and
  XYZ tracked cameras, speed guns, real-time clocks) and the external protocol, API and SDK for
  [**WASP3D**](https://www.wasp3d.com/): one of three companies worldwide to develop and commercialise
  proprietary real-time 3D broadcast graphics IP.
- **Finwiz.** Co-built a real-time multi-exchange stock-market data and analytics engine handling up to
  **500,000 transactions/s**, used on air by broadcasters including **CNBC**.
- **0-to-1 SaaS unit and live global events.** Containerised legacy products, set up a development
  centre and DevOps release pipelines, planned and launched a cloud **SaaS/PaaS business unit**
  (including an Esports vertical) that raised ARPU, and led on-air data-to-graphics engineering for
  the **2010 FIFA World Cup (South Africa)**, **2016 Rio Olympics (Brazil)** and national elections.

## How I run engineering

- **Leadership bench and org health.** Scale multi-team organisations (4 to 143; startup to 150+)
  by hiring and coaching engineering managers, growing internal leads, keeping team structures flat,
  and tracking engagement and retention alongside delivery.
- **Cross-functional alignment.** Partner directly with product, design, data science and commercial
  leads on shared roadmaps, resolving cross-team dependency conflicts and architectural blockers
  early when timelines cannot move.
- **Governance ahead of headcount.** Put hiring standards, automated build and test gates, release
  sign-offs, DevOps and security policies in place before scale introduces operational drag.
- **Reusable platform cores.** Ship the first product slice fast on clean internal protocols so
  multiple product lines share the same substrate without risking live production.
- **Unit economics and measured gates.** Trained in Economics before software (BA in Economics,
  University of Calicut, 1997; Executive Development Programme in Building CHROs, XLRI Jamshedpur;
  Certified Scrum Master). Options are weighed in explicit trade-off tables, memory, latency and
  margin sit in one specification, and every benchmark carries a reproducible harness.

## Open-source engines and benchmarks

Alongside DataHQ, I write and benchmark zero-dependency infrastructure engines to keep platform layers
small and verifiable.

### [<img src="icons/cameleer.svg" width="16" height="16" align="absmiddle" alt="" /> Cameleer](https://cameleer.ing/): Apache Camel without the JVM, and the trusted action layer for AI agents

[<img src="icons/github.svg" width="14" height="14" align="absmiddle" alt="" /> Cameleer](https://github.com/pmsudhi/cameleer) ([<img src="icons/cameleer.svg" width="14" height="14" align="absmiddle" alt="" /> site](https://cameleer.ing/), Apache-2.0) runs your
Apache Camel routes, patterns and endpoint URIs unchanged as one native Rust binary, with zero
dependencies across 230 components and 2,800+ tests. Serve the same routes as MCP tools and it becomes
the layer between an AI agent and your systems: **the model decides what, a tested route decides how,
every call is checked, run once, approved and audited, and inside a confidential VM a client can get
hardware evidence of exactly which routes and tools it is talking to.**

#### Faster and far smaller

Cameleer 0.4.0 against Apache Camel 4.23 on Java 21 and Camel compiled natively with Quarkus: the same
routes, identical cloud servers, mean of two runs.

| | Cameleer | Camel (JVM) | Camel (Quarkus native) |
| --- | ---: | ---: | ---: |
| Startup to running routes | **2.5 ms** | 1,106 ms | 30 ms |
| Peak memory, direct call | **7 MB** | 399 MB | 113 MB |
| REST API with JSON | **80.3k req/s** | 37.9k | 17.9k |
| HTTP into PostgreSQL | **11.0k req/s** | 4.8k | 3.5k |
| Kafka stream processing | **6.1k records/s** | 698 | 694 |
| Content-based router | **1.14M msg/s** | 375k | 119k |
| In-memory request-reply | **719k msg/s** | 117k | 72k |

Cameleer leads on throughput in all 11 scenarios (1.7x to 8.7x Camel on the JVM, about 440x faster
startup and about 50x less memory) and on p99 latency in 8 of 9. The ninth, HTTP into Kafka, is
slightly worse (8.6 ms against 7.8 ms) while serving 1.7x the requests. Method, raw data and every
scenario: [<img src="icons/github.svg" width="13" height="13" align="absmiddle" alt="" /> docs/BENCHMARKS.md](https://github.com/pmsudhi/cameleer/blob/main/docs/BENCHMARKS.md). Rerun
it with `scripts/cloud-bench` for about a dollar of cloud time.

#### The action layer: routes as MCP tools

A tool is a route, and `cameleer run tools.camel.yaml --mcp` serves it to Claude, IDE assistants and
agent frameworks over stdio or Streamable HTTP. The model decides what to call; the server decides
whether and how it runs. Every call is:

- **Checked** against a JSON Schema, with unknown arguments dropped.
- **Run once.** A retried call in the same conversation returns the first result, so a card is not
  refunded twice.
- **Approved** when risky, by the user in the client or by an operator outside the chat.
- **Bounded** by rate limits, circuit breakers and a timeout that cancels the route.
- **Recorded** with personal data redacted, in a hash-chained audit log.
- **Pinned.** A tool definition cannot change under a client, and a kill switch withdraws a tool.

- **Both MCP protocol versions on one endpoint:** 2026-07-28 stateless and 2025-11-25, 2025-06-18 and
  2025-03-26 with sessions, over Streamable HTTP and stdio, with API-key, JWT and OAuth token checks.
- **A gateway too:** it imports other MCP servers' tools, with protection against a tool changing under
  you, and serves them again under the same rules, so one endpoint fronts many.
- **An existing route becomes a tool by changing one line.** Next release: `--mcp-expose` serves REST
  operations as typed tools with no edits, and writes need approval by default.

Measured 2026-11-06 on three DigitalOcean 4-vCPU droplets, 64 connections, the two servers swapping
roles, raw records in the repo:

| MCP `tools/call` in a session | Cameleer | Apache Camel MCP server 4.23.0 | MCP TypeScript SDK 1.32.2 |
| --- | ---: | ---: | ---: |
| Calls per second | **41,620** | 22,458 | 1,536 |
| p99 latency | 5.9 ms | **5.2 ms** | 79 ms |
| Peak memory | **53 MB** | 317 MB | 214 MB |

Cameleer also serves 51,700 stateless calls per second (2026-07-28) in 26 MB; the other two do not
offer that mode. Camel's server has the lower p99, and every Cameleer call in the run went through the
whole checking envelope, which costs about 6 microseconds. It passes the official MCP conformance
suite: 39 of 39 for 2025-11-25 and 26 of 26 for 2025-06-18. That suite predates 2026-07-28, so that
version is covered by Cameleer's own tests.

#### The trust layer: evidence of what is running

An agent that calls a tool cannot normally tell which server, routes and tools are behind it. Inside a
confidential VM (Intel TDX, AMD SEV-SNP, or a dstack CVM such as Phala Cloud), Cameleer returns a
hardware-signed report that covers:

- the **client's own nonce**, so the evidence is fresh;
- the **server's TLS key**, so it belongs to this connection (a TLS-terminating proxy breaks the check);
- a **manifest** of the exact release, routes (SHA-256), configuration with secrets redacted, and tool
  fingerprints;
- a **hash-chained log** of every change since start-up, such as a route added or a tool withdrawn.

A client gets it over HTTP at `/q/attestation`, in the MCP handshake, or through an opt-in tool. If
attestation is on and no evidence can be produced, start-up fails, so a process cannot look attested
when it is not.

Status: on `main` and in the next release (the current release is 0.5.1). The tests use a simulated
TEE agent and it has not yet run on real TEE hardware. Cameleer does not verify Intel or AMD signature
chains itself; a client uses the platform's verifier. There is no gateway policy for remote servers,
no sealed secrets yet, and no protection against physical attacks on the host. The manifest means
"this exact release" when the image is pinned by digest. Details in
[<img src="icons/github.svg" width="13" height="13" align="absmiddle" alt="" /> docs/guides/attestation.md](https://github.com/pmsudhi/cameleer/blob/main/docs/guides/attestation.md).

### Merged upstream: [<img src="icons/helixdb.jpg" width="16" height="16" align="absmiddle" alt="" /> HelixDB](https://github.com/HelixDB/helix-db)

[<img src="icons/github.svg" width="14" height="14" align="absmiddle" alt="" /> HelixDB](https://github.com/HelixDB/helix-db) is a Rust graph and vector database with 6.3k stars.
Each PR carries a reproducible harness and states its costs next to its gains.

| PR | What changed | Result | How it was measured |
| --- | --- | --- | --- |
| [<img src="icons/github.svg" width="13" height="13" align="absmiddle" alt="" /> #1255](https://github.com/HelixDB/helix-db/pull/1255) | zstd compression of SST and WAL blocks | Graph databases **83.7% smaller**, vector databases **46.5% smaller** on disk (S3: 82.7% and 37.6%). Writes cost at most 3.7% more. A cold vector read on local disk is 19.5% slower. | Median of 6 runs on two 4-vCPU droplets |
| [<img src="icons/github.svg" width="13" height="13" align="absmiddle" alt="" /> #1220](https://github.com/HelixDB/helix-db/pull/1220) | Stop flushing deferred index state before element reads | Edge writes **2.5x faster** (2,811 to 7,098 per second). A real 21k-event log imports in 52 s instead of 124 s. | One run each, Windows, release build |

[<img src="icons/github.svg" width="13" height="13" align="absmiddle" alt="" /> #1216](https://github.com/HelixDB/helix-db/pull/1216) found why writes slowed as a label grew: every
write re-read the whole label bitmap. The maintainers shipped a generalised fix as
[<img src="icons/github.svg" width="13" height="13" align="absmiddle" alt="" /> #1239](https://github.com/HelixDB/helix-db/pull/1239).

### Also building

- **pm-engine** (private). Process mining for object-centric event logs too large for memory. It began
  on HelixDB; the measurements led to the upstream PRs above and then to a ground-up rewrite when the
  numbers said so. Native OCEL 2.x, pm4py parity as the target, and Rust, Python, TypeScript and Go
  SDKs and an MCP surface planned. I also wrote the OCEL-Graph RFC, an extension proposal to the OCEL
  standard's maintainers. Every phase ends in a measured gate.
- **karez** (private, design stage). Database connectivity for Rust: one API, native PostgreSQL,
  MySQL, SQL Server and SQLite drivers, Arrow-native results, exported as JDBC, ODBC and ADBC drivers.
  Nothing is measured yet, and the targets are labelled as targets.
- **simoom** (private). A standard-library-only HTTP/1.1, HTTP/2 and HTTP/3 engine for edge devices,
  functions and servers. It is Cameleer's HTTP engine.
- **KnowDB** (private, [<img src="icons/github.svg" width="13" height="13" align="absmiddle" alt="" /> releases](https://github.com/pmsudhi/PKC)). A local-first assistant over email,
  calendar and contacts that never sends your data anywhere you did not ask.

## Talk to me about

0-to-1 platform and product architecture, enterprise operational ledgers on hardware you own, payment
and settlement rails, scaling deep-tech R&D centres, moving Camel routes off the JVM, safe and
provable AI agent infrastructure, and advisory CTO roles. [<img src="icons/gmail.svg" width="14" height="14" align="absmiddle" alt="" /> pmsudhi@gmail.com](mailto:pmsudhi@gmail.com) or
[<img src="icons/linkedin.svg" width="14" height="14" align="absmiddle" alt="" /> LinkedIn](https://www.linkedin.com/in/sudhi/).
