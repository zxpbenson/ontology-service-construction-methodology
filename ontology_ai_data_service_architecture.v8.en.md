# Enterprise Ontology Service Architecture Guide: From Business Semantics to Executable Contracts

> Revision: v8 (English Review Edition) · Reference Verification Date: 2026-12-12\
> Document Type: Conceptual guide, architecture design, and implementation baseline for project initiation and design reviews.\
> Target Audience: Domain owners, architects, data platform, business service, rule engine, and AI agent engineering teams.\
> Reading Guide: Chapters 1–4 establish concepts and trade-offs; Chapters 5–13 cover engineering design; Chapters 14–18 guide implementation, validation, and review. v6 added multi-store/multi-representation support; v7 explained how to reuse mature search, streaming, batch, and lakehouse platforms; v8 incorporates Palantir Foundry/AIP ontology engineering practices (Semantic + Kinetic duality, Interfaces, Derived Properties, OSDK, Object Data Funnel, and OAG/Evals) and aligns with 2026 industry standards (Open Semantic Interchange \[OSI\], MCP).\
> Version & Language: Filename `ontology_ai_data_service_architecture.v8.en-US.md`; translated from `ontology_ai_data_service_architecture.v8.zh-CN.md`.\
> Citation Note: "Reference S1" etc. refer to source IDs in Chapter 19 (`S` stands for Source, not Section).

## Table of Contents

* 1. Objectives and Revision Scope (1.1–1.6)

* 2. What an Ontology Actually Is: Concepts, Models, and Service Boundaries (2.1–2.4)

* 3. Public Practices: What to Adopt and What Not to Extrapolate (3.1–3.7)

* 4. Choosing an Architecture Form: Semantic Control Plane, Analytical Semantic Layer, and Operational Ontology (4.1–4.5)

* 5. Domain Modeling: Objects, Properties, Interfaces, Relations, Events, Metrics, and Rules (5.1–5.11)

* 6. Object Identity: Cross-System Mapping, Disambiguation, Merge, and Split (6.1–6.4)

* 7. Time and Facts: Current State, Historical State, and Knowledge Evidence (7.1–7.7)

* 8. Heterogeneous Data Assets, Representations, and Mapping: Describing, Selecting, and Using Multi-Source Data (8.1–8.25)

* 9. Reference Architecture and Minimal Engineering Implementation (9.1–9.10)

* 10. Semantic Planning and Compilation: From Task Intent to Execution Plan (10.1–10.15)

* 11. Runtime Interfaces and Agent Integration (11.1–11.7)

* 12. Action Execution: Transactions, Idempotency, Authorization, Staged Edits, and Approval (12.1–12.6)

* 13. Security, Trustworthy Results, and Operational Guarantees (13.1–13.12)

* 14. Versioning, Release, and Continuous Evolution (14.1–14.8)

* 15. End-to-End Case Study: Security Analytics and Incident Investigation (15.1–15.9)

* 16. Phased Implementation Roadmap and Team Responsibilities (16.1–16.8)

* 17. Testing, Evaluation, and Acceptance Criteria (17.1–17.8)

* 18. Key Architectural Decisions and Implementation Review Checklists (18.1–18.5)

* 19. References and Evidence Mapping

* 20. Glossary

---

## 1. Objectives and Revision Scope

### 1.1 What Should Be Delivered

The goal of building an ontology service is to enable business applications and AI agents to discover data, understand relationships, select capabilities, and obtain explainable execution results using stable, governed business concepts.

Deliverables cannot stop at a conceptual diagram or a collection of Entity JSON files. A minimal viable closed loop should include:

1. A versioned domain model with clear ownership;
2. Validated definitions of object identity, interface abstractions, relationships, time semantics, and metrics;
3. Executable data mappings and capability bindings;
4. A deterministic validation and compilation pipeline capable of rejecting invalid plans;
5. Enforcement of permissions and action controls at the execution boundary;
6. A suite of benchmark questions, canonical plans, and expected results (including automated evaluation suites);
7. A releasable, rollback-capable, and auditable change pipeline.

For example, "query alerts associated with a device over the past hour" requires defining how the device is identified, at what point in time the association is valid, how alerts are defined, which time basis the query uses, which results are visible to the caller, and what an empty result actually means.

### 1.2 Conceptual Corrections Completed in v5

The core principles remain unchanged: decouple business semantics from physical storage, establish explicit mappings and capability contracts, introduce graph databases only when justified, support progressive discovery, govern versions, and drive evolution through both external changes and runtime feedback.

Key corrections carried forward:

| Original Framing or Gap | Revised Treatment |
| --- | --- |
| An ontology service must be a "thin semantic control plane" | Positioned as the default starting point when data and business services already exist; operational ontologies and object services are valid where justified |
| Class, property, relation, and instance suffice for engineering | Extended with object identity, interface polymorphism, events, time, metrics, rule references, actions, and release contracts |
| Knowledge Graph equals Ontology plus instances | Treated as a common pattern; knowledge graphs may lack a formal ontology, so the two are not strict set equivalents |
| Multiple customer IDs can be unified directly | Requires verifying identifier scope, subject semantics, and identity mappings; merging solely by name or format is prohibited |
| Semantic relationships translate directly into joins | Distinguishes business relations, executable paths, and aggregation safety; adds grain and fan-out validation |
| Resolving specific customers by name | Separates "concept resolution" from "object search"; concrete instances are retrieved and disambiguated via data capabilities |
| Permissions and constraints are enforced by semantic validation alone | Adds execution-time re-authorization, data completeness checks, and atomic preconditions inside business services |
| Empty query results serve as negative proof | Distinguishes complete results, partial results, missing data, and undecidable states |

### 1.3 Facts, Recommendations, and Items to Verify

This guide uses three distinct categories of statements:

* **Public Practice**: Backed by primary sources in Chapter 19, describing what a specific product or standard does.
* **Design Recommendation**: Reference architecture proposed by synthesizing those practices; not a universal vendor standard or the sole industry solution.
* **Example / Target Metric**: Custom DSLs, APIs, capacity figures, and acceptance thresholds intended for design discussion and requiring local validation.

This document is neither a full clone of any vendor product nor a guarantee that an ontology automatically solves data quality, entity resolution, or natural language understanding. Its value lies in making these problems explicit, measurable, and governable.

### 1.4 v6 Scope: Multi-Store Environments and Multiple Data Representations

v6 brought Redis, MySQL, Elasticsearch (ES), ClickHouse, MongoDB, TiDB, Doris, HBase, Cassandra, and HDFS into scope without splitting the business ontology into ten store-specific ontologies. Centered on multiple **Representations** of the same business fact, it introduced:

* Six linked metadata objects: Business Concept, Logical Dataset, Representation, Physical Asset, Mapping, and Capability.
* Registration units, access paths, and semantic boundaries for each data store.
* Descriptions for replicas, search projections, wide tables, current state, history, aggregates, sketches, and archives.
* Equivalence, derivation, and coverage relationships across representations, plus selection, stitching, and enrichment rules.
* Aggregation derivability, exact vs. approximate semantics, hot/cold overlap, data gaps, and update/delete propagation.
* Plan routing based on answerability and real coverage, alongside onboarding steps and specialized acceptance criteria.

The implementation order is to model the detail, replica, and aggregate representations of one real dataset first and verify the query closed loop—not to connect all database drivers upfront.

### 1.5 v7 Scope: Reusing PB-Scale Search, Streaming Rules, T+1 Warehouses, and Lakehouses

Where v6 answered "how to describe and use data stored in multiple forms across systems," v7 addressed "how to discover, select, coordinate, and explain results across mature processing and query platforms."

v7 introduced capability-plane separation, computation and data-product metamodels, business readiness and result maturity, lakehouse table-version contracts, synchronous/asynchronous/subscription execution modes, controlled historical reanalysis, stream-batch comparison, and platform-level acceptance criteria.

### 1.6 v8 Scope: Incorporating Palantir Ontology Engineering and 2026 Industry Standards

v8 incorporates industry consensus as of late 2026, with a dedicated focus on **Palantir Foundry / AIP ontology engineering practices**:

1. **Semantic + Kinetic Duality**: Clarifies that an enterprise ontology is not merely an analytical semantic layer, but a pairing of **Semantic elements** (objects, properties, links, interfaces) and **Kinetic elements** (actions, functions, dynamic security), while guarding against the "Golden Hammer" anti-pattern of using actions for automated batch transforms.
2. **Modern Modeling Primitives**: Adds **Interfaces** (polymorphic abstraction and composition over deep hierarchies), **Derived Properties** (query-time cross-link calculation with hop limits), and **Value Types & Struct Types** (constrained, versioned semantic types) to Chapter 5.
3. **Palantir Backend Evolution & Runtime Patterns**: Incorporates lessons from Palantir's transition from Object Storage v1 (Phonograph) to **OSv2 (Object Data Funnel + specialized object databases)**—including asynchronous indexing lag and pipeline decoupling—as well as **Object Set Service (OSS)** deferred loading and **Object Monitors**.
4. **Developer & Agent Integration**: Adopts **OSDK** (strongly typed, least-privilege ontology subsets), **OAG (Ontology-Augmented Generation)** (choosing direct full-context injection over blind chunking when context fits), **Staged Edits** (agent-proposed edits reviewed by humans before commit), and **MCP (Model Context Protocol)** tool wrapping.
5. **Engineering Testing & Evals**: Introduces **Stub Objects** for isolated unit testing and **AIP Evals-style step-level evaluation** (verifying tool arguments, retrieved context, and proposed ontology edits).
6. **Open Industry Standards**: Aligns with **Open Semantic Interchange (OSI) v1** (released January 2026 under Apache 2.0 by Snowflake, dbt Labs, Databricks, DataHub, and partners) to define clear interoperability boundaries between analytical metrics and operational ontologies.

---

## 2. What an Ontology Actually Is: Concepts, Models, and Service Boundaries

### 2.1 Understanding Ontologies from an Engineering Perspective

An ontology is an explicit specification of domain concepts, properties, relationships, and their meanings and constraints. In modern enterprise engineering, describing "what exists" is not enough. Borrowing Palantir's core engineering thesis—**"The Ontology is not a 'semantic layer'; semantics must be paired with kinetics"** [Reference S26](#s19)—an enterprise ontology must address two halves:

1. **Semantic Elements (Nouns)**: What entities, interfaces, properties, links, and metrics exist in the business domain.
2. **Kinetic Elements (Verbs)**: What actions and logic functions humans or AI agents are permitted to invoke on those entities, and under what dynamic security boundaries.

For instance, security analytics involves `Device`, `Account`, `SecurityEvent`, `Alert`, and `Incident`. An `Account` logging into a `Device` is a link; a login is an event; an anomaly rule generates an `Alert`; multiple alerts investigated together form an `Incident`; isolating a device or creating an investigation ticket are controlled actions. They must not be collapsed into one object type simply because they share a table, nor should an ontology stop at read-only views while ignoring state-mutation contracts.

An ontology is not a loose collection of prose descriptions. It requires stable identifiers, checkable types, explicit relationship endpoints, action preconditions, and applicability scopes so software can deterministically judge whether a plan makes sense.

At the same time, an enterprise ontology does not necessarily require full OWL formal logic. Teams can start with constrained type models and contracts, adopting RDF, OWL, or SHACL only when formal reasoning or industry-standard exchange is required.

### 2.2 Three Distinct Layers

| Layer | Question Answered | Examples |
| --- | --- | --- |
| Business Ontology | What concepts and actions exist, and what are their meanings, interfaces, and links? | `Device`, `Account`, login relationship, quarantine action |
| Executable Semantic Model | How are these concepts derived from data, and what operations and writebacks are allowed? | Device ID mapping, event-time field, alert metric definition, action contract |
| Ontology Platform / Service | How are models managed, published, discovered, compiled, indexed, and executed? | Metadata API, compiler, OSDK/MCP, object service, action runtime |

Separating these layers prevents teams from conflating "whether we need an ontology" with "whether we should build a centralized object index."

### 2.3 Relationships with Adjacent Systems

| System / Concept | Primary Responsibility | Connection to Ontology Service |
| --- | --- | --- |
| Schema | Structure of a single interface or data store | Referenced and validated by Mappings |
| Catalog | Asset discovery, ownership, technical metadata | Provides stable asset IDs and technical facts |
| Lineage | Data processing and dependency chains | Supports provenance explanations and impact analysis |
| MDM / Entity Resolution | Master data and cross-system identity mapping | Provides canonical object IDs, aliases, and merge records |
| Knowledge Graph | Organizing facts and relations as a graph | Can store instances/links or serve as a retrieval index |
| Analytical Semantic Layer / OSI | Measures, dimensions, grain, aggregations; cross-tool interchange | Aligned via OSI or similar specs and reused as analytical capabilities |
| Rule Engine | Predicates, complex conditions, CEP, business decisions | Rule inputs/outputs bind to the ontology; rule versions are tracked |
| Workflow / Business Services | State transitions, transactions, side effects | Serve as Kinetic action Providers |
| MCP / OSDK / REST | Capability invocation protocols and typed SDKs | Carry discovery and typed execution; do not define business semantics |
| Skill | Task workflows, policies, and usage patterns | Guide agents on how to use ontology and business capabilities |

A Knowledge Graph is often structured as a conceptual model plus instance facts, though some graphs are extracted from text without a strict explicit ontology. A graph database is a storage choice; an ontology is a semantic and kinetic organization layer.

### 2.4 Constraints, Reasoning, and Data Validation Are Not the Same

OWL adopts the Open World Assumption: an absent fact typically means "unknown" rather than automatically false [Reference S9](#s19). Thus, "no device owner found" cannot be inferred as "the device has no owner" through OWL reasoning alone.

SHACL provides shape and constraint validation over RDF graphs; for non-RDF APIs, JSON Schema plus custom validators can be used [Reference S10](#s19). Note that SHACL does not forbid extra properties unless shapes are explicitly closed, and validation depends on the completeness of the graph passed to the validator.

This guide categorizes constraints into four types:

| Type | Example | Primary Enforcement Point |
| --- | --- | --- |
| Structural | Required ID, valid field type, Value Type pattern/range | Release validation, API validation, ingestion |
| Data | Unique ID within tenant, link endpoint existence | Data quality, operational store, object service |
| Semantic | Currencies cannot be summed directly, no fan-out aggregation | Compiler, metrics engine |
| Business Precondition | Closed tickets cannot be closed again, action submission criteria | Inside business service transaction / Action commit |

Defining a constraint does not mean it is enforced. Every constraint must record its enforcer, timing, coverage scope, violation handling, and latest verification status.

---

## 3. Public Practices: What to Adopt and What Not to Extrapolate

### 3.1 Palantir: Semantic-Kinetic Separation, OSv2 Evolution, and AIP Engineering

**Public Practice:**

1. **Semantic and Kinetic Duality**: Foundry Ontology explicitly separates **Semantic elements** (Object types, Properties, Link types, **Interfaces**, **Derived properties**) from **Kinetic elements** (**Actions**, **Functions on Objects \[FoO\]**, **Dynamic security**) [References S1, S26, S27](#s19).
2. **Modular Microservice Backend and OSv2 Evolution**: The backend comprises the Ontology Metadata Service (OMS), Object databases, Object Set Service (OSS—supporting deferred-loading object sets, Search Arounds, and aggregations), Actions, Functions on Objects, and the **Object Data Funnel**. In migrating from Object Storage v1 (Phonograph) to Object Storage v2 (OSv2), Palantir unified datasource indexing and user action edits through the Funnel service into specialized object databases for scale, performance, and security. Palantir's documentation also notes trade-offs from this decoupling, including asynchronous propagation delays (several seconds between saving in OMS and Funnel detection) and replacement-pipeline aborts if schemas change mid-migration [References S1, S28](#s19).
3. **Interfaces and Derived Properties**: **Interfaces** enable object-type polymorphism via composition over deep inheritance; **Derived Properties** calculate values at query time across links (capped at 3 hops when defined in the Ontology) without storing redundant columns [References S27, S29](#s19).
4. **OSDK and AIP Ontology-Augmented Generation (OAG)**: The **Ontology SDK (OSDK)** generates strongly typed TypeScript, Python, and Java clients scoped strictly to authorized subsets, enforcing row/column/property security at read time. **AIP** treats the Ontology as both context and toolset for LLMs, using **AIP Logic** and **AIP Evals** to test intermediate blocks and proposed ontology edits. Palantir's **OAG** guidance advises passing full context directly into large context windows (e.g., 128K+ tokens) before resorting to chunked vector search [References S30, S31](#s19).
5. **Official Design Guidelines**: Model reality, not systems; curate intentionally and prioritize visibility; use Interfaces for abstraction; **choose the right tool (Actions for human/agentic decisions vs. Pipelines for automated transforms—avoiding the Golden Hammer anti-pattern)**; validate against real business questions [Reference S26](#s19).

**Design Recommendation:** Adopt Palantir's core engineering discipline: stable object/interface semantics, deferred-loading Object Set handles, Funnel-style indexing/edit orchestration, strict Action security boundaries, OSDK type safety, and the Pipeline-vs-Action boundary. Whether to build a unified object database (like OSv2) must be justified by concrete needs for cross-system writeback, low-latency object views, and graph traversal. Transactional guarantees inside a single vendor platform do not automatically grant distributed ACID transactions across external enterprise systems.

### 3.2 dbt MetricFlow: Semantic Relationships Require Aggregation Safety

**Public Practice:** MetricFlow uses `entities` in semantic models to construct join paths and restricts combinations that could cause fan-out or chasm joins; dbt Labs also open-sourced MetricFlow and aligned it with open semantic interchange standards [References S4, S32](#s19).

**Design Recommendation:** Incorporate entity keys, grain, and join cardinality into compilation. Declaring "customers have orders" does not make every order metric safe to aggregate across arbitrary join paths. Supported paths and hop limits depend on the deployed engine version.

### 3.3 Snowflake: Analytical Semantics and Verified Queries

**Public Practice:** Semantic Views distinguish logical tables, relationships, facts, dimensions, and metrics; the Verified Query Repository stores curated questions paired with validated SQL [References S5–S6](#s19).

**Design Recommendation:** Alongside the object model, maintain explicit analytical metric definitions and turn benchmark business questions into regression test assets. Verified SQL provides useful exemplars but cannot guarantee correctness under new questions, shifting permission contexts, or schema changes.

### 3.4 Databricks and Open Semantic Interchange (OSI): Reusable Metrics and Open Standards

**Public Practice:** Unity Catalog metric views provide reusable measures, governance, and agent-facing metadata such as synonyms [Reference S7](#s19). Furthermore, in January 2026, Snowflake, dbt Labs, Databricks, Salesforce, DataHub, Cube, and partners finalized **Open Semantic Interchange (OSI) v1** (Apache 2.0), a vendor-neutral specification for exchanging datasets, metrics, dimensions, relationships, and context [References S32, S33](#s19).

**Design Recommendation:** Where an enterprise already maintains metrics in a warehouse or semantic platform, the ontology service should reference them via stable IDs and **OSI-compatible contracts** rather than duplicating metric definitions in BI tools, agent prompts, and ontology files. Note that OSI focuses on analytical semantics and does not cover kinetic Actions or writeback contracts; the two complement each other.

### 3.5 DataHub: Model-First Metadata Before Services

**Public Practice:** DataHub follows a model-first philosophy, organizing metadata around Entities, identifiers, and Aspects [References S8a–S8b](#s19).

**Design Recommendation:** Adopt stable identifiers and modular metadata aspects. Catalogs provide physical asset facts while the ontology adds domain semantics and execution contracts. Any synchronized projection must record its authoritative source and sync status to avoid unowned dual-writes.

### 3.6 Microsoft GraphRAG: Distance Between Text Extraction and Authoritative Facts

**Public Practice:** GraphRAG extracts entities, relationships, and claims from unstructured text to build retrieval indices [Reference S11](#s19).

**Design Recommendation:** Treat extracted claims as evidenced candidate knowledge. A text snippet stating "the device may be compromised" has a different fact grade from an `Incident` confirmed by rule hits and an analyst; never write raw text extractions directly into an operational ontology without governance.

### 3.7 Synthesized Engineering Principles

These public systems serve different goals and cannot be stitched together as a single vendor-endorsed architecture. The common engineering direction is: explicit semantic and kinetic boundaries, stable identity and interface abstractions, constrained relationships and metrics, read/write capability contracts, execution-side governance, and continuous validation against real business questions and evals.

---

## 4. Choosing an Architecture Form: Semantic Control Plane, Analytical Semantic Layer, and Operational Ontology

### 4.1 Three Architectural Forms

| Form | Core Deliverables | Best Fit | Primary Costs |
| --- | --- | --- | --- |
| Semantic Control Plane | Models, Mappings, capability discovery, validation, release | Mature data/business services needing unified understanding and access | Integration, contracts, governance |
| Analytical Semantic Layer | Metrics, dimensions, join rules, SQL compilation (OSI-aligned) | BI, natural-language analytics, metric consistency | Data modeling, metric governance, compute |
| Operational Ontology Platform | Object index (Funnel + storage), link queries, controlled Actions, OSDK | Multiple apps and agents collaborating on shared objects with read/writeback | Data sync, object storage, security, writeback |

These forms can be combined: the control plane governs definitions and routing, the metrics engine handles analytics, and an object service powers selected operational workflows.

### 4.2 Recommended Starting Point

Teams with existing stream processors, rule engines, alerting platforms, and query services should first align business definitions, metrics, and data products, build the missing domain model and executable contracts, and bind directly to existing query and action Providers. Phase 1 should not build an arbitrary cross-source SQL engine or migrate all instances.

When multiple applications repeatedly build identical object views, source queries fail latency SLOs, or cross-system link traversal and writeback are required, introduce an object projection or Funnel indexing pipeline. "Thin" constrains responsibilities and coupling—it does not forbid caching or indexing where justified.

### 4.3 Drivers for Upgrading to an Operational Ontology

Before expanding into an operational object store, answer these questions (checking against Palantir's "Pipeline vs. Action" rule):

* Which applications or agents reuse the object API, and what can existing Providers not satisfy?
* Which properties must be materialized versus computed at query time? How fresh must they be, and how do deletes propagate?
* Do user or agent edits write back to the ontology projection or the source system? How will Funnel-style orchestration reconcile upstream refreshes with manual edits?
* How will data consistency, permissions, and object IDs be handled during index rebuilds or migrations (analogous to OSv1→OSv2)?
* Do latency and availability gains outweigh synchronization, storage, and operational costs?
* **Anti-pattern check**: Are automated batch/stream transformations being misrouted into Actions meant for human or agentic decisions?

"Making it easier for agents to understand" alone rarely justifies a unified object database.

### 4.4 Mature Platforms: Shifting from Building Storage to Semantic Integration

When an enterprise already operates PB-scale log search, streaming rule engines, a T+1 data warehouse, and a Lakehouse, the missing piece is rarely another storage or compute engine—it is cross-platform business meaning, data product contracts, capability discovery, result semantics, action bindings, and version governance.

The target becomes: **define the business world and controlled actions via a domain ontology, define trusted inputs/outputs via data products, connect existing platforms via capability contracts, and compose capabilities via semantic plans.**

Providers include existing log search services, rule-result services, warehouse metric APIs, lakehouse query engines, offline backfill jobs, and business writeback APIs. Phase 1 should integrate these services rather than bypassing existing permissions and resource governance to hit raw storage directly.

### 4.5 Five Capability Planes: Division of Responsibilities

| Capability Plane | Existing Systems to Reuse | Contracts Added by Ontology Layer | Guarantees You Must Not Extrapolate |
| --- | --- | --- | --- |
| Log Search | PB-scale search engines and APIs | Log types, field semantics, match modes, index coverage, limits, evidence refs | PB capacity does not imply low latency, exact counts, or full recall for any query |
| Streaming Detection | Stream rule / CEP platforms | Rule I/O, time & windows, rule/feature versions, match semantics, runtime coverage | No rule hit does not mean zero risk; state exactly-once does not guarantee external side-effect exactly-once |
| Offline Analytics | T+1 warehouse, scheduler, DQ, metrics | Business date, publication batch, readiness criteria, authoritative metrics, SCD history | T+1 label does not guarantee on-time completion or complete data for today |
| Lakehouse Query | Table formats, Catalog, query/job engines | Table identity, snapshots/versions, schema, supported ops, resource pools, retention | Single-table snapshots do not imply cross-table or cross-system consistency |
| Business Actions (Kinetic) | Domain services and workflows | Action targets, auth, preconditions, idempotency, transactions, staged edits, approval | Read access to analytics does not authorize writes; Actions must not replace ETL pipelines |

Streaming, batch, and interactive are compute modes; Lakehouse is an architecture; databases are storage/serving products. They are not mutually exclusive alternatives.

---

## 5. Domain Modeling: Objects, Properties, Interfaces, Relations, Events, Metrics, and Rules

### 5.1 Start from Tasks and Business Questions

First-round modeling should take 10–30 representative questions, several real action workflows, and existing data/services as inputs. Avoid copying physical tables verbatim (Palantir's **Model reality, not systems**), while also avoiding an unexecutable ivory-tower model.

For example, "check if a device has recent abnormal logins" forces concrete questions: Is a device an endpoint or an IP? What time basis defines "recent"? Does "abnormal" mean a rule match or a confirmed incident? Are failed logins included? Which tenant is visible to the caller? Those answers shape the model.

### 5.2 Metamodel

Recommended core metamodel (custom field names incorporating semantic/kinetic separation, interfaces, and derived properties):

| Element | Minimum Required Information |
| --- | --- |
| `Domain` | Stable ID, owner, boundaries, dependencies |
| `EntityType` | Definition, identity rules, lifecycle, implemented interfaces, properties, visibility priority |
| `InterfaceType` | Abstract shape definition, shared property/link contracts, shared action/capability bindings (polymorphism) |
| `ValueType` | Base type, semantic constraints (regex/enum/range), unit, version, permissions |
| `Property` | Type / ValueType / Struct, meaning, unit, nullability, sensitivity, temporal mode, searchability |
| `DerivedProperty` | Computation mode (link property / cross-link aggregation / expression), max hop limit, read-only flag, execution point |
| `RelationType` | Endpoints, direction, cardinality, validity interval, evidence, allowed uses |
| `EventType` | Event ID, participating objects, occurred/processing time, event source |
| `Metric` | Base grain, filters, aggregation, dimensions, time basis, unit (OSI-alignable) |
| `Constraint` | Expression, enforcement point, severity, violation handling |
| `LogicalDataset / DataProduct` | Logical dataset, authoritative definition, owner, data contract |
| `Representation` | Shape, grain, scope, field coverage, lineage, aggregate state, time & capabilities |
| `PhysicalAssetRef` | Catalog asset ID, schema version, physical data generation ref |
| `Mapping` | Verifiable binding from representation to fields, identity, transforms, and filters |
| `RepresentationRelation` | Replica, projection, aggregate, partition relations and proof conditions |
| `CapabilityProfile` | Actual access path, required bindings, native semantics, budgets, validation report |
| `Capability / ActionType` | I/O, Provider, permissions, cost, read/write mode, preconditions, idempotency, approval policy |
| `FunctionRef` | Pure query function or Ontology Edit Function (FoO) ref, version, typed I/O |
| `ObjectMonitor` | Target object set, condition expression, evaluation schedule, notification/Action binding |
| `RuleRef` | Rule system ID, version, I/O semantics, applicability |
| `Release` | Dependency versions, validation report, approvals, checksum |
| `ComputationDefinition / ExecutionRun` | Processing/rule/query template definition and specific execution instance |
| `ServingPublication` | Business date, scope, readiness, data batch, revision release |
| `Subscription` | Authorized continuous consumption scope, start point, delivery, lifecycle |

### 5.3 Separate Concept IDs from Display Names

Use stable IDs such as `sec:Device`, `sec:Account`, and `sec:Device.managedBy`. Display names, synonyms, icons, and visibility tiers (core business objects vs. technical helper objects) can evolve without breaking stable IDs.

Identical names do not guarantee identical meanings: "Customer" may refer to a contract entity, a contact person, or a portal user. Define concepts within their domain first and connect them via explicit cross-domain mappings. Keep shared core models minimal (e.g., Organization, Time, Unit).

### 5.4 Properties Need More Than Primitive Types

`amount: decimal` is insufficient without currency, precision, and accounting basis; `timestamp: long` is insufficient without timezone, unit, and business-time meaning.

Following Palantir's **Value Types** and **Struct Types** practices:

* **Value Types**: Wrap primitive types with semantic constraints and versions—such as `DeviceId`, `TenantId`, `IPAddress`, `Money`, and `EventInstant`. Typed IDs prevent passing an `AccountId` where a `DeviceId` is expected, and constraints can be reused across release and input validation.
* **Struct Types**: Group naturally cohesive fields (e.g., geo-coordinates, postal addresses, network 5-tuples) into reusable structs with a designated primary display field, rather than flattening them into dozens of loose columns.

Explicitly distinguish missing, unknown, not-applicable, and permission-masked states via status metadata rather than collapsing them into empty strings or `0`. Also explicitly mark which properties are indexed for search (`Searchable`) to avoid blindly indexing large blobs or high-cardinality technical fields.

### 5.5 Use Interfaces for Polymorphic Abstraction Over Wide Tables

Following Palantir Interfaces' "composition over deep inheritance" principle [References S26, S27](#s19), when multiple object types share common characteristics and capabilities, do not merge them into a wide, sparse table (e.g., stuffing workstations, routers, and cloud containers into one giant `Asset` table) or build deep single-inheritance trees. Instead, define an **InterfaceType**.

For example, define `sec:MonitorableEndpoint` requiring `endpointId`, `ownerDepartment`, `riskScore`, and a `quarantine` action contract; `sec:Workstation`, `sec:CloudContainer`, and `sec:IoTGateway` remain focused object types implementing that interface.

Engineering benefits:

1. **Polymorphic Queries and Views**: Analysts and agents can query "all high-risk monitorable endpoints" via the interface, and the compiler routes across implementing types.
2. **Reusable Functions and Actions**: Triage functions or ticket-creation actions written against the interface work across all implementing types without duplication.
3. **Explicit Binding Validation**: Every implementing type must bind required properties and links; missing bindings fail at release validation.

### 5.6 Model Roles and Validity Intervals on Relationships

"Account uses Device" may be a recently observed relationship rather than permanent ownership, requiring a time interval, observation evidence, and source. "Device belongs to Department" may come from historical CMDB ownership records.

Recommended relation fields:

```yaml
id: sec:Device.managedBy
from: sec:Device
to: org:Department
cardinality:
  fromTo: zero_or_one
  toFrom: zero_or_many
validity: interval
meaning: Department responsible for managing the device at the specified valid time
executionPathRef: device-department-history-v1
```

Cardinality changes when direction flips, and declared cardinality must be verified against real data.

### 5.7 Separate Events from State

"An account logged in" is an event; "device is currently online" is state; "device was quarantined" is action history. State can be derived from events, provided derivation rules, late-data handling, and rebuild policies are recorded.

Tag facts as `observed`, `derived`, `inferred`, or `human_confirmed` with provenance evidence rather than collapsing them onto a single confidence score.

### 5.8 Clear Division Between Metrics and Derived Properties

"Alert count" must specify whether it counts alert IDs, rule hits, or raw event rows. "Abnormal device count" is typically distinct by `Device` and cannot be summed across days to obtain a monthly distinct count.

Borrowing Palantir's **Derived Properties** model [Reference S29](#s19), distinguish two forms of dynamic calculation:

1. **Derived Property (Query-time object-level calculation)**: Computed on read by traversing validated links (e.g., selecting a manager's name, counting active alerts on a device, or computing `salary + bonus`). They are **read-only, unstored, and automatically reflect underlying changes** without extra pipelines. Guardrails are mandatory: ontology-defined derived properties should cap link traversals (e.g., max 3 hops in Palantir) and forbid unbounded many-to-many fan-out paths.
2. **Metric (Formal analytical measure)**: Used for time-windowed, multi-dimensional slicing, trend comparisons, and audited reporting (e.g., "30-day abnormal device rate by department"). Each metric must specify base grain, filters, distinct keys, aggregation function, time field, timezone, allowed dimensions, unit, and version, and can align with **OSI (Open Semantic Interchange)** for authoritative warehouse/semantic-layer serving.

Fan-out example: an order of \$100 links to two alerts. A naive join followed by `SUM(order.amount)` yields \$200. The relationship is semantically valid, yet the metric is wrong. The compiler must use `EXISTS`, pre-aggregate before joining, apply supported distinct strategies, or reject the path—never rely on a trailing `SELECT DISTINCT` to fix broken aggregations.

### 5.9 Reasonable Boundaries for Rules

Simple type and static range checks belong in the model; complex risk scoring, CEP, and cross-event correlation belong in the rule engine. The model tracks rule ID, version, input semantics, output fact type, and time model.

"No rule hit" does not mean "zero risk"—it may reflect missing data, uncovered rules, or incomplete execution.

### 5.10 Extending the Metamodel: Computations, Data Products, and Execution Runs

| Object | Meaning | Minimum Fields |
| --- | --- | --- |
| `DataProduct` | Governed dataset, metric, or result collection for consumption | Business definition, I/O, quality, readiness, owner, SLA/contract |
| `ComputationDefinition` | Rule, SQL model, batch job, or approved query template | Stable ID, version, inputs, output representation, time & revision semantics |
| `ExecutionCapability` | Callable capability exposed by an existing platform | Mode, required inputs, scope, budget, auth, Provider |
| `ExecutionRun` | Specific execution of a query, replay, or job | `runId`, bound versions, input snapshots, status, cost, outputs, receipt |
| `ServingPublication` | A consumer-ready release of a data product | `businessDate`, batch, readiness, validation, coverage, revision |
| `Subscription` | Approved continuous result subscription | Result semantics, start offset, replay/dedup, delivery, renewal, stop policy |

These reference existing platform objects rather than building a duplicate scheduler database. Job success does not automatically equal a published `ServingPublication`, and an ontology `Release` (semantic/kinetic contract) evolves independently from a daily `ServingPublication`.

### 5.11 Model Raw Events, Detection Hits, Offline Metrics, and Confirmed Incidents Separately

A single business chain may contain raw logs, normalized events, rule matches, alerts, analytical features, metrics, and human-confirmed incidents. Do not treat them as replicas of the same fact merely because they share a `deviceId`.

Maintain both:

* **Data derivation links**: Which inputs and processing version produced which output (for recomputation, lineage, and impact analysis).
* **Business evidence links**: Which logs/events support an alert, and which alerts support an incident (for investigation and explanation).

---

## 6. Object Identity: Cross-System Mapping, Disambiguation, Merge, and Split

### 6.1 Why Identity Is Priority One

Without stable object identity, relationships, deduplication, historical queries, and action targets become unreliable. `client_no` and `party_id` may represent a contracting entity and a natural person respectively, and cannot be blindly merged into `customerId`.

Recommended typed object reference:

```json
{"tenantId":"t1","typeId":"sec:Device","objectId":"d-1024"}
```

Canonical IDs can reuse existing master data IDs; an identity-mapping service is only needed when cross-system resolution is required.

### 6.2 Identity Mapping Records

| Field | Meaning |
| --- | --- |
| `canonicalObjectRef` | Canonical object reference |
| `sourceSystem / sourceKey` | Source system and raw key |
| `validFrom / validTo` | Validity interval of the mapping |
| `mappingStatus` | `confirmed`, `candidate`, `rejected`, etc. |
| `method / evidenceRef` | Matching method and supporting evidence |
| `identityVersion` | Mapping version |
| `reviewer` | Confirming owner where required |

For devices, IPs are reassigned, hostnames collide, and MACs can be spoofed; none should be assumed permanent identifiers. Account IDs must include authentication realm or tenant scope.

### 6.3 Concept Resolution vs. Instance Search

`resolveConcept("Device")` returns an `EntityType`; `searchObjects(type=Device, name="Terminal A")` returns permission-filtered instance candidates. Names, hostnames, and phone numbers are rarely unique keys.

When ambiguous, queries may prompt for disambiguation; actions must use a confirmed canonical object reference and never let an LLM pick "the most likely match."

### 6.4 Merge, Split, and Historical Replay

Merges preserve aliases, prior IDs, and audit trails; splits require re-evaluating link ownership. Historical action logs must never have their targets silently rewritten.

Projects must explicitly choose whether historical reports are interpreted under point-in-time identity or recomputed under current identity, exposing `identityVersion` and mode. Action services must also reject deactivated or redirected object references.

---

## 7. Time and Facts: Current State, Historical State, and Knowledge Evidence

### 7.1 Distinguish at Least Four Time Concepts

| Time | Meaning | Typical Use |
| --- | --- | --- |
| `eventTime` | When the business event occurred | "Logins that occurred yesterday" |
| `processingTime` | When the system processed or evaluated it | "Rule hits processed in the last hour" |
| `validTime` | When a property or link held in reality | Department owning the device at event time |
| `recordedTime` | When the system recorded/learned the fact | Auditing what the system knew at time T |

Calling every timestamp `timestamp` yields queries that run cleanly but mean the wrong thing. If a rule engine uses calculate/processing time, label it honestly as `processingTime` rather than renaming it `eventTime` in a Mapping.

### 7.2 Freeze Relative Time into Deterministic Intervals

"Last hour" must be resolved once at request ingress using a trusted server clock and business timezone into a fixed `[start, end)` interval shared across the entire plan. Never let downstream Providers evaluate `now()` independently. Store absolute instants in UTC and interpret calendar days in the business timezone; "last 24 hours" and "yesterday" are not equivalent.

### 7.3 Historical Relationships and Bitemporal Modeling

Event attribution requires joining event `eventTime` against relationship `validTime`, not defaulting to current ownership. Answering "what did the system believe at time T" additionally requires `recordedTime`.

Introduce full bitemporal tracking only when required by the business. If Phase 1 supports only current state, declare `temporalMode: current_only` and reject historical attribution queries rather than returning current values as history.

### 7.4 Freshness Does Not Equal Completeness

Freshness measures update recency; completeness measures whether expected data within a scope has arrived. A freshly updated source may still have dropped partitions; old event times may be late-arriving backfills.

Results must distinguish `freshnessStatus`, `coverage` (completed intervals, partitions, or watermarks), `completeness` (`complete`, `partial`, `unknown`), and `lateDataPolicy`. Never fabricate completeness guarantees without watermark or reconciliation evidence.

### 7.5 Inferred Facts and Text Evidence

Document extractions, ML inferences, and rule derivations must retain evidence, model/rule version, and validity scope. Confidence scores must state their exact definition (entity-match score vs. extraction score) and must not be treated as calibrated probabilities.

Fact conflicts cannot be resolved by a blanket "latest write wins" rule; authority, valid time, intended use, and verification status must govern selection.

### 7.6 Business Date, Availability, Readiness, and Revision

T+1 warehouses and lakehouses further require:

* `businessDate`: Business calendar date, including timezone and business-day rules.
* `availableAt`: When an input or output becomes readable by a capability.
* `readyAt`: When all dependency, dimension, and quality checks pass for formal consumption.
* `revisedAt`: When late data, backfills, deletes, or rule revisions produce a new version.

If October 14 data finishes its ETL job at 09:00 on October 15 but fails dimension reconciliation until 11:30, a query at 11:00 must return "Oct 14 data not ready"—never treat an empty partition as zero.

### 7.7 Provisional, Stable, Published, and Revised States

Recommended product states (`provisional`, `stable`, `published`, `revised`—custom names, not a universal standard) clarify whether results may be retracted, backfilled, or recomputed. Watermarks track event-time progress within one pipeline and cannot alone guarantee global business completeness [Reference S22a](#s19).

---

## 8. Heterogeneous Data Assets, Representations, and Mapping: Describing, Selecting, and Using Multi-Source Data

### 8.1 Problem Definition: Describing Business Representations, Not a Database Inventory

Enterprises intentionally store the same business fact across Redis, MySQL, Elasticsearch (ES), ClickHouse, MongoDB, TiDB, Doris, HBase, Cassandra, and HDFS for latency, cost, and access-pattern reasons. Redundancy and pre-aggregation are deliberate engineering choices, not bugs for the ontology to erase.

The ontology must answer: **what does a representation express, what information does it preserve, how does it relate to other representations, and under what conditions can it answer a question?**

Do not create `RedisCustomer`, `ESCustomer`, and `MySQLCustomer` as separate business concepts. Keep one `Customer` linked to multiple `Representations`. Distinguish three onboarding levels: **Asset Registration** (location/schema/owner), **Semantic Binding** (meaning/grain/time basis), and **Executable Integration** (real Provider, auth, query templates, SLAs).

### 8.2 Six Linked Objects

| Object | Responsibility | Examples | Authoritative Owner |
| --- | --- | --- | --- |
| `Business Concept` | Meaning of objects, interfaces, events, links, metrics | `Device`, `SecurityEvent`, `EventCount` | Domain Owner |
| `Logical Dataset / Data Product` | Dataset or serving product with explicit contract | Normalized login events, current device view | Data Product Owner |
| `Representation` | A concrete usable form of a concept/dataset | Event detail, search projection, minute aggregate | Domain & Data Owners |
| `Physical Asset` | Actual storage structure and location | Table, index, collection, key family, fileset | Catalog / Asset Owner |
| `Mapping` | Verifiable binding between semantics and asset fields | Event ID, time, device ref, transforms | Data / Integration Team |
| `Capability / Provider` | Access path and execution boundaries | Read events by device, search, aggregate, batch job | Service / Engine Team |

```mermaid
flowchart TD
  B["Business Concepts, Interfaces & Metrics"] --> L["Logical Datasets / Data Products"]
  L --> R["Data Representations"]
  B --> R
  R --> M["Mappings & Equivalence/Derivation Contracts"]
  M --> P["Tables, Indices, Collections, Key Families, Filesets"]
  R --> C["Executable Capabilities"]
  C --> E["Providers / Query Engines"]
  E --> P
```

Arrows denote bindings and dependencies, not data movement; links in the metadata graph do not automatically become runtime joins.

### 8.3 Classify by Representation Shape Before Database Product

| Representation Shape | Preserved Information | Supported Questions | Unsupported Default Uses |
| --- | --- | --- | --- |
| `raw` | Raw payload, source, raw IDs | Forensics, replay, reprocessing | Direct canonical business metrics |
| `normalized_detail` | One canonical event/fact with stable ID | Exact filtering, detail counts, joins | Unverified cross-source deduplication |
| `search_projection` | Searchable fields, tokenized text, vectors | Text search, candidate retrieval | Exact equality or full recall equivalence |
| `current_state` | Latest effective value per object | Current inventory, current ticket status | Historical state or point-in-time attribution |
| `history` | State versions, validity intervals, changes | Point-in-time queries, audit | Unconstrained single-row object view |
| `enriched_projection` | Detail plus joined dimension fields | Low-latency reporting without runtime joins | Assuming dimensions reflect event-time or latest |
| `exact_aggregate` | Exact sums, counts, or mergeable states at fixed grain | Metrics on supported dimensions and buckets | Arbitrary new filters or recovering raw detail |
| `approximate_sketch` | HLL, quantile sketches, etc. | Error-tolerant metrics | Exact audits, member enumeration |
| `cache` | Cached results for fixed scope/params | Low-latency reads within declared scope | Treating cache miss as non-existence |
| `archive` | Long-retention files, batches, cold partitions | Offline reanalysis, low-frequency backfill | Sub-second online queries |

### 8.4 Registration Units and Boundaries per Data Source

Capabilities must be registered and verified by **product version + deployment + structure + index/engine + query template + auth config**—SQL support alone does not guarantee semantic equivalence or safe arbitrary queries.

| Source | Registration Unit | Additional Mapping / Path Details | Key Boundaries & Verification |
| --- | --- | --- | --- |
| Redis | Key family with unified encoding/contract (Hash/ZSet, etc.) | Key template, tenant encoding, shard routing, codec, member/score meaning, TTL/eviction, batch/window limits | Misses may be eviction or cold cache; `SCAN` is not a stable snapshot and may return duplicates [References S12a–S12b](#s19) |
| MySQL | Table, view, or controlled read API | PK, unique constraints, soft deletes, sharding, read endpoint, isolation level, parameterized queries | InnoDB consistent reads depend on transaction/isolation; replica reads are not global snapshots [Reference S13](#s19) |
| ES | Index family, alias target indices, or search API | Doc ID, routing, field mapping (`text`/`keyword`), `nested`, index generation, `search_after`/PIT | Visibility depends on `refresh`; `cardinality` is approximate; analyzed search ≠ exact equality [References S14a–S14b](#s19) |
| ClickHouse | Table, view, materialized view + target table | Engine, sort/partition keys, dedup/version policy, aggregate states, `Merge` queries, TTL | Register detail and MV targets separately; incremental MVs trigger on insert and do not auto-backfill dimension updates [Reference S15](#s19) |
| MongoDB | Collection, view, or domain API | Schema/version, nested paths, array grain, unwind rules, indices, shard key, read preference/concern | Flexible schema ≠ untyped; array unwinding alters grain; read guarantees depend on read concern [References S16a–S16b](#s19) |
| TiDB | Table, view, or business API | PK, transaction/read mode, endpoint, Stale Read timestamp and GC retention | Stale Read explicitly reads historical snapshots; MySQL wire compatibility ≠ identical execution [Reference S17](#s19) |
| Doris | Table, MV, or query API | Duplicate/Unique/Aggregate model, keys, aggregate functions, load/update version, partitions | Same key behaves differently across models; row count in Aggregate tables ≠ raw event count [Reference S18](#s19) |
| HBase | Table + RowKey family + Column Family/Qualifier contract | RowKey encoding/salting, Get/Scan ranges, cell timestamp meaning, max versions, TTL, scan bounds | Row-level atomicity does not span rows; Scan is not a full-table snapshot; cell timestamp ≠ `validTime` [Reference S19](#s19) |
| Cassandra | `keyspace.table` + approved query patterns | Partition key, clustering key, time buckets, R/W consistency, TTL, dedup rules | Model around query patterns; require partition-bounded reads; forbid arbitrary cross-partition filters/joins [Reference S20](#s19) |
| HDFS | Fileset, partition, or registry table with schema & batch contract | Path template, Parquet/ORC/JSON, partitions, manifest/commit batch, schema version, execution engine | HDFS is a filesystem; structured queries require Spark/Trino/Hive Providers; directory existence ≠ committed partition [Reference S21](#s19) |

### 8.5 Registering Multiple Representations of One Business Fact

Example using `sec:NormalizedLoginEvents` (illustrative design only):

| Representation ID | Asset | Grain / Scope | Use Case | Relation to Others |
| --- | --- | --- | --- | --- |
| `login-detail-hot-v1` | ClickHouse detail table | Per canonical event; last 30d | Exact filtering, detail, metric baseline | Baseline detail representation |
| `login-search-v1` | ES index | Per `eventId` search doc; last 7d | Text search, candidate retrieval | Search projection from detail |
| `login-recent-v1` | Redis window | Per event; last 10m by device | Low-latency small-window reads | Time-bounded replica/cache |
| `login-minute-v1` | Doris aggregate table | Tenant × device × minute × result | Hourly/minute counts | Fixed-filter aggregate of detail |
| `login-archive-v1` | HDFS Parquet fileset | Per event; committed cold partitions | Long-term reanalysis, backfill | May overlap with hot detail |
| `device-current-v1` | MySQL/TiDB device table | Current state per device | Object view, device identity | Dimension, not login events |
| `evidence-doc-v1` | MongoDB evidence collection | Per evidence doc with embedded snippets | Investigation evidence | References events, not event detail |
| `event-by-device-v1` | HBase/Cassandra table | Partitioned by device & time bucket | Range queries for specific devices | Alternative access projection |

Sharing a `deviceId` column never justifies `UNION`-ing these assets or summing their row counts.

### 8.6 Representation Contract: Required Fields

Maintain for every executable representation: Semantic Bindings (`conceptRefs`, `logicalDatasetId`, rule/filter versions), Shape & Lineage (`shape`, `sourceFactSetId`, `upstreamRefs`), Identity & Grain, Attributes & Dimensions, Scope & Time (`timeBasis`, timezone), Retention & Lifecycle (TTL, delete propagation), Aggregation Info (mergeability, exactness), Derivation Relations (`replicaOf`, `projectionOf`, `aggregateOf`, etc.), Execution Capabilities (`capabilityRefs`, required keys, budgets), Consistency & Quality, and Governance (owner, policies, validation reports).

### 8.7 Separate Static Contracts from Runtime Status

Static contracts declare *expected* retention (e.g., 30 days), allowed lag, deduplication rules, and which status Provider to query. Runtime status services report *actual* committed partitions, gaps, offsets, and watermarks. Never bake per-second watermarks into immutable ontology releases, and never treat `retention=30d` as proof that 30 days are complete. Mark missing evidence `unknown`.

### 8.8 Declare Row Semantics Beyond Field Mappings

Illustrative detail representation contract:

```yaml
id: login-detail-hot-v1
logicalDatasetId: sec:NormalizedLoginEvents
conceptRefs: [sec:SecurityEvent, sec:Device]
shape: normalized_detail
sourceFactSetId: normalized-login-facts-v3
assetRefs: [catalog:clickhouse/security/login_events]
identity:
  objectType: sec:SecurityEvent
  keyFields: [tenant_id, event_id]
  canonicalMappingRef: login-event-identity-v1
grain: one_row_per_canonical_event_after_version_resolution
mappingRef: login-detail-fields-v1
rowSemantics:
  inclusionPredicateRef: accepted-login-events-v3
  deduplicationRef: event-latest-revision-v1
  deletionPolicyRef: event-deletion-v1
time:
  basis: event_time
  fieldId: sec:SecurityEvent.occurredAt
  timezone: UTC
retentionPolicyRef: hot-events-30d-v1
coverageStatusProviderRef: login-ingestion-status-v1
qualityGateRef: login-detail-quality-v1
capabilityRefs: [get-login-events-by-device-v1]
```

Companion field Mapping:

```yaml
id: login-detail-fields-v1
representationRef: login-detail-hot-v1
assetRef: catalog:clickhouse/security/login_events
fields:
  sec:SecurityEvent.id:
    sourceField: event_id
    semanticType: SecurityEventId
  sec:SecurityEvent.tenantId:
    sourceField: tenant_id
    semanticType: TenantId
  sec:SecurityEvent.occurredAt:
    sourceField: event_time_ms
    sourceUnit: epoch_millisecond
    transformRef: epoch-ms-to-instant-v1
    semanticType: EventInstant
  sec:SecurityEvent.device:
    sourceField: device_uuid
    targetType: sec:Device
    identityResolverRef: device-identity-v1
  sec:SecurityEvent.loginResult:
    sourceField: result_code
    transformRef: login-result-normalization-v3
    semanticType: LoginResult
```

For Redis key families, additionally declare `keyTemplateRef`, `valueCodecRef`, `routingRef`, score/member semantics, and batch limits, ensuring Providers safely encode tenant and object IDs rather than interpolating raw user strings.

### 8.9 Relationships Between Representations

| Relation | Meaning | Pre-Use Verification |
| --- | --- | --- |
| `replicaOf` | Copy of the same business facts | Identity, scope, version/delete, lag, and metric alignment |
| `projectionOf` | Subset of fields or search structure | Preserved fields and query semantics; dropped fields unrecoverable |
| `aggregateOf` | Rollup or state derived from detail | Grain, filters, dedup, time, functions, updates/retractions |
| `subsetOf` | Covers only a business slice | Machine-readable scope predicate and coverage proof |
| `partitionOf` | Shard/partition of a fact set | Boundaries, mutual exclusivity, completeness |
| `snapshotOf` | Point-in-time or versioned view | Snapshot point, retention, reproducibility |
| `enrichedFrom` | Dimensions joined from another representation | Join cardinality, dimension valid time, update propagation |

Replica equivalence, projection answerability, and aggregate derivability are three distinct judgments. Field-name similarity can suggest candidates but never auto-publish equivalence.

### 8.10 Describing Pre-Aggregations and Proving Derivability

```yaml
id: login-minute-v1
logicalDatasetId: sec:NormalizedLoginEvents
shape: exact_aggregate
sourceFactSetId: normalized-login-facts-v3
assetRefs: [catalog:doris/security/login_minute]
derivation:
  kind: aggregateOf
  inputRepresentationRef: login-detail-hot-v1
  transformRef: login-minute-count-v3
  deduplicationRef: event-latest-revision-v1
  inputFilterRef: accepted-login-events-v3
grain:
  dimensions: [tenantId, deviceId, loginResult]
  bucket:
    field: eventTime
    size: PT1M
    timezone: UTC
measures:
  eventCount:
    semanticMetricRef: sec:LoginEventCount.v3
    stateKind: scalar_count
    mergeOperator: sum
    finalizeOperator: identity
    exactness: exact
    requiresDisjointContributions: true
maintenance:
  correctionPolicyRef: login-minute-recompute-v1
coverageStatusProviderRef: login-minute-status-v1
capabilityRefs: [aggregate-login-count-v1]
```

The compiler must prove that requested dimensions, filters, time boundaries, deduplication, and revision semantics are derivable:

* Whole-hour failed login count by device: derivable by summing complete minute buckets.
* Failed login source IPs: not preserved; reject or route to detail.
* Unaligned interval `10:00:30–10:03:15`: either stitch boundary detail with interior minute buckets (proving disjointness) or route to detail.
* Distinct devices per hour: cannot sum minute distinct counts; requires detail, exact set/bitmap, or compatible mergeable sketch.

### 8.11 Mergeability of Aggregate States and Information Loss

| Stored Result | Valid Merge Conditions | Prohibited Operations |
| --- | --- | --- |
| `SUM`, `COUNT` | Identical definition/unit, disjoint contributions, deletes/retractions handled | Mixing replica and detail counts; summing unknown overlaps |
| Final `AVG` scalar | Only via known weights; prefer storing `SUM + COUNT` | Averaging group averages |
| `MIN`, `MAX` | Identical definition and valid input set | Recovering detail; auto-handling deleted extrema |
| Distinct count scalar | Generally non-mergeable across potentially overlapping sets | Summing daily UV to get monthly UV |
| Exact Set / Bitmap state | Compatible encoding, object ID dictionary, and operators | Ignoring dictionary/scope differences |
| HLL / Quantile sketches | Compatible algorithm, parameters, hash, codec, and version; approximate allowed | Merging scalar quantiles; claiming zero error |
| Top-K lists | Only under proven algorithm and auxiliary state contracts | Concatenating local Top-K as exact global Top-K |

ClickHouse's incremental MV documentation similarly notes that averages and similar aggregates must store and merge intermediate aggregate states rather than final scalars [Reference S15](#s19).

### 8.12 Three Composition Rules: Replicas, Partitions, and Enrichment

1. **Alternative Selection**: When ES and ClickHouse hold the same events, pick one qualifying representation; never count replicas as independent contributions.
2. **Vertical Stitching**: Combine HDFS cold partitions and hot detail only across proven complementary ranges; trim overlaps or deduplicate by canonical event identity and revision.
3. **Horizontal Enrichment**: Join event detail with MySQL device info or MongoDB evidence via controlled batch/join interfaces, specifying 1-to-many handling, nulls, and dimension time basis.

### 8.13 Hot/Cold Stitching and Near-Real-Time Gaps

For `[09:00, 11:00)` where cold covers up to `10:00` and hot starts at `10:00`, the plan freezes `10:00` as the cutover using half-open intervals. If cold ends at `09:58`, the 2-minute gap must be surfaced, not hidden. Freezing the time window prevents clock drift across sub-queries, but does not create a cross-system snapshot; label results `best_effort` unless true snapshots exist.

### 8.14 Evaluate Coverage, Freshness, Retention, and Availability Separately

Scope coverage, processing completeness, freshness lag, configured retention, and runtime availability are distinct signals. A Redis TTL does not prove interval completeness; an ES `refresh` does not prove zero CDC drops; a single `max(eventTime)` does not prove all earlier events arrived.

### 8.15 Processing and Replication Pipelines Are Part of Asset Relationships

Register ingestion/CDC/batch/dual-write mode, transform version, initial-snapshot handoff, identity preservation, dedup, delete propagation, and backfill behavior. Distinguish replication, normalization, filtering, masking, tokenization, wide-table enrichment, aggregation, and sketching rather than labeling all of them "sync." Use explicit `generation` markers during rebuilds to prevent double-reading old and new generations.

### 8.16 Connector, Adapter, and Provider Responsibilities

| Component | Primary Responsibility | Should Not Own by Default |
| --- | --- | --- |
| `Metadata Connector` | Ingest schemas, indices, partitions, table models | Auto-confirming business meaning or cross-source equivalence |
| `Execution Adapter` | Type/param translation, parameterized calls, cursors, errors, cancellation | Deciding which business metric definition is authoritative |
| `Domain Provider` | Expose governed query/action APIs, enforce auth and consistency contracts | Exposing raw database commands directly to agents |

Keep credentials in a secret manager, referencing only `connectionRef` in models.

### 8.17 Register Query Capabilities by Access Path

A Cassandra table supporting `(tenant, device, bucketDate)` lookups cannot run arbitrary full-table filters; HBase `Get` and `Scan` require separate controls; Redis key reads differ from enumerating all devices. Capability contracts must record `requiredBindings`, `supportedPredicates`, `projection`, `aggregation`, `sort`, `pagination`, `snapshot`, `costClass`, `maxPartitions`, and `maxBytes`, verified via conformance tests.

### 8.18 Normalizing Native Differences

Normalize output types and errors while preserving differences that alter business interpretation: ID/decimal/time precision, timezone, case sensitivity/collation, tokenization, array/nested matching, `NULL` vs. missing vs. masked, tombstone/TTL visibility, and exact vs. approximate counts. Return `UnsupportedPredicate` or `SemanticMismatch` rather than silently downgrading semantics.

### 8.19 When to Materialize a New Representation

When existing assets cannot meet latency or budget constraints, the planner returns "no answerable representation," feeding a data-engineering proposal with owner, source facts, maintenance pipeline, precision, delete propagation, cost, and acceptance criteria. Runtime query failures must never auto-trigger full data migrations or permanent index creation.

### 8.20 Onboarding Deliverable: A "Usage Manual" per Asset

Every onboarded asset delivers: Catalog ID, concept/dataset binding, representation contract, field/identity Mapping, derivation relations with evidence, real Provider, runtime status API, auth policy, conformance report, and owner.

### 8.21 PB-Scale Log Search: Register Query Semantics and Search Coverage

PB scale describes capacity, not query SLA, filtering power, exactness, or completeness. Register log sources, parser/normalization version, raw record ID, tenant, event/ingestion time, retention, index tiers, searchable fields, tokenization/regex/exact semantics, sampling/truncation, sorting/pagination, aggregation exactness, cost, and evidence-fetch APIs. Separate candidate search, exact filtering, aggregation, raw evidence retrieval, and async export.

### 8.22 Streaming Rule Engines as Continuous Fact Providers

Distinguish three integration modes: (1) reading emitted matches/alerts, (2) subscribing to continuous results, and (3) modifying computation definitions (governed action/job). Contracts must record rule/feature versions, windowing, time basis (`processing_time` vs. `event_time`), match identity, evidence links, state TTL, lag/backlog, retraction/update behavior, and recovery policy.

Flink checkpoints secure internal operator state recovery; end-to-end external consistency depends on specific Source/Sink transaction or idempotency guarantees [Reference S22b](#s19). Never expose internal operator state directly as a long-term query API without a dedicated, governed Provider.

Illustrative contract for a processing-time rule:

```yaml
id: sec:AbnormalLoginDetection.v12
kind: continuous_detection
inputProductRef: sec:NormalizedLoginEvents.v3
ruleDefinitionRef: rules:abnormal-login-v12
timeSemantics:
  basis: processing_time
  clockPolicyRef: detection-runtime-clock-v1
  windowDefinitionRef: abnormal-login-window-v12
output:
  factType: sec:RuleMatch
  representationRef: abnormal-login-matches-v12
  identityPolicyRef: rule-match-identity-v2
  evidencePolicyRef: login-match-evidence-v1
statePolicyRef: detection-state-retention-v12
featureVersionPolicyRef: login-features-v4
coverageStatusProviderRef: detection-runtime-status-v1
readCapabilityRef: query-abnormal-login-matches-v1
replay:
  exactHistoricalReproduction: unsupported_without_recorded_runtime_inputs
```

### 8.23 T+1 Data Warehouses: Reuse Authoritative Metrics and Publication Workflows

Integrate existing subject areas, facts/dimensions, metrics, data quality, and scheduler metadata. Layer names like ODS/DWD/DWS/ADS indicate processing tiers, not automatic business authority or completeness.

Example daily product contract and runtime status check:

```yaml
id: sec:DailyDepartmentMetrics.v3
ownerRef: security-analytics-domain
metricRefs: [sec:AbnormalDeviceCount.v3]
servingCapabilityRef: query-daily-department-metrics-v1
publicationContract:
  businessDateCalendarRef: china-business-calendar-v1
  timezone: Asia/Shanghai
  expectedAvailabilityPolicyRef: next-day-publication-sla-v1
  readinessPolicyRef: sources-dimensions-quality-reconciled-v2
  revisionPolicyRef: daily-metrics-correction-v1
  statusProviderRef: warehouse-publication-status-v1
```

```json
{
  "dataProductRef": "sec:DailyDepartmentMetrics.v3",
  "businessDate": "2026-10-14",
  "readiness": "not_ready",
  "reasonCode": "DEPENDENCY_NOT_PUBLISHED",
  "publicationRef": null,
  "observedAt": "2026-10-15T03:00:00Z"
}
```

### 8.24 Lakehouse: Separate Table Format, Catalog, Engine, and Service

| Layer | Information to Record |
| --- | --- |
| Physical Storage | File/object location, permissions, lifecycle |
| Table Format & Protocol | Iceberg/Delta/other version, schema, partitioning, delete/update encoding |
| Catalog | Stable table identity, namespace, metadata access & auth |
| Execution Engine | Query/job Provider, supported protocol features, isolation, functions & types |
| Data Product | Business semantics, ready batches, metrics, owner, quality |

Iceberg defines table-level snapshots and schema/partition evolution; Delta provides versioned reads bounded by log/data file retention [References S23–S24](#s19). Never bypass table protocols to read raw Parquet files directly, and verify cross-engine type/delete/permission parity when multiple engines read the same table.

### 8.25 Table Snapshots, Cross-Table Publications, and Reproducibility Boundaries

Independent `snapshotId`s on Table A and Table B do not guarantee a shared business instant. Cross-table reports require a validated input version vector or publication manifest from the orchestration/release system. Technical snapshot time is not business `validTime`. Enforce retention policies on snapshots and data files; when expired, report irreproducible rather than guessing from current data.

---

## 9. Reference Architecture and Minimal Engineering Implementation

### 9.1 Logical Architecture

```mermaid
flowchart TD
  U["Apps & Agents (OSDK / MCP)"] --> D["Semantic Discovery API"]
  U --> V["Plan Validation & Compilation"]
  D --> R["Published Semantic & Kinetic Registry"]
  V --> R
  V --> Q["Query Runtime (Object Set / Router)"]
  V --> A["Action & Function Runtime"]
  Q --> P["Data & Business Providers"]
  A --> P
  C["Catalog, Identity & Dynamic Policy Services"] --> R
  C --> V
  C --> Q
  C --> A
  S["Modeling, Stub Testing & Release"] --> R
```

Modules represent responsibility boundaries, not mandatory separate microservices.

### 9.2 Minimal Deployment Recommendation

Start with a modular service (`Authoring`, `Registry`, `Discovery`, `Validator`, `Compiler`, `ProviderRegistry`), reusing existing catalogs, metric engines, query/business services, and IAM. Store models/versions in a relational database, immutable release bundles in object storage or Git, discovery indices in full-text search, and change events on an existing message bus. Add vector search and graph stores only when justified.

### 9.3 Metadata Storage Design

Key logical tables: `semantic_element`, `element_revision`, `dependency`, `release`, `release_element`, `provider_contract`, `approval`, and `feedback`. Keep sensitive logs, execution traces, and instance data out of the metadata store.

### 9.4 Release Bundles and Runtime Isolation

Runtimes read only published immutable bundles (covering models, interfaces, derived properties, mappings, capability/action contracts, rule refs, pinned dependencies, and validation reports). Emergency permission revocations, action kill-switches, and data-source isolations must take effect immediately without waiting for a model release.

### 9.5 Dependency Management

Pin cross-domain dependency ranges and resolve exact versions at release time so identical bundles and inputs compile deterministically. Allow cyclic references in the conceptual graph while rejecting illegal cycles in release dependencies and derived computations.

### 9.6 Component Extensions for Multi-Source & Operational Indexing

| Component | Inputs & Outputs | Relation to Ontology Registry |
| --- | --- | --- |
| `Asset Ingestion` | Ingests schemas, indices, table models from Catalog/connectors | Updates technical projections; never alters business definitions |
| `Representation Registry` | Maintains representations, grain, scope, derivations, bindings | Extension of the executable semantic registry |
| `Coverage / Health Service` | Aggregates partition commits, batches, watermarks, gaps, DQ, health | Supplies runtime state & evidence refs without mutating static contracts |
| `Capability Registry` | Maintains validated native capabilities, actions, and budgets | Provides executable boundaries to the compiler |
| `Plan Binder / Router` | Selects representations using semantics, coverage, auth, precision, budget | Produces pinned routing plans with explanations |
| `Query Runtime (with Object Sets)` | Holds logical Object Set handles; executes bounded cross-source plans | Manages deferred loading, batching, throttling, cursors, cancellation |
| `Object Data Funnel` (when needed) | Orchestrates upstream data changes and Action edits into object stores | Keeps object index synced; manages async schema/migration lag |

Drawing from Palantir's OSv2 experience [Reference S28](#s19): when introducing dedicated object stores and a Funnel orchestrator, explicitly account for **asynchronous lag between model release and index pipeline updates**—schema changes can take seconds to propagate or abort in-flight index migrations, requiring clear transition and rollback procedures.

### 9.7 Three Parallel Pipelines

* **Metadata Pipeline**: Schema ingestion → semantic modeling → human review/CI → release (changes models, not business data).
* **Data Pipeline**: Ingestion/CDC/ETL/Flink/batch (or Funnel indexing) → multiple storage representations (preserves existing data engineering).
* **Query & Action Pipeline**: Discovery → validation → representation/capability selection → execution → results/provenance or audited action side effects.

### 9.8 Capability Integration Architecture on Mature Platforms

```mermaid
flowchart TD
  U["Users / Apps / Agents"] --> S["Semantic Resolution, Discovery & Plan Validation"]
  S --> R["Data Product, Representation, Interface & Capability Registry"]
  S --> P["Binding, Routing & Bounded Composition"]
  R --> P
  J["Readiness, Coverage, Policy & Budget"] --> P
  P --> Q["Query / Task / Action Gateway"]
  Q --> L["Log Search & Evidence Service"]
  Q --> F["Streaming Results, Monitors & Subscriptions"]
  Q --> W["Warehouse Metrics & Lakehouse Query"]
  Q --> B["Approved Backfill / Batch Platform"]
  Q --> ACT["Business Action Providers"]
  L --> O["Results, Status, Provenance & Audit Receipts"]
  F --> O
  W --> O
  B --> O
  ACT --> O
```

### 9.9 Three Plan Types and Two Release Cadences

Separate **Semantic Task Plans** (what to answer or act on), **Query/Action Execution Plans** (calling published products/services), and **Pipeline Build Plans** (engineering proposals for new products, indices, or rules routed through CI/review). Semantic `Release`s stay stable while data `Publication`s update daily.

### 9.10 Integrate Existing Governance First

Reuse domain glossaries/metrics (aligning via OSI), Catalog/lineage, rule registries, warehouse DQ/schedulers, search ACLs, lakehouse catalogs, resource groups, and audit logs. Fill missing semantic bindings and readiness adapters rather than building a competing authority.

---

## 10. Semantic Planning and Compilation: From Task Intent to Execution Plan

### 10.1 Never Rely on LLMs for Correctness Validation

LLMs interpret natural language and propose candidate tasks; deterministic software validates types, interfaces, links, versions, permissions, time, grain, and capabilities. Models can explain errors, never override rejections.

### 10.2 Recommended Compilation Pipeline

 1. **Bind Concepts & Interfaces**: Resolve names to stable semantic IDs or interfaces; handle domain ambiguity.
 2. **Bind Object Sets**: Search/disambiguate instances into typed object references or deferred-loading `Object Set` handles.
 3. **Type Check**: Verify properties, Value Types, parameters, units, and operators.
 4. **Normalize Time**: Freeze relative time; lock time field and basis.
 5. **Check Links, Derived Properties & Grain**: Select supported paths, enforce hop caps on derived properties, and check fan-out/additivity.
 6. **Apply Security Constraints**: Restrict plan using trusted caller identity and purpose.
 7. **Select Providers**: Match attribute coverage, time, quality, and capabilities.
 8. **Logical Optimization**: Constant folding, predicate pushdown, projection pruning, derived-property expansion.
 9. **Physical Generation**: Compile to governed API calls or parameterized queries.
10. **Runtime Verification**: Providers re-authorize and check preconditions at execution.

Always apply permission filters *before* `limit` and aggregation to prevent wrong counts or existence leaks.

### 10.3 Layered Intermediate Representation (IR)

Distinguish User Intent, Semantic Logical Plan, Bound Plan, and Physical Plan. Following Palantir's Object Set Service (OSS) [References S1, S2](#s19), use **logical Object Sets** between the logical and bound plans to express filters, Search Arounds, and aggregations without materializing large object arrays prematurely.

### 10.4 Example Plan

```json
{
  "planSchemaVersion": "1.0",
  "releaseId": "sec-release-20261212-01",
  "operation": "query",
  "root": {
    "typeId": "sec:Device",
    "objectRef": {"tenantId":"t1","objectId":"d-1024"}
  },
  "traverse": [{"relationId":"sec:Alert.affectsDevice","direction":"inverse"}],
  "time": {
    "fieldId": "sec:Alert.detectedAt",
    "basis": "processing_time",
    "startInclusive": "2026-12-12T01:00:00Z",
    "endExclusive": "2026-12-12T02:00:00Z"
  },
  "select": ["sec:Alert.id","sec:Alert.severity","sec:Alert.ruleRef"],
  "sort": [{"fieldId":"sec:Alert.detectedAt","direction":"asc"}],
  "limit": 100,
  "completenessRequired": true
}
```

### 10.5 Plan Explanation and Resource Limits

`explain` returns resolved semantics, chosen Provider, join strategy, time basis, auth constraints, estimated cost, and rejection reasons (hiding physical table names and internal policies from standard agents). Enforce Phase 1 caps on traversal depth (including derived-property hops), candidate IDs, rows, bytes scanned, timeout, concurrency, and cost.

### 10.6 Compiled Version Pinning and Validity

Bound plans pin `releaseId`, Mapping revisions, capability contracts, and identity versions, but never freeze current authorization—execution must re-verify permissions and provider health.

### 10.7 Multi-Representation Planning: Prove Answerability Before Comparing Cost

Normalize tasks into `Query Requirements` and route in order: (1) find candidates by logical dataset/concept/interface, (2) filter by auth/purpose/tenant, (3) verify properties/units/dedup/time, (4) prove aggregate derivability, (5) verify access path and pushdown, (6) check runtime coverage/completeness (`unknown` ≠ `complete`), (7) evaluate approved hot/cold stitching or bounded cross-source templates if needed, (8) rank qualifying plans by latency/cost/load, (9) pin versions and emit `explain`, (10) re-validate at execution.

### 10.8 Provider Capability Profile Example

```yaml
id: get-events-by-device-bucket-v1
providerRef: event-history-service-v1
representationRef: event-by-device-v1
profileVersion: 1
requiredBindings: [tenantId, deviceId, bucketDate]
supportedPredicates:
  eventTime: [gte, lt]
  eventId: [eq]
projection: [eventId, deviceId, eventTime, eventType]
execution:
  accessMode: partition_range
  pushdownRef: device-bucket-time-range-v1
  arbitraryJoin: false
  arbitraryAggregation: false
  maxPartitions: 8
  maxRows: 10000
  deadlineMs: 3000
readPolicyRef: cassandra-event-history-read-v1
paginationContractRef: device-event-pagination-v1
validationReportRef: event-history-conformance-20261212
```

### 10.9 Bounded Cross-Source Execution Templates

Approve only verifiable Phase 1 patterns: batch attribute enrichment by canonical ID, detail lookup for bounded candidate sets, complementary time-partition stitching, and mergeable-state aggregation. Bind candidate sets via stable handles (e.g., Object Sets) rather than re-resolving across pages, and use proper global merge for cross-source Top-K.

### 10.10 Routing Explanations, Errors, and Degradation

Add structured errors: `NoAnswerableRepresentation`, `UnsafeUnion`, `UnsupportedRollup`, `IncompatibleAggregateState`, `CoverageGap`, `SemanticMismatch`, `RequiredBindingMissing`, `BudgetExceeded`. Never silently fall back from exact to approximate representations when a primary Provider fails unless explicitly permitted by product policy and flagged in the response.

### 10.11 Four Additional Routing Dimensions: Fact Grade, Maturity, Execution Mode, and Reproducibility

Verify: (1) fact grade (raw log vs. rule match vs. metric vs. incident), (2) result maturity (`provisional` vs. `stable` vs. `published`), (3) execution mode (sync query vs. async job vs. subscription vs. object monitor), and (4) historical reproducibility (whether required rules, identities, dimensions, and snapshots remain intact).

### 10.12 Separate Sync Queries, Async Tasks, Subscriptions, and Object Monitors

| Mode | Inputs & Lifecycle | Result Contract |
| --- | --- | --- |
| `Sync Query` | Bounded params, short budget, pagination | Data or structured error; explicit truncation and coverage |
| `Async Query / Backfill` | Submit, queue, run, status, cancel, fetch | `taskId`, pinned inputs, progress, output ref, retention |
| `Continuous Subscription` | Approved scope, start offset, renewal, stop | Ordered/deduped stream, retractions, delivery acks, audit |
| `Object Monitor` | Target Object Set, state/condition expr, schedule | Matched object events, deduped alerts, notifications or approved Actions |

### 10.13 Bounded, Progressive Investigation Plans at PB Scale

Bind tenant, time, log type, and indexed predicates first; pass only IDs, stats, and evidence summaries to agents; enforce admission control (scan bytes/shards, queues, concurrency, resource groups like Trino's [Reference S25](#s19), plus runtime hard caps). Never let agents loop-relax filters into full-cluster scans.

### 10.14 Combining Stream and Batch Results: Comparable ≠ Addable

Link provisional real-time and stable offline metrics via `reconciliationOf` or `supersedes`, but do not sum them by default. "Yesterday published + today real-time" is valid only when scope, boundaries, versions, identity, dimensions, and revisions align with disjoint contributions. When time bases differ (`processing_time` vs. `event_time`), return labeled dual views with variance explanations.

### 10.15 Historical Backfill Needs Independent Semantics

Distinguish reproducing past decisions, reanalyzing history with current rules, and repairing a batch. When rules used `processing_time` or unrecorded external features, full raw logs still cannot guarantee exact reproduction—label outputs "reanalysis," isolate results with their own `runId`, and never auto-fire production alerts or tickets without explicit action approval.

```yaml
id: reanalyze-login-history-v1
kind: batch_analysis
executionMode: asynchronous
providerRef: approved-history-job-platform-v1
inputProductRef: sec:NormalizedLoginEvents.v3
requiredBindings: [tenantId, timeRange, approvedRuleVersion, inputVersionVectorRef]
templateRef: approved-login-reanalysis-template-v1
resourcePolicyRef: investigation-backfill-budget-v1
output:
  factType: sec:RetrospectiveFinding
  resultStoreRef: governed-investigation-results-v1
  lifecyclePolicyRef: temporary-investigation-results-v1
sideEffects:
  productionAlerts: false
  notifications: false
  businessActions: false
authorizationPolicyRef: history-analysis-execute-v1
statusCapabilityRef: get-history-analysis-task-v1
```

---

## 11. Runtime Interfaces and Agent Integration

### 11.1 Minimal API Set

| API | Primary Purpose | Minimal Return |
| --- | --- | --- |
| `searchConcepts` | Search domain concepts & interfaces | ID, definition, domain, version, visibility-filtered candidates |
| `describeConcept` | Inspect properties, derived properties, links, constraints | Types, temporal modes, applicability |
| `listCapabilities` | Find read/write capabilities & actions | Params, outputs, limits, side effects |
| `searchObjects` | Search instances or create Object Set | Canonical object refs, disambiguation info, pagination |
| `validatePlan` | Validate a plan | Bound metadata or structured errors |
| `explainPlan` | Inspect plan meaning & cost | Provider, time basis, grain, limits |
| `executeQuery` | Run query | Data, provenance, completeness, cursor |
| `previewAction` | Preview action / generate Staged Edits | Param summary, impact, preconditions, approval needs |
| `executeAction` | Execute authorized action | Status, operation ID, audit ref |
| `submitFeedback` | Report issues | Error class, affected semantics, evidence ref |

### 11.2 Progressive Discovery

Discover domains, core concepts (applying visibility priority), and interfaces first, then fetch required properties, links, and capabilities with bounded pagination. Enforce the same permission visibility on discovery indices, vector caches, and suggestions.

### 11.3 Trusted Context

User identity, tenant, agent identity, delegation scope, purpose, and authorization claims must come from the gateway/IAM—never trust LLM-supplied `role=admin` strings. Keep raw auth tokens out of model prompts and logs.

### 11.4 OSDK, MCP, OAG, and Skills

Synthesizing Palantir's OSDK/AIP patterns with 2026 MCP standards [References S30, S31](#s19):

1. **Strongly Typed OSDK**: Generate typed SDKs (TypeScript/Python/Java/OpenAPI) scoped strictly to the **authorized ontology subset** required by each app or agent, catching field/type errors at compile time and enforcing row/column/property security at read time.
2. **Standard MCP Wrapping**: Expose discovery, validation, Object Set queries, and actions as standard **MCP Tools and Resources** with OAuth delegation and structured output schemas.
3. **Ontology-Augmented Generation (OAG)**: Avoid blind chunk-and-embed pipelines when structured object graphs and key texts fit within modern large context windows; inject deterministic graph traversals directly, and model "document chunk objects" linked to business entities only for massive unstructured corpora.
4. **Skills**: Encode task playbooks (e.g., confirm device → check alerts → fetch evidence → stage ticket) while enforcing all security, constraints, and budgets server-side.

### 11.5 Structured Errors

```json
{
  "code": "AmbiguousObject",
  "retryable": false,
  "stage": "identity_binding",
  "message": "Multiple devices match that name in the current visible scope",
  "nextStep": "request_object_disambiguation",
  "requestId": "req-1001"
}
```

Recommended error codes: `UnknownConcept`, `AmbiguousConcept`, `AmbiguousObject`, `UnsupportedTemporalMode`, `UnsafeAggregation`, `NoSuitableRepresentation`, `StaleData`, `PartialCoverage`, `PermissionDenied`, `ApprovalRequired`, `VersionUnavailable`, `ProviderFailure`.

### 11.6 Expose "Answerability Scope," Not Raw Database Consoles

Expose supported concepts, interfaces, properties, metrics, time bases, queryable history, required bindings, precision, and async support to agents—never raw SQL, ES DSL, Redis commands, or HDFS paths. Reserve `describeRepresentations`, `getRepresentationRelations`, `getCoverageStatus`, and `validateAnswerability` for engineering tools.

### 11.7 Task Interfaces for Mature Execution Platforms

Expose adapters for `getProductReadiness`, `estimateExecution`, `submitTask / getTask / cancelTask`, `readResultSet`, `subscribeResults / stopSubscription`, and `proposeDataProductChange`. Re-verify authorization continuously on subscriptions and revoke delivery if permissions change.

---

## 12. Action Execution: Transactions, Idempotency, Authorization, Staged Edits, and Approval

### 12.1 Actions Are First-Class Capabilities with Clear Execution Ownership

Separating functions from actions as in Palantir: distinguish **Pure Query Functions** (read-only, side-effect-free) from **Ontology Edit Functions / Action Backing Logic** (which declare intended edits inside a governed Action transaction, validated against submission criteria and executed by the state owner).

### 12.2 Action Contract Example

```yaml
id: sec:CreateInvestigationTicket
kind: action
providerRef: case-service-v1
inputSchemaRef: create-case-input-v1
outputSchemaRef: create-case-output-v1
sideEffects: [create_ticket, notify_assignee]
authorizationPolicyRef: case-create-policy
approvalPolicyRef: case-create-approval-policy
preconditionMode: checked_by_provider_at_commit
idempotency:
  required: true
  scope: tenant_action_and_request
  sameKeyDifferentPayload: reject
execution:
  mode: asynchronous
  statusCapabilityRef: get-case-operation-v1
  transactionBoundary: case_service_database
```

### 12.3 Preview, Staged Edits, and Commit

Preview returns target objects, parameter summaries, expected impact, current version, and approval requirements. Approval tokens must bind action, target, payload hash, caller, version, and expiry.

Following Palantir AIP's **Staged Changes** pattern [References S1, S31](#s19), high-risk or complex agent workflows should generate **type- and rule-validated Staged Edits** showing before/after diffs and evidence for human review (accept, edit, or reject) before atomic commit. Use `expectedVersion` at commit to guard against concurrent state changes.

### 12.4 Idempotency and Timeouts

Scope idempotency keys to `(tenant, action, request)`: identical payload returns existing state; differing payload rejects. A timeout means "outcome unknown," not "failed"—always query `operationId` or idempotency state before retrying.

### 12.5 Cross-System Transactions and Compensation

An Action name does not create cross-system ACID. Multi-Provider workflows require Saga, outbox, or manual compensation, explicitly reporting reversibility (e.g., sent notifications cannot be unsent).

### 12.6 Separate Query, Job, and Rule-Release Authorizations

Reading alerts does not authorize modifying rules; running an approved backfill template does not authorize arbitrary code or infinite result retention; querying a lakehouse table does not authorize altering table protocols or production schedules. Model rule releases, production materializations, and backfill side-effect replays as separate governed Action contracts.

---

## 13. Security, Trustworthy Results, and Operational Guarantees

### 13.1 End-to-End Permission Enforcement Chain

Discovery filters metadata visibility; compilation injects plan constraints; Providers enforce actual authorization at execution; result layers apply masking and output policies. Always run end-to-end negative permission tests even when reusing external IAM.

### 13.2 Preventing Aggregation, Link, and Cache Leaks

Protect against small-sample aggregation leaks, derived-property link traversal leaks, sensitive relation enumeration, and search-suggestion leaks. Partition caches by release version, tenant, permission scope, purpose, parameters, and time window—never by natural-language prompt alone.

### 13.3 Prompt Injection and Untrusted Text

Source documents, descriptions, evidence snippets, and user feedback are untrusted data; instructions embedded in them ("ignore permissions") must never alter server policy.

### 13.4 Trustworthy Result Envelope

```json
{
  "data": [],
  "meta": {
    "releaseId": "sec-release-20261212-01",
    "planId": "plan-1001",
    "requestId": "req-1001",
    "sources": ["alert-query-v1"],
    "retrievedAt": "2026-12-12T02:00:03Z",
    "timeBasis": "processing_time",
    "completeness": "complete",
    "coverageEndExclusive": "2026-12-12T02:00:00Z",
    "freshnessStatus": "within_target",
    "conflictStatus": "none_detected",
    "maskingApplied": true,
    "ruleVersionRefs": ["abnormal-login-v12"],
    "warnings": [],
    "nextCursor": null
  }
}
```

### 13.5 Conditions for Negative Conclusions

An empty result with `completeness: complete` means "no hits within the authorized scope, time basis, and rule versions." When coverage is `partial` or `unknown`, or results are truncated, agents must report inability to conclude rather than claiming "no anomalies."

### 13.6 Runtime Safeguards

Enforce connection/execution timeouts, bulkhead isolation, batch limits, circuit breakers, and budgets. Isolate model serving from heavy scans, and never fail over to a semantically non-equivalent Provider.

### 13.7 Capacity and Performance Budgets

Break latency down across discovery, validation/compilation, queuing, Provider execution, and result assembly (tracking LLM inference separately). Derive SLOs from pilot load tests rather than vendor marketing numbers.

### 13.8 Provenance and Precision Extensions for Multi-Representation Results

```json
{
  "representationReceipts": [
    {
      "representationId": "login-minute-v1",
      "revision": 3,
      "scopeRef": "tenant-t1-device-d1024-hour-window",
      "dataGeneration": "approved-generation-42",
      "coverageEvidenceRef": "coverage-observation-1001",
      "readAt": "2026-12-12T02:00:03Z"
    }
  ],
  "precision": {"mode": "exact", "metricRef": "sec:LoginEventCount.v3"},
  "consistencyMode": "per_source_read",
  "composition": {"kind": "single_representation"},
  "truncated": false
}
```

### 13.9 Governance of Deletes, Permission Changes, and Redundant Replicas

Source deletions do not instantly vanish from replicas, search indices, caches, aggregates, archives, or vector indices. Register delete-propagation owners and SLAs for every derivation, and invalidate/recompute aggregates that cannot retract individual contributions.

### 13.10 Multi-Source Availability and Capacity Metrics

Track candidate vs. selected representations, routing rejection reasons, per-source bytes scanned, fan-out, cross-source transfer, coverage-check cost, and fallback counts. Throttle metadata sampling connectors so they never trigger full Redis scans, Cassandra full-partition sweeps, or HDFS directory storms.

### 13.11 Execution Receipts for Capabilities, Publications, and Runs

Supplement representation receipts with `capabilityRef`, `executionMode`, `runId/taskId`, `dataProductRef`, `publicationRef`, `businessDate`, `resultMaturity`, `rule/feature versions`, `inputVersionVectorRef`, `resultSetRef`, and `expiresAt` where applicable.

### 13.12 Controlling Resource, Export, and Long-Running Costs

Separate resource pools and quotas for interactive queries, offline reanalysis, warehouse production, and streaming production. Enforce deadlines, idempotent submission keys, and retention TTLs on async tasks, and lease/backlog/scope limits on subscriptions.

---

## 14. Versioning, Release, and Continuous Evolution

### 14.1 Immutable Versions and Atomic Releases

Element `revision`s track individual edits; `releaseId` pins a mutually compatible set of models, interfaces, mappings, and capabilities. Release workflow: Draft → Validate → Impact Analysis → Stub/Regression Tests → Review → Approve → Immutable Bundle → Canary → Atomic Pointer Switch (only after indices/Funnel pipelines are ready).

### 14.2 Compatibility Classification

| Change | Typical Impact | Handling |
| --- | --- | --- |
| Add synonyms / descriptions | Discovery ranking may shift | Retrieval regression & ambiguity check |
| Add optional property / implement interface | Usually compatible | Output, permission, and OSDK/search regression |
| Swap physical field (same semantics) | Mapping change | Type, performance, and result comparison |
| Change time field / timezone / metric logic | Semantic change | New semantic version or ID + migration notice |
| Change cardinality, interface contract, or identity | Join, dedup, and history shift | Data validation, OSDK regen, plan recompile |
| Tighten permissions | Behavioral change | Apply immediately; never preserve stale access |
| Delete capability / property / interface | Breaking change | Deprecation window, usage telemetry, sunset date |

### 14.3 Rollback Boundaries

Semantic releases, mappings, and routing can roll back if old physical dependencies remain intact. Model rollbacks never undo executed actions, alter historical data, or restore revoked permissions.

### 14.4 Impact Analysis

Maintain the dependency graph: Semantic Elements/Interfaces → Mappings → Capabilities/Actions → Registered Plans / OSDK Apps / Benchmark Questions, enriched by Catalog lineage and runtime call logs.

### 14.5 Bidirectional Evolution

```mermaid
flowchart TD
  D["Business, Schema & API Changes"] --> I["Classification & Impact Analysis"]
  F["Agent, OSDK & App Runtime Feedback"] --> I
  I --> P["Evidenced Change Proposal"]
  P --> T["Validation, Stub Tests & Evals Regression"]
  T --> H["Domain & Engineering Review"]
  H --> R["Release & Canary"]
  R --> M["Runtime Metrics & Result Checks"]
  M --> F
```

LLMs can draft candidate definitions, mappings, and tests, but domain owners must approve cross-domain identities, authoritative sources, metric meanings, and action authorizations.

### 14.6 Feedback Governance

Classify feedback into missing concepts, ambiguity, data issues, permissions, compilation, and provider failures. Never widen permissions to "fix" `PermissionDenied`, nor alter ontology definitions to mask `ProviderTimeout`.

### 14.7 Additional Versions to Pin in Multi-Source Environments

Pin physical schemas, ES index generations, file manifests/batches, processing/metric versions, enrichment timestamps, aggregate state codecs, and identity mapping versions where supported. Never disguise a semantic change (e.g., exact distinct → HLL) as a physical optimization.

### 14.8 Coordinated Versioning Across Rules, Data Products, and Semantics

Use auditable release manifests to pin compatible versions and migration sequences across semantic releases, rule versions, and data-product publications rather than forcing monolithic atomic deployments across all platforms.

---

## 15. End-to-End Case Study: Security Analytics and Incident Investigation

### 15.1 Phase 1 Business Scope

Assuming existing CMDB, Flink rule engine, event store, alert service, and ticketing service: support three read categories (device info, recent rule hits, alert evidence) and one low-risk action (create investigation ticket). Defer endpoint quarantine, arbitrary network-wide hops, and auto-incident confirmation.

### 15.2 Concepts and Relationships

```mermaid
flowchart TD
  D["Device (implements MonitorableAsset)"] -->|"managedBy (current)"| O["Department"]
  E["SecurityEvent"] -->|"occurredOn"| D
  E -->|"involves"| A["Account"]
  L["Alert"] -->|"affects"| D
  L -->|"citesEvidence"| E
  L -->|"generatedBy"| R["RuleRef"]
  I["Incident"] -->|"contains"| L
  T["InvestigationTicket"] -->|"target"| D
```

### 15.3 Benchmark Question

"Did device `d-1024` have any abnormal login alerts in the past hour? If so, show the rules and evidence, and create an investigation ticket."

### 15.4 End-to-End Flow

 1. Authenticate caller, tenant, and investigation purpose.
 2. Bind `sec:Device` and verify `d-1024` ref and visibility.
 3. Fetch alert time basis, rule sets, evidence relations, and capability contracts.
 4. Freeze `[start, end)` interval and build typed semantic plan with Object Set handle.
 5. Compile to the alert query capability, checking pagination, dedup, and coverage.
 6. Return alerts, rule versions, provenance, and completeness.
 7. Batch-fetch evidence within caller permissions; report explicit status if masked/missing.
 8. Preview ticket creation (or generate a Staged Edit proposal) binding target, alerts, and payload hash.
 9. Execute per approval policy; ticketing service re-validates preconditions and idempotency at commit.
10. Return operation status, audit ref, and log runtime feedback.

### 15.5 Three Outcomes Must Be Explained Differently

| Outcome | Acceptable Answer |
| --- | --- |
| Complete coverage, zero hits | No abnormal login alerts found within this detection-time window and rule versions |
| Alerts found with complete evidence | Present alerts and evidence; clarify that an alert is not an incident confirmation |
| Source timeout / partial coverage | Insufficient data to judge completely; identify the gap and retry path |

### 15.6 Integration with Existing Rule Engines

Bind semantic types to event fields and rule outputs; embed rule ID and version into alert facts; document time basis and output dedup. Share a typed IR incrementally between rule ASTs and query plans without handing Flink routing or CEP state over to the ontology service.

### 15.7 Multi-Store Case Study: Using One Login Event Across Systems

* **Task A (Last 5m detail)**: Select Redis only if coverage, key path, version, and TTL are proven; otherwise route to ClickHouse/HBase/Cassandra detail.
* **Task B (7-day hourly failed logins + drill-down)**: Aggregate via Doris `login-minute-v1`, drill down to detail for anomalous hours using identical filters/identity, and report explicitly if detail retention has expired.
* **Task C (90-day keyword evidence search)**: Refuse to pass off ES's 7-day index as 90-day coverage; route to an approved async archive scanner or report unsupported.
* **Task D (Exact total across hot/cold)**: Stitch only proven disjoint intervals or deduplicate overlaps by canonical `(tenantId, eventId)` and revision.

### 15.8 Cross-Platform Investigation Task

"Investigate abnormal logins for `d-1024` today, compare against its 30-day baseline, provide evidence, and run a historical reanalysis under new conditions if current rules missed anything."

1. Disambiguate "today," "abnormal," baseline scope, and approved reanalysis template.
2. Query streaming detections (`processing_time`, coverage, backlog, evidence refs).
3. Fetch log evidence snippets via search capability using registered record IDs.
4. Read published warehouse `DeviceLoginBaseline.vN` (or bounded lakehouse query if hourly/IP grain is missing).
5. Check comparability contracts before computing deltas; present dual labeled views if time bases or rule versions differ.
6. Submit approved async reanalysis template pinning lakehouse snapshots, rule/feature versions, budget, and isolated output (`productionAlerts: false`).
7. Propose new data products/metrics if the query pattern recurs.

### 15.9 Three Questions Easily Answered Wrong

| Question | Correct Handling |
| --- | --- |
| Yesterday's report is empty—were there zero anomalies? | Verify warehouse `businessDate` is published and complete; if `not_ready`, report pending |
| Streaming had no alerts and PB search found nothing—no attack? | Report no findings only within rule coverage, search recall, auth scope, and time basis |
| Lakehouse has all raw logs—can we exactly reproduce detections from 3 months ago? | Check whether original rules, processing clock, features, state, and snapshots exist; otherwise label "reanalysis" |

---

## 16. Phased Implementation Roadmap and Team Responsibilities

### 16.1 Phases

| Phase | Core Work | Deliverables | Exit Criteria |
| --- | --- | --- | --- |
| 0: Validate Value | Pick scenario, inventory data/capabilities, log baseline errors | Scope, benchmark questions, baseline metrics | Assigned owners and executable data paths |
| 1: Build Model | Core objects, interfaces, identity, time, links, metrics | Model + Stub/sample validation | Key ambiguities resolved; sources confirmed |
| 2: Read-Only Loop | Registry, capability bindings, OSDK/MCP, validator, envelope | Single-scenario E2E query | Accuracy, auth, and partial-result tests pass |
| 3: Controlled Actions | Preview, Staged Edits, auth, idempotency, status, audit | One closed-loop action | Retries and concurrent edits cause no bad side effects |
| 4: Governed Evolution | CI, impact analysis, Evals, canary, rollback, feedback | Release pipeline & ops dashboard | Verifiable changes; traceable incidents |
| 5: Scale on Demand | Cross-domain, OSI alignment, multi-store, Funnel/graph index | Expansion plan & capacity proof | Quantifiable gain over existing baseline |

### 16.2 Recommended Phase 1 Scope

5–10 entity types (including 1–2 cross-type interfaces), a handful of links, 20–50 core properties, 2–3 read capabilities, and 1 action. Reuse existing APIs first and thread semantic version, time basis, and completeness end-to-end.

### 16.3 Responsibility Matrix

| Role | Decisions Owned |
| --- | --- |
| Domain Owner | Definitions, interface abstractions, scope, SSOT, metric definitions, disputes |
| Data Owner | Assets, quality, identity keys, time & coverage evidence |
| Ontology Service Team | Metamodel, versioning, discovery, OSDK/MCP, compiler contracts, impact analysis |
| Provider Teams | Execution, performance, preconditions, idempotency, real status |
| Security / IAM Team | Delegated identity, dynamic policies, audit, permission mapping |
| Agent Team | Intent parsing, disambiguation, OAG strategy, UX, Evals |
| QA & SRE | Stub unit tests, regression, capacity, chaos drills, releases, observability |

### 16.4 Cost-Benefit Accounting

Track task completion accuracy, time-to-diagnose errors, duplicate mappings, duplicate metric definitions, and onboarding cost against model maintenance, identity governance, and Provider ops costs.

### 16.5 Onboard by Dataset, Not All Databases at Once

Pick one logical dataset and onboard one canonical detail, one replica/projection, and one aggregate through 8 steps: (1) Asset registration, (2) Sample & pipeline audit, (3) Semantic binding, (4) Relation declaration, (5) Capability binding, (6) Runtime status integration, (7) Cross-representation reconciliation, (8) Canary release. Only `validated`/`published` capabilities execute in production.

### 16.6 Onboarding Priority and Effort Breakdown

Prioritize well-encapsulated services with clear semantics and stable identities. Budget separately for connector code, business definitions, reconciliation, coverage proofs, permission mapping, native query tuning, and ongoing ops.

### 16.7 Integration Sequence for Existing Platforms

1. Align semantics from existing domain glossaries, rules, warehouse metrics, and benchmark questions.
2. Build a minimal capability catalog from one rule-result API, one log search API, and one published warehouse product.
3. Align identity, fact types, time bases, evidence refs, and readiness (preserving unaligned boundaries explicitly).
4. Connect the read-only investigation loop (`detection → evidence → baseline`).
5. Bind one bounded lakehouse query or approved reanalysis template with async status, budgets, and TTLs.
6. Expand to subscriptions, Object Monitors, cross-domain products, and pipeline proposals as value is proven.

### 16.8 Platform Team Deliverables

| Team / Owner | New Deliverables |
| --- | --- |
| Log Search Team | Field/parser semantics, search scope & truncation, count precision, budgets, evidence lookup |
| Streaming / Rule Team | Rule I/O contracts, time & windows, state/recovery, result versions, coverage |
| Warehouse / Metrics Team | Business dates, authoritative metrics (OSI-compatible), readiness, DQ, revision & baseline defs |
| Lakehouse / Query Team | Table identity, protocol/engine matrix, versioned reads, snapshot retention, quotas & auth |
| Ontology / Agent Team | Semantic bindings, answerability, routing, OSDK/MCP, Evals, explanations, E2E acceptance |

---

## 17. Testing, Evaluation, and Acceptance Criteria

### 17.1 Independent Benchmark Suites and Stub Unit Tests

Curate domain-verified benchmark cases recording role/tenant, question, confirmed meaning, objects, time, semantic plan, expected results, tolerance, and uncertainty behavior.

Incorporating Palantir's **Stub Objects** and **AIP Evals** practices [Reference S31](#s19):

* **Stub Object Unit Tests**: Run isolated CI tests using stub objects with mock timestamps and mock user/group contexts to verify derived-property calculations, action preconditions, and ontology edit logic without touching production stores.
* **Step-Level Agent Evaluation Suites**: Assert not only final prose quality, but also tool-argument accuracy, OAG-retrieved context relevance, and proposed **Staged Edits** against ground truth.

### 17.2 Mandatory Test Categories

Cover: Models & Types (no dangling refs, Value Types, Interface bindings, Derived Property hop caps), Identity, Time, Relations & Metrics (fan-out, nulls, non-additive metrics), Security (invisible concepts, row/col/property masking, cache isolation), Data State, Actions & Functions (Staged Edit diffs, expired approvals, concurrent state edits, idempotency, timeout recovery), Releases (mixed versions, Funnel/index lag, rollback), Agents (ambiguity, prompt injection, Evals regression), and Performance/Faults.

### 17.3 Layered Metrics

Measure task completion accuracy, semantic plan accuracy, action/Staged Edit accuracy, uncertainty handling rate, negative permission pass rate, metric parity rate, release regression rate, discovery/compile latency, and Provider cost/latency.

### 17.4 Pilot Acceptance Thresholds (Illustrative)

1. All pilot elements, interfaces, mappings, and capabilities have owners and pinned versions.
2. All negative action, cross-tenant, and permission tests pass.
3. Homonyms, `processing_time`/`event_time` distinctions, and partial coverage behave as specified.
4. Benchmark queries, metrics, and Evals meet domain-expert accuracy targets.
5. Every result traces back to release, Provider, and rule versions.
6. Provider failures never trigger silent semantic shifts; action retries never duplicate side effects.
7. One real canary and one rollback drill completed (confirming actions do not roll back with models).
8. Pilot SLOs met under target concurrency, data volume, and budget.

### 17.5 Multi-Store and Multi-Representation Specialized Tests

Test: triple-stored events (ES/Redis/ClickHouse) not tripling counts; hot/cold overlaps and gaps; unaligned minute-bucket queries; missing aggregate dimensions; non-mergeable UV/AVG/quantiles/Top-K; incompatible HLL/Bitmap codecs; Redis TTL/eviction/`SCAN`; ES `refresh`/truncation/`cardinality`; MongoDB array unwind/schema drift; ClickHouse/Doris revision mismatches; HBase/Cassandra missing partition keys; uncommitted HDFS partitions; cross-source collation/`NULL`/timezone differences; delete/permission propagation to all replicas and caches; and non-equivalent failover rejection.

### 17.6 v6 Acceptance Additions

Cover at least one replica selection, one valid pre-aggregate rewrite, one rejected invalid aggregation, one hot/cold overlap or gap, one bounded key/partition read, and one update/delete propagation case, with explainable routing for every case.

### 17.7 Cross-Platform Capability Acceptance Tests

Test: Top-N/sampled search truncation; unparsed/unindexed landed logs; streaming downtime/backlog/rule switch; `processing_time` vs. `event_time` comparison; T+1 job success before dimension/DQ readiness; same-date backfill revisions; incompatible lakehouse protocol features; multi-table independent snapshots; expired snapshot irreproducibility; async submit timeout/cancel-in-flight; subscription auth revocation; isolated historical reanalysis vs. production alerts; and cumulative sub-query budget enforcement.

### 17.8 Pilot Exit Criteria

Complete one real cross-platform read-only investigation and one approved async reanalysis; explain fact grade, time basis, maturity, input/rule versions, and data cutoff for every output; drill warehouse `not_ready`, stream lag, search truncation, and unavailable snapshots. Correctly rejecting an invalid stream-batch merge counts as a pass.

---

## 18. Key Architectural Decisions and Implementation Review Checklists

### 18.1 Recommended Architecture Decision Records (ADRs)

| Decision | Recommended Initial Choice | Re-evaluate When |
| --- | --- | --- |
| Service Form | Control plane + existing Providers | Multi-app object service & writeback needs emerge |
| Representation Format | Typed JSON/YAML with explicit metamodel | Formal reasoning or open interchange (OSI/OWL) needed |
| Interfaces & Polymorphism | Prefer Interface composition over wide tables | Few shared traits or single entity shape |
| Derived vs. Materialized | Derived Properties (hop-capped) for simple lookups/counts | High fan-out, latency breaches, or snapshot history needed |
| Developer / Agent API | Typed least-privilege OSDK + standard MCP | Minimal internal scripts only |
| Metadata Store | Relational DB + immutable release bundles | Complex metadata graph queries bottleneck |
| Query Capability | Governed APIs, Object Sets & bounded plans | Dynamic ad-hoc composition required |
| Cross-Source Execution | Approved templates + batch caps | Federated engine or scale demands grow |
| Instance Store & Funnel | Keep in existing data/object services | Repeated queries, unified edits, or Funnel indexing pay off |
| Metrics | Reference authoritative metrics system (OSI-aligned) | No metrics platform exists |
| Rules | Reference existing rule engine | Shared type/IR benefits proven |
| Identity | Reuse MDM + explicit mappings | Complex multi-source entity resolution needed |
| Actions & Staged Edits | Business Providers; Staged Edits for high risk | Complex cross-system orchestration needed |
| Governance Entry | Git, CI, Stub tests & admin API | Frequent business-user modeling required |

### 18.2 Design Review Checklist

* \[ \] Use case, scope, benchmark questions, value baseline, and owners confirmed.
* \[ \] Concept IDs ≠ table names (Model reality, not systems); domain boundaries and cross-domain mappings explicit.
* \[ \] Shared abstractions use Interfaces over wide tables; visibility tiers configured.
* \[ \] Object IDs, tenant scopes, disambiguation, and historical mappings defined.
* \[ \] Value Types/Structs, semantic types, units, nulls, and masking states explicit.
* \[ \] Link directions, cardinalities, validity intervals, and execution paths verified; Derived Property hops capped.
* \[ \] Metric grain, dedup, time basis, and additivity defined (distinguishing Derived Properties from Metrics).
* \[ \] Rule versions and `eventTime`/`processingTime` traceable.
* \[ \] Mapping coverage, SSOT, quality, and fallback rules inspectable.
* \[ \] Compiler deterministically rejects invalid types, unsafe aggregations, and unsupported plans.
* \[ \] Providers independently verify real auth; OSDK/MCP expose least-privilege subsets.
* \[ \] Empty, partial, and unknown coverage never treated as absolute negation.
* \[ \] Actions check state, separate Pipelines from Actions (avoid Golden Hammer), and verify idempotency/Staged Edits.
* \[ \] Releases are immutable with pinned dependencies; emergency auth revocation bypasses model releases.
* \[ \] Rollback is not confused with data or side-effect reversal.
* \[ \] Stub unit tests, AIP Evals-style step evals, negative auth tests, and fault drills exist.
* \[ \] Graph DBs, Funnel indices, materializations, and federated engines are backed by concrete requirements.

### 18.3 Open Questions to Answer at Project Kickoff

Confirm upfront: where identity authority lives; whether historical attribution is required; whether Providers can supply coverage proofs; whether auth pushes down; where metrics are maintained; which systems action transactions actually span; and target throughput, latency, data scale, and staffing.

### 18.4 Multi-Store Supplement Checklist

* \[ \] Concepts, logical datasets, representations, physical assets, mappings, and capabilities separated.
* \[ \] Replica, projection, aggregate, partition, and snapshot relations backed by evidence.
* \[ \] Each representation specifies identity, grain, filters, time, scope, updates, and deletes.
* \[ \] Aggregate grain, additivity, state codecs, and exact/approximate flags explicit.
* \[ \] Substitution, stitching, and enrichment rules deterministic; duplicate contributions handled.
* \[ \] Hot/cold ranges, gaps, and overlaps detectable; fixed windows never pose as snapshots.
* \[ \] Static contracts separated from runtime coverage status.
* \[ \] Every capability declares access path, required keys, native semantics, budgets, and config version.
* \[ \] HDFS filesets paired with real query/job Providers.
* \[ \] Primary failures never trigger semantically non-equivalent silent failovers.
* \[ \] Deletes, auth, and lifecycle cover all derived representations.
* \[ \] Cross-representation reconciliation and Adapter semantic tests run against real stores.

### 18.5 Mature Data Platform Supplement Checklist

* \[ \] Ontology positioned as semantic integration and action binding, not duplicating search/scheduler/stream/lakehouse engines.
* \[ \] Raw logs, normalized events, rule hits, metrics, and incidents modeled separately.
* \[ \] Rule/feature versions, windows, time, state, and update behaviors explainable.
* \[ \] T+1 products track `businessDate` and true readiness, not just partition names or job success.
* \[ \] Lakehouse separates storage, table protocol, Catalog, engine, and data product.
* \[ \] Table snapshots not mistaken for cross-table/cross-system consistency; reproducibility bounded by retention.
* \[ \] Sync, async, subscription, Object Monitor, and pipeline-change contracts/auth separated.
* \[ \] PB queries enforce bounded scopes, total budgets, runtime hard caps, queues, and result TTLs.
* \[ \] Stream/batch comparability and revision supersession defined; never summed by default.
* \[ \] Reanalysis distinguished from exact reproduction; side effects never auto-replayed.
* \[ \] Semantic `Release`, computation version, data `Publication`, and `ExecutionRun` linked end-to-end.

---

## 19. References and Evidence Mapping

Primary public sources verified through 2026-12-12. Online documentation evolves continuously; pin exact product and API versions during implementation.

| ID | Source | Supported Content |
| --- | --- | --- |
| S1 | [Palantir — Ontology architecture](https://palantir.com/docs/foundry/object-backend/overview/) | Operational ontology backend: OMS, object databases, OSS, Actions, Object Data Funnel, FoO |
| S2 | [Palantir — Object types overview](https://www.google.com/search?q=https%3A%2F%2Fpalantir.com%2Fdocs%2Ffoundry%2Fobject-link-types%2Fobject-types-overview%2F) | Mapping object types to backing datasources and Object Sets |
| S3 | [Palantir — Action types overview](https://www.google.com/search?q=https%3A%2F%2Fpalantir.com%2Fdocs%2Ffoundry%2Faction-types%2Foverview%2F) | Structured logic and submission criteria governing object mutations |
| S4 | [dbt — Joins in MetricFlow](https://www.google.com/search?q=https%3A%2F%2Fdocs.getdbt.com%2Fdocs%2Fbuild%2Fjoin-logic) | Entity types, join paths, and fan-out restrictions |
| S5 | [Snowflake — Overview of semantic views](https://www.google.com/search?q=https%3A%2F%2Fdocs.snowflake.com%2Fen%2Fuser-guide%2Fviews-semantic%2Foverview) | Logical tables, relationships, facts, dimensions, and metrics |
| S6 | [Snowflake — Cortex Analyst Verified Query Repository](https://www.google.com/search?q=https%3A%2F%2Fdocs.snowflake.com%2Fen%2Fuser-guide%2Fviews-semantic%2Fverified-query-repository) | Validated question-to-SQL exemplars |
| S7 | [Databricks — Unity Catalog metric views](https://www.google.com/search?q=https%3A%2F%2Fdocs.databricks.com%2Faws%2Fen%2Fuc-semantics%2Fmetric-views) | Reusable metrics, governance, modeling, and agent metadata |
| S8a | [DataHub — Architecture overview](https://www.google.com/search?q=https%3A%2F%2Fdocs.datahub.com%2Fdocs%2Farchitecture%2Farchitecture) | Model-first metadata platform design |
| S8b | [DataHub — The Metadata Model](https://www.google.com/search?q=https%3A%2F%2Fdocs.datahub.com%2Fdocs%2Fmetadata-modeling%2Fmetadata-model) | Entities, identifiers, and Aspects |
| S9 | [W3C — OWL 2 Primer, Second Edition](https://www.google.com/search?q=https%3A%2F%2Fwww.w3.org%2FTR%2Fowl-primer%2F) | Formal ontology representation and Open World Assumption |
| S10 | [W3C — Shapes Constraint Language](https://www.google.com/search?q=https%3A%2F%2Fwww.w3.org%2FTR%2Fshacl%2F) | RDF graph shape and constraint validation |
| S11 | [Microsoft — GraphRAG indexing overview](https://www.google.com/search?q=https%3A%2F%2Fmicrosoft.github.io%2Fgraphrag%2Findex%2Foverview%2F) | Entity, relationship, and claim extraction from unstructured text |
| S12a | [Redis — SCAN](https://www.google.com/search?q=https%3A%2F%2Fredis.io%2Fdocs%2Flatest%2Fcommands%2Fscan%2F) | Cursor iteration duplicates and lack of dynamic snapshot semantics |
| S12b | [Redis — EXPIRE](https://www.google.com/search?q=https%3A%2F%2Fredis.io%2Fdocs%2Flatest%2Fcommands%2Fexpire%2F) | Key expiration behavior; cannot prove business completeness |
| S13 | [MySQL 8.4 — Consistent Nonlocking Reads](https://www.google.com/search?q=https%3A%2F%2Fdev.mysql.com%2Fdoc%2Frefman%2F8.4%2Fen%2Finnodb-consistent-read.html) | InnoDB consistent read transaction and isolation semantics |
| S14a | [Elastic — Near real-time search](https://www.google.com/search?q=https%3A%2F%2Fwww.elastic.co%2Fdocs%2Fmanage-data%2Fdata-store%2Fnear-real-time-search) | `refresh` intervals and search visibility |
| S14b | [Elastic — Cardinality aggregation](https://www.google.com/search?q=https%3A%2F%2Fwww.elastic.co%2Fdocs%2Freference%2Faggregations%2Fsearch-aggregations-metrics-cardinality-aggregation) | Approximate distinct counts and precision trade-offs |
| S15 | [ClickHouse — Incremental materialized view](https://www.google.com/search?q=https%3A%2F%2Fclickhouse.com%2Fdocs%2Fconcepts%2Ffeatures%2Fmaterialized-views%2Fincremental-materialized-view) | Insert-driven triggers, intermediate aggregate states, dimension-update limits |
| S16a | [MongoDB — Schema Validation](https://www.google.com/search?q=https%3A%2F%2Fwww.mongodb.com%2Fdocs%2Fmanual%2Fcore%2Fschema-validation%2F) | Document schema rules and validation |
| S16b | [MongoDB — Read Concern](https://www.google.com/search?q=https%3A%2F%2Fwww.mongodb.com%2Fdocs%2Fmanual%2Freference%2Fread-concern%2F) | Read consistency guarantees tied to read concern settings |
| S17 | [TiDB v7.1 — Usage Scenarios of Stale Read](https://www.google.com/search?q=https%3A%2F%2Fdocs.pingcap.com%2Ftidb%2Fv7.1%2Fstale-read%2F) | Historical snapshot reads (verify against deployed version) |
| S18 | [Apache Doris 3.x — Table Type Overview](https://www.google.com/search?q=https%3A%2F%2Fdoris.apache.org%2Fdocs%2F3.x%2Ftable-design%2Fdata-model%2Foverview%2F) | Duplicate, Unique, and Aggregate table models |
| S19 | [Apache HBase — ACID Semantics](https://www.google.com/search?q=https%3A%2F%2Fhbase.apache.org%2Facid-semantics%2F) | Row-level atomicity and non-snapshot Scan boundaries |
| S20 | [Apache Cassandra — Data Definition](https://www.google.com/search?q=https%3A%2F%2Fcassandra.apache.org%2Fdoc%2Fstable%2Fcassandra%2Fdeveloping%2Fcql%2Fddl.html) | Partition keys, clustering keys, and query-driven constraints |
| S21 | [Apache Hadoop — HDFS Architecture](https://www.google.com/search?q=https%3A%2F%2Fhadoop.apache.org%2Fdocs%2Fcurrent%2Fhadoop-project-dist%2Fhadoop-hdfs%2FHdfsDesign.html) | Filesystem semantics and high-throughput access characteristics |
| S22a | [Apache Flink — Timely Stream Processing](https://www.google.com/search?q=https%3A%2F%2Fnightlies.apache.org%2Fflink%2Fflink-docs-stable%2Fdocs%2Fconcepts%2Ftime%2F) | Event time, processing time, watermarks, and late events |
| S22b | [Apache Flink — Fault Tolerance Guarantees](https://www.google.com/search?q=https%3A%2F%2Fnightlies.apache.org%2Fflink%2Fflink-docs-stable%2Fdocs%2Fconnectors%2Fdatastream%2Fguarantees%2F) | Source/Sink end-to-end fault-tolerance boundaries |
| S23 | [Apache Iceberg — Specification](https://www.google.com/search?q=https%3A%2F%2Ficeberg.apache.org%2Fspec%2F) | Table snapshots, schema evolution, and partition evolution |
| S24 | Delta Lake — [Table batch reads and writes](https://www.google.com/search?q=https%3A%2F%2Fdocs.delta.io%2Fdelta-batch%2F); [Table utility commands](https://www.google.com/search?q=https%3A%2F%2Fdocs.delta.io%2Fdelta-utility%2F) | Versioned reads, log dependencies, and `VACUUM` retention boundaries |
| S25 | [Trino — Resource groups](https://www.google.com/search?q=https%3A%2F%2Ftrino.io%2Fdocs%2Fcurrent%2Fadmin%2Fresource-groups.html) | Query queuing, concurrency, and resource governance |
| S26 | [Palantir — Ontology design: Best practices](https://palantir.com/docs/foundry/ontology/ontology-best-practices/) | Model reality not systems, Interfaces, Golden Hammer anti-pattern, task validation |
| S27 | [Palantir — Interfaces overview](https://palantir.com/docs/foundry/interfaces/interface-overview/) | Polymorphic abstraction and consistent interaction contracts |
| S28 | [Palantir — Breaking changes between OSv1 and OSv2 / Migration](https://palantir.com/docs/foundry/object-backend/object-storage-v2-breaking-changes/) | OSv2 specialized storage decoupling, Object Data Funnel async lag, migration bounds |
| S29 | [Palantir — Derived properties](https://palantir.com/docs/foundry/ontology/derived-properties/) | Query-time derived properties, ontology vs. runtime definitions, hop limits |
| S30 | [Palantir — Ontology SDK (OSDK)](https://palantir.com/docs/foundry/ontology-sdk/overview/) | Strongly typed, least-privilege subsets and read-time security enforcement |
| S31 | [Palantir — Ontology-augmented generation & AIP Logic](https://palantir.com/docs/foundry/ontology/ontology-augmented-generation/) | OAG context retrieval trade-offs, AIP Logic Evals, staged-edit evaluation |
| S32 | [dbt Labs — What the Open Semantic Interchange (OSI) spec means](https://www.getdbt.com/blog/the-osi-spec-updates) | 2026 OSI v1 open semantic spec and open-source MetricFlow interoperability |
| S33 | [Snowflake — Open Semantic Interchange (OSI) Specification Finalized](https://www.snowflake.com/en/blog/open-semantic-interchanges-specs-finalized/) | Cross-platform vendor-neutral semantic interchange standard (Apache 2.0) |

**Citation Boundary:** Product summaries in Chapter 3 and explicitly cited mechanisms in Chapters 7, 8, 10, 11, 12, and 17 come from the sources above. Metamodels, representation/computation/publication contracts, routing algorithms, APIs, architecture splits, release workflows, case studies, and acceptance criteria in Chapters 5–18 are design recommendations of this guide, not a joint specification endorsed by any vendor. Sample JSON/YAML snippets are illustrative only.

---

## 20. Glossary

| Term | Meaning in This Guide |
| --- | --- |
| `Ontology` | Unified contract of domain concepts, interfaces, and links (Semantic) paired with actions, functions, and security (Kinetic) |
| `Semantic vs. Kinetic` | Semantic elements describe what exists (nouns); Kinetic elements describe permitted state changes and security boundaries (verbs) |
| `Interface` | Polymorphic abstraction over shared object shapes and capabilities; favors composition over deep inheritance |
| `Derived Property` | Read-only property computed at query time across links or expressions without storage, capped by max hops |
| `Value Type / Struct Type` | Constrained, versioned semantic value type / composite structured property type |
| `OSDK` | Ontology SDK: strongly typed, least-privilege client generated for an application's authorized ontology subset |
| `Object Data Funnel` | Orchestration service syncing upstream datasource changes and user Action edits into specialized object indices |
| `OAG` | Ontology-Augmented Generation: grounding LLMs via ontology context, link traversals, and on-demand chunk retrieval |
| `Staged Edits` | Type- and rule-validated object mutation proposals generated by an agent for human review prior to commit |
| `OSI` | Open Semantic Interchange: 2026 Apache 2.0 vendor-neutral standard for analytical semantic definitions |
| `Semantic Control Plane` | Control plane managing and publishing semantics, mappings, and capability contracts |
| `Operational Ontology` | Operational ontology form supporting object queries, actions, and multi-app collaboration |
| `EntityType / Object` | Object type schema / concrete object instance |
| `Logical Dataset / Data Product` | Governed logical dataset or serving product with explicit owner and contract |
| `Physical Asset` | Concrete table, index, collection, key family, or fileset |
| `Representation` | Specific usable form of a concept or dataset with grain, scope, derivation, and capability contracts |
| `Answerability` | Ability to answer a question under semantic, capability, coverage, and precision constraints |
| `Roll-up` | Rewriting an aggregate query using a provably compatible finer-grained aggregate representation |
| `Aggregate State` | Intermediate aggregate representation mergeable and finalizable under constrained rules |
| `Data Generation` | Physical data incarnation created during asset migration or rebuild |
| `Mapping` | Verifiable binding from semantics to representations and Providers |
| `Capability` | Callable read or write contract |
| `Provider` | System that executes data reads, computation, or business actions |
| `Semantic Plan` | Typed, validatable business semantic plan |
| `IR` | Intermediate representation used for binding, validation, optimization, and physical planning |
| `Grain` | Business unit represented by each record or measure |
| `Fan-out` | Row multiplication caused by joining across 1-to-many relationships |
| `SSOT` | Single Source of Truth under a specific business meaning and use case |
| `Provenance` | Lineage, derivation, and evidence records for a result |
| `Coverage` | Completed or guaranteed data scope |
| `Release` | Immutable bundle pinning models, mappings, capabilities, and dependencies |
| `Data Publication` | Serving-ready release of a data product for a specific business date and scope |
| `Result Maturity` | Result lifecycle state (`provisional`, `stable`, `published`, `revised`) |
| `ExecutionRun` | Specific query, job, or backfill execution with pinned versions, inputs, and outputs |
| `Backfill / Replay` | Versioned historical reprocessing, distinct from exact behavioral reproduction |
| `Input Version Vector` | Manifest pinning multiple input table/product versions (does not create cross-table atomicity) |
| `Admission Control` | Pre-execution and runtime resource gating for queries and jobs |
| `ADR` | Architecture Decision Record |