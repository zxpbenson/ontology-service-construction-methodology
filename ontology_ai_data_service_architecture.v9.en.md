# Building an Enterprise Ontology Service

**v9 · 2026-12-15 · English edition**  

From business meaning to executable contracts. For domain owners, architects, data engineers, application developers and agent teams familiar with relational databases, HTTP APIs and basic stream processing.

An analyst sees an empty alert list for device d-1024. Can the team close the investigation? Which clock did the query use? Had detection reached the end of the interval? Which alerts could the analyst see? Who can close the case? Even with a correct answer, another analyst may take ownership before the change commits. This guide follows those decisions from domain definitions through execution and recovery.

Chapters 1–4 establish scope, 5–8 define facts, 9–14 describe execution and change management, and 15–18 cover pilot delivery and verification. Examples use hypothetical values. Interfaces, state names and snippets are reference designs. The English text consolidates repeated explanations while retaining the numbered sections, contracts and worked examples.

## Contents

**Scope**

- [1. Goals and revision history](#s1)
- [2. Concepts, models and services](#s2)
- [3. Lessons from public implementations](#s3)
- [4. Choosing the operating model](#s4)

**Domain and data**

- [5. Domain modeling](#s5)
- [6. Object identity](#s6)
- [7. Time, facts and evidence](#s7)
- [8. Heterogeneous assets, representations and mappings](#s8)

**Execution and governance**

- [9. Reference architecture and minimum implementation](#s9)
- [10. From intent to an executable plan](#s10)
- [11. Runtime APIs and agent integration](#s11)
- [12. Actions, transactions and approval](#s12)
- [13. Security, reliable answers and operations](#s13)
- [14. Releases and evolution](#s14)

**Pilot and acceptance**

- [15. Worked investigation](#s15)
- [16. Delivery and ownership](#s16)
- [17. Testing and acceptance](#s17)
- [18. Decisions and review](#s18)

**References**

- [19. Sources and scope of evidence](#s19)
- [20. Glossary](#s20)

<a id="s1"></a>

## 1. Goals and revision history

### 1.1 What to deliver

Applications and agents need stable business terms to discover data, follow relationships, choose operations and explain outcomes. Deliver an owned, versioned domain model, validated identity and time rules, typed links and measures, executable mappings, deterministic plan validation, enforcement at the point of use, reference questions with expected plans and results, and an auditable release path. A last-hour alert query is useful only when its device, clock, rule set, visibility and interpretation of zero are known.

### 1.2 Conceptual corrections in v5

Separate business meaning from physical layout. A thin control plane works when capable services already exist. An operational object service also needs indexing, edits and application support. Classes, properties, links and instances alone leave identity, events, time and effects undefined. A graph database is optional. Version mapping and capability contracts separately, expose metadata progressively and turn both upstream change and user feedback into reviewed proposals.

### 1.3 Evidence and assumptions

Public sources in Chapter 19 describe particular implementations. The registry, compiler, routing tests and rollout proposed here are design choices. Validate latency, concurrency, policy coverage and recovery on the intended deployment. A sample contract demonstrates a requirement without establishing that any provider satisfies it.

### 1.4 Multiple representations in v6

A single login may appear in a cache, a search document, a detail table and an archive, and contribute to a minute count. Register what each copy retains, its population and its refresh path. Prove that it can answer the request before comparing cost. Count business events by identity, never by counting stores.

### 1.5 Reusing platforms in v7

Keep petabyte search, stream processing, next-day warehouse publication and lakehouse jobs under their current owners. Describe their clocks, evidence, status, operation modes and limits. Production rule deployment and historical reanalysis require different privileges and result types.

### 1.6 Changes from v8 to v9

V8 introduced Foundry objects, interfaces, actions and AIP evaluation. V9 tracks four independently observable milestones — model publication, data readiness, business commit and external confirmation. Chapters 3, 9 and 12 explain their boundaries. Chapters 15 and 17 share a fixture. See S39 for the project formerly called OSI.

<a id="s2"></a>

## 2. Concepts, models and services

### 2.1 An engineering definition

An ontology makes domain concepts, properties, relationships and constraints explicit. An operational model pairs semantics, which describe entities and relationships, with kinetics, which describe behavior and its controls [S1, S26](#s19). A login is an event involving an Account and a Device. A rule can emit an Alert. Investigators may associate several alerts with an Incident. Opening a ticket is a controlled state change. Putting these records in one table does not give them one meaning.

### 2.2 Three levels

The conceptual model defines what a device means and when ownership holds. The executable model assigns IDs, types, mappings and permitted operations. The service versions those definitions, binds plans, applies policy and records evidence. A conceptual link becomes traversable only after a provider implements its direction, time semantics and access policy.

### 2.3 Neighboring systems

A schema describes shape. A catalog identifies assets, and lineage explains derivation. Master data management resolves identities. A knowledge graph can organize facts around a formal ontology or extracted relationships with weaker guarantees. A metric layer defines dimensions, grains and aggregations. A rule engine evaluates predicates and maintains state. REST, MCP and generated clients expose capabilities. Workflow instructions guide the agent while providers enforce constraints.

### 2.4 Reasoning and validation

Under open-world reasoning, a missing fact need not be false [S9](#s19). Shape constraints can test an RDF graph for required properties and cardinality [S10](#s19). Deployment checks can reject unresolved mappings. Only transactional enforcement can protect a changing invariant at commit. Choose the mechanism by the claim being made. A missing ownership link in a partial index cannot prove a device is unassigned.

<a id="s3"></a>

## 3. Lessons from public implementations

### 3.1 Palantir Foundry and AIP read and write paths

An object type identifies keys and properties. Link types describe navigable business relationships. An Object Set can represent all active devices managed by department D. Filter it, follow links to alerts or aggregate it before requesting values. The length of a ten-row page cannot establish the full count [S1, S2, S27](#s19).

The Ontology Metadata Service (OMS) manages definitions. Object Data Funnel coordinates source changes and edits. Object Storage v2 (OSv2) serves object data and Object Set Service (OSS) handles set queries. Metadata, indexes and returned data have distinct lifecycles. Component names provide no synchronization SLA or mandatory process layout [S1, S28, S34](#s19).

An Action Type combines inputs, submission criteria and change logic. Functions can supply computations. Actions may edit objects and links or call an external service. Determine isolation, call order and projection progress independently [S3, S35, S36](#s19).

Applications can consume typed Ontology SDK (OSDK) interfaces. Ontology-Augmented Generation (OAG) can ground an agent in related evidence. Restrict by identity, validity and authorization before selecting whole documents or passages. Evaluate retrieval, proposed edits, commits and outcomes separately [S30, S31, S37, S38](#s19). Use pipelines for regular bulk reassignment and accountable actions for individual corrections. Section 9.11 reconciles the two paths [S26, S45](#s19).

### 3.2 MetricFlow and join safety

MetricFlow uses entity relationships to constrain joins [S4, S32](#s19). If one alert references three events, summing an alert-level value after joining events triples it. Aggregate at the alert grain first or use a validated semijoin for existence. A distinct count fixes only measures whose unit is that distinct key.

### 3.3 Snowflake semantic views and verified queries

Semantic views describe logical tables, relationships, facts, dimensions and metrics. A verified query repository pairs reviewed questions with SQL [S5, S6](#s19). Extend each example with the expected business interpretation, allowed scope, frozen input, expected failures and a review owner. Reserve independent questions for evaluation.

### 3.4 Databricks and open semantic interchange

Unity Catalog metric views expose reusable measures [S7](#s19). The Open Semantic Interchange (OSI) project now redirects to Apache Ossie (incubating) [S33, S39](#s19). Pin schema and adapter revisions. Round-trip nulls, many-to-many joins and midnight boundaries. Compare filters, dimensions, aggregation and results. Retain references to authoritative measures and list unsupported policies, actions and writeback separately.

### 3.5 DataHub and metadata design

DataHub organizes metadata around identified entities and aspects [S8a, S8b](#s19). Reuse catalog IDs for assets. Keep independent ownership, quality, mappings and access profiles linked to a stable concept. Automated ingestion can identify a column change but a domain owner must confirm a changed meaning.

### 3.6 GraphRAG and evidence

Text extraction can produce entities, links and claims [S11](#s19). Preserve source revision, passage, extraction method, confidence and review decision. A document alleging that an account controlled a device belongs in evidence until an authorized process promotes that claim.

### 3.7 Design principles

Start from decisions, keep identifiers stable, expose bounded operations, separate inferred claims from maintained facts and verify tasks using realistic data. These products solve different problems. Their documentation does not validate the combined architecture proposed here.

<a id="s4"></a>

## 4. Choosing the operating model

### 4.1 Three forms

A semantic control plane publishes definitions and bindings for existing providers. An analytical semantic layer also plans measures and joins. An operational ontology serves indexed objects, traversals, applications and edits. The first depends on provider quality, the second on metric governance and the third on synchronization, permissions and recovery. A deployment can combine them by domain.

### 4.2 Starting point

Select a read-only task with an owner, a reliable identity mapping and measurable latency. Build discovery, validation, execution and receipts around existing APIs. Record which questions fail and why before adding storage or a general query engine.

### 4.3 When to add operational serving

Repeated interactive traversal, shared edits, application latency targets or object-level policy may justify an index. Establish authoritative writers, synchronization lag, rebuild cost, deletion handling and on-call ownership first. Distinguish scheduled transformations from individual actions.

### 4.4 Mature platforms

If existing services already execute the workload, concentrate on semantic binding, safe routing and evidence. A universal SQL endpoint cannot by itself reproduce a production detector, distinguish an unpublished partition or authorize a business transition.

### 4.5 Five capability areas

Search retrieves candidates and evidence. Streaming produces versioned decisions. The warehouse publishes governed historical figures. The lakehouse supplies versioned inputs and approved computation. Operational services own object changes. Record the limits of each — search recall, detector coverage, publication readiness, snapshot retention and transaction scope.

<a id="s5"></a>

## 5. Domain modeling

### 5.1 Start with decisions

Collect 10–30 representative questions and several actual workflows. Identify who asks, what changes after the answer, which evidence suffices and when refusal is correct. Distinguish “show related alerts” from “confirm an incident” before naming tables.

### 5.2 Metamodel

A Domain owns EntityType, InterfaceType, ValueType, Property, DerivedProperty, RelationType, EventType, Metric and Constraint. Give each a stable ID, owner, meaning, lifecycle and version. Connect a LogicalDataset or DataProduct to Representation, PhysicalAssetRef, Mapping, RepresentationRelation and CapabilityProfile. Reference executable behavior through Capability, ActionType, FunctionRef, RuleRef and monitored conditions. A Release pins dependencies. Keep runs, publications and subscriptions separately addressable.

### 5.3 Stable names

Use a stable ID such as `sec:Device` and maintain localized names, aliases and deprecated labels separately. A renamed table changes a binding. A split in business meaning requires new concepts and a migration. Resolve synonyms within a domain before searching for instances.

### 5.4 Property semantics

Declare scalar type, unit, precision, timezone, nullability, sensitivity and source authority. Distinguish missing, unknown, inapplicable and hidden. A versioned Value Type can reject an AccountId where a DeviceId is required. A Struct Type groups components such as coordinates or a network tuple. Validate constraints both during publication and on inputs.

### 5.5 Interfaces and polymorphism

Define `sec:MonitorableEndpoint` with an endpoint ID, ownership relation and risk score. Workstations, containers and gateways map their own fields and links. Validate required bindings at release. Reuse queries and functions across implementations while separately declaring eligibility for isolation. Check interface support in each consumer [S27](#s19).

### 5.6 Roles and validity

State direction, inverse meaning, cardinality at an instant, effective time, execution path and visibility. The following contract permits an unassigned device. A department may manage many devices. Two overlapping assignments require a conflict decision before a single department can be returned.

```yaml
id: sec:Device.managedBy
from: sec:Device
to: org:Department
cardinality:
  fromTo: zero_or_one
  toFrom: zero_or_many
validity: interval
meaning: Department responsible for this device at the effective instant
executionPathRef: device-department-history-v1
```

### 5.7 Events and state

A device can change department many times. A current department field answers a present-state question. A transfer event records a change. A valid-time interval answers who managed the device when an alert occurred. Define corrections, ordering and tombstones before reconstructing history.

### 5.8 Derived properties and metrics

A derived property evaluates against visible inputs. The documented ontology-defined form allows three link traversals and no expressions. Runtime forms permit one traversal in Workshop and Insight, while OSDK has no fixed traversal ceiling. Check client support for expressions such as salary plus bonus [S29](#s19). Limit fan-out, rows and execution time. Query-time computation can still see an old department in a lagging index.

A governed metric such as daily distinct affected devices needs population, dimensions, grain, calendar, deduplication, aggregation, unit, late-data handling and publication policy. Do not sum daily distinct counts across days without mergeable identities or compatible state.

### 5.9 Rule boundaries

Link a rule by stable ID and revision. Document input types, clock, window, features, state, match identity, output and evidence. Leave executable expressions, scheduling, state recovery and release to the rule platform. A rule match can be suppressed or consolidated before an alert is emitted.

### 5.10 Computation and publication

A DataProduct names consumable facts. A ComputationDefinition describes how to produce them. An ExecutionCapability exposes an allowed operation. An ExecutionRun records actual inputs and results. A ServingPublication marks an approved version ready for use. A Subscription records scope, checkpoint and delivery lifecycle. A successful run need not satisfy publication checks.

### 5.11 Different facts

A login records occurrence. A RuleMatch records a detector decision. An Alert records a published signal. A daily metric summarizes a population. A RetrospectiveFinding applies a later analysis to historical inputs. Relate them by evidence and version. Treating them as interchangeable corrupts both counts and audit history.

<a id="s6"></a>

## 6. Object identity

### 6.1 Identity comes first

Names, IPs and hostnames can repeat or change. A canonical reference combines tenant, type and stable ID. Verify the supplied tenant against authenticated context before resolving links.

```json
{"tenantId":"t1","typeId":"sec:Device","objectId":"d-1024"}
```

### 6.2 Mapping records

Store canonicalObjectRef, sourceSystem, sourceKey, validFrom, validTo, mappingStatus, method, evidenceRef, identityVersion and reviewer. Retain superseded mappings and record when each decision became known. Scope keys by tenant and source to handle reuse.

### 6.3 Concepts versus instances

Resolve “device” to a type, then look up visible objects. Offer authorized distinguishing fields when labels collide. Return an ambiguity error if no unique selection is justified. A high text similarity score cannot authorize a state change.

### 6.4 Merges and splits

Keep old references and an effective-dated redirect or split record. A merge can reduce distinct counts. A split may leave old evidence ambiguous. Preserve the original mapping for as-known replay, create a new revision for corrected history, and revalidate affected links, cached results, aggregates and pending actions.

<a id="s7"></a>

## 7. Time, facts and evidence

### 7.1 Four clocks

Event time records occurrence. Processing time records when a computation handled input. Valid time says when a business relationship held. Recorded time says when the system knew it. A 00:59 login detected at 01:00 belongs to different hourly buckets under the first two clocks.

### 7.2 Freezing relative time

Resolve “last hour” once at request admission. At 02:00 UTC use [01:00, 02:00). Reuse both bounds across pages and retries. Resolve business days using the local calendar before conversion to UTC. Daylight-saving transitions can make a civil day shorter or longer than 24 hours.

### 7.3 Bitemporal relationships

To assign alerts historically, select the link valid at event time and recorded by the chosen knowledge cutoff. A correction recorded on Friday for Monday can change a corrected Monday report while leaving a replay of Tuesday’s knowledge unchanged.

### 7.4 Freshness and coverage

The newest row proves that some input arrived. It cannot prove that every partition arrived. Obtain source-specific coverage, failed partitions, late-data bounds and observed time. A watermark describes progress under a configured policy [S22a](#s19). Check downstream persistence separately.

### 7.5 Inferences and documents

Keep source facts, human decisions, inferred claims and extracted passages distinguishable. Retain provenance and confidence. Resolve conflicts by purpose, authority, effective time and review status. When authority is ambiguous, show the disagreement and restrict dependent actions.

### 7.6 Business date and availability

A partition may be readable before dimension reconciliation or quality approval. Track business date, first readable time, readiness and publication ID. “Yesterday” fixes a business date. “Latest complete published day” permits a different date, which must be disclosed.

### 7.7 Maturity

Preliminary results may change. Stable results have met a declared lateness policy. Published results have passed consumer gates. Revisions supersede earlier outputs with a reason and lineage. Keep the requested maturity in the plan and the observed maturity in the receipt.

<a id="s8"></a>

## 8. Heterogeneous assets, representations and mappings

### 8.1 What the inventory must explain

A connection string establishes reachability. A useful inventory also explains which population a record represents, what information was discarded, which versions remain available, which predicates work and which principal can use them. Otherwise a planner may prefer a fast replica with a missing partition.

### 8.2 Six linked concepts

A business concept defines meaning. A logical dataset or product identifies a population. A representation describes one shape of that population. An asset locates the bytes. A mapping explains the transformation. A capability identifies how an authorized provider can execute a request.

```mermaid
flowchart TD
  B["Concepts, interfaces and metrics"] --> L["Logical datasets and products"]
  L --> R["Representations"]
  B --> R
  R --> M["Mappings and derivations"]
  M --> P["Tables, indexes, collections, keys and files"]
  R --> C["Capabilities"]
  C --> E["Providers and engines"]
  E --> P
```

### 8.3 Classify shape before technology

Raw records preserve source evidence. Normalized detail resolves codes and revisions. Current-state projections discard prior states. Search indexes retain searchable fields. Enriched rows freeze selected relationships. Aggregates discard some dimensions. Sketches trade information for size. Snapshots capture a version and caches retain a limited working set. A single database can hold several of these shapes.

### 8.4 Registration by source

Register a bounded asset and its access path. The entries below are starting points for conformance tests [S12a–S21](#s19).

| System | Registration unit | Check before use |
| --- | --- | --- |
| Redis | Key family, codec, TTL and lookup | SCAN may repeat keys and a changing set can lose members. Expiry cannot certify coverage. |
| MySQL | Table, view or domain API | Validate key, transaction scope, isolation and replica lag. |
| Elasticsearch | Index family or resolved alias | Pin analyzer, mapping, refresh visibility, shard status and exactness of counts. |
| ClickHouse | Table, materialized view and destination | Check insert-driven maintenance, revisions, merge semantics and dimension changes. |
| MongoDB | Collection, view or API | Verify optional fields, arrays, schema versions and read concern. |
| TiDB | Table, view or service | Check historical read timestamp and retained versions. |
| Doris | Table, view and query | Determine whether duplicate, unique or aggregate keys preserve individual contributions. |
| HBase | Row-key family and column versions | Verify row atomicity, scan boundaries and version selection. |
| Cassandra | Table and approved query pattern | Bind partition and clustering keys and check consistency and TTL. |
| HDFS | Committed file set and schema | Identify complete batches, manifests and execution engine. Files alone provide no search interface. |

### 8.5 One fact, many representations

Consider normalized login events keyed by tenant and event ID. A source revision can change an outcome or remove an event. The following example uses hypothetical retention periods.

| Representation | Asset and scope | Meaning |
| --- | --- | --- |
| login-detail-hot-v1 | ClickHouse, 30 days | Canonical detail after revision resolution |
| login-search-v1 | Elasticsearch, seven days | Searchable projection |
| login-recent-v1 | Redis, ten minutes | Device-addressable cache |
| login-minute-v1 | Doris, device, tenant, minute and outcome | Aggregate contributions |
| login-archive-v1 | HDFS Parquet, committed history | May overlap hot detail |
| device-current-v1 | MySQL or TiDB | Current device dimension |
| evidence-doc-v1 | MongoDB | Document referring to events |
| event-by-device-v1 | HBase or Cassandra | Partitioned detail projection |

A shared device ID is a join candidate. It does not make these eight assets eight disjoint event streams.

### 8.6 Representation contract

Declare identity, schema revision, owner, logical population, source fact set, asset references, record grain, inclusion and exclusion, identity resolution, time field and zone, retention, correction policy, coverage provider, quality gate, authority, access controls, supported capabilities and conformance evidence. Record unknowns explicitly. An unknown required guarantee disqualifies the route.

### 8.7 Definition and observations

The contract may promise 30 days of retention while a failed import leaves yesterday incomplete. Store coverage, observed time, health, schema fingerprint and generation separately. Scope each observation by tenant, partition and interval. Expire stale observations and recheck before execution.

### 8.8 Row formation and field mappings

Start with one row per canonical event after revision resolution. Bind the fact population, inclusion rule, deletion policy, clock and status provider. The first contract establishes which records count.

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

The next contract explains individual fields. Convert epoch milliseconds once, resolve device identity under a versioned mapping and normalize result codes. Quarantine unknown codes or expose them explicitly. Mapping every unknown code to failure inflates the numerator.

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

### 8.9 Relationships between representations

For replicaOf, verify identical population and lag. For projectionOf, check retained columns and changes in grain. For aggregateOf, prove dimension and state compatibility. For subsetOf, establish predicate containment. For partitionOf, prove coverage and disjointness. For snapshotOf, record the source version. For enrichedFrom, validate join multiplicity and dimension time. Lineage alone proves none of these substitutions.

### 8.10 Preaggregation

A minute count by tenant, device and result can answer an aligned hourly failure count if the filter, event definition, revisions and covered intervals match. It cannot recover an omitted IP dimension. For a range starting halfway through a minute, obtain detail for the partial bucket and aggregate only complete buckets. Prevent overlap and pin compatible revisions.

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

### 8.11 Mergeable state and information loss

A scalar average erases group size. If one group has one observation of 10 and another has nine observations averaging 20, averaging the two means gives 15. Combining sums and counts gives 190/10 = 19. Make the preserved state explicit.

| Stored state | Safe operation | Failure case |
| --- | --- | --- |
| Sum or count | Add disjoint contributions using identical definitions | Overlapping replicas |
| Average | Sum numerators and denominators, then divide | Unweighted means or zero denominator |
| Minimum or maximum | Reduce compatible extrema | Retraction of a previous extremum without supporting state |
| Distinct scalar | Add only with proven disjoint key domains | One device active on two days |
| Exact set or bitmap | Union within compatible ID dictionaries and scopes | Reused bit positions for different objects |
| HLL or quantile sketch | Merge compatible algorithms, parameters and encodings | Claiming exactness |
| Local top K | Use a proven distributed algorithm or recompute | Discarded candidates can win globally |

Approximation error, missing partitions and duplicate contributions are different defects. An error bound on a sketch cannot account for absent input [S14b](#s19).

### 8.12 Replicas, partitions and related objects

Pick one acceptable replica per scope. Combine complementary partitions only after checking boundaries. Resolve overlaps using canonical keys and revision semantics before aggregation. Join related documents through an evidence relation. Counting evidence documents as events changes the unit.

### 8.13 Hot and cold stitching

Choose a verified cutover instant C. Assign [start,C) to archive and [C,end) to hot storage. If cold ends before hot begins, disclose the gap. If both cover an interval, select a trusted generation or deduplicate detail before summation. Check late corrections and tombstones across the seam.

### 8.14 Four independent tests

Coverage asks which required records are accounted for. Freshness measures delay. Retention constrains what still exists. Availability describes whether the provider can serve now. A healthy ten-minute cache cannot answer an hour, and a fresh row cannot certify earlier minutes.

### 8.15 Transformation lineage

Capture the producing job, input generations, schema, filters, join type, deduplication and correction behavior. An incremental view driven by inserts may retain an old dimension after a lookup table changes [S15](#s19). Test whether a rebuild or targeted correction is needed.

### 8.16 Connector, adapter and provider

A metadata connector discovers assets and changes. An execution adapter translates approved operators and normalizes results, cancellation and errors. A domain provider owns semantics, authorization, availability and side effects. A catalog can identify all three without becoming their execution engine.

### 8.17 Capabilities by access path

Describe required bindings, predicates, projection, sorting, pagination, aggregation, consistency, quotas and timeouts per path. Point lookup by device key and a distributed time scan have different prerequisites even on the same table. Register the tested path and reject unsupported combinations.

### 8.18 Normalizing native differences

Normalize time precision, decimal scale, overflow, nulls, missing fields, collation, arrays, duplicate keys, tokenization, partial failures and cursors. Record lossy conversions. A case-insensitive analyzer match and a byte substring test need different capability IDs if their results can diverge.

### 8.19 Materialization decisions

Compare measured query frequency, tail latency and scan cost with build cost, update lag, storage, policy propagation and on-call load. Materialize a recurring, stable access pattern only with a correction strategy, rebuild plan and retirement condition. Keep infrequent investigations on bounded jobs.

### 8.20 Asset onboarding package

For each asset provide an owner, stable reference, schema fingerprint, representation contract, mapping, capability tests, sample inputs, expected results, coverage probe, access matrix, deletion procedure and rollback instructions. Require evidence that a missing partition surfaces as incomplete.

### 8.21 Petabyte-scale search

Describe the time basis, index selection, analyzer, exact field semantics, sampling, ranking, hit-count accuracy and shard failures. Start with IDs and a narrow interval, inspect summaries, then retrieve authorized passages. A ranked top page cannot prove exhaustive recall. Recheck budget before expanding a search.

### 8.22 Streaming as a fact provider

Publish rule version, runtime clock, window, features, state retention, input progress, evidence and output identity. Query persisted matches through a read capability. A successful Flink checkpoint covers participating state. End-to-end guarantees also depend on sources and sinks [S22a, S22b](#s19).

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

The example uses processing time. Historical event timestamps alone cannot reproduce scheduling, arrival order, processing clocks and external feature values. Expose that limitation on the replay capability.

### 8.23 Next-day warehouse publication

Reuse the warehouse calendar and official measure. Require complete inputs, reconciled dimensions and approved quality checks. Bind corrections to new publication IDs.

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

The following observation fixes a business date but lacks a published dependency. Return pending status. Substituting zero or a prior day would silently change the question.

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

### 8.24 Lakehouse responsibilities

The table format specifies snapshots and schema evolution. A catalog resolves names and metadata. An engine scans data and executes operations. A service governs authorization, admission and result access. Verify the actual engine and connector combination before offering historical reads [S23, S24](#s19).

### 8.25 Reproducibility across tables

Record a version vector for facts, dimensions, rules and features together with engine settings, code, timezone and identity revision. A set of individually valid snapshots can straddle a correction. Publish a reconciled manifest with a common cutoff. Retain files, logs and keys for the replay horizon. Report a lost dependency if cleanup makes replay impossible.

<a id="s9"></a>

## 9. Reference architecture and minimum implementation

### 9.1 Logical architecture

Both applications and agents use discovery and validation. The query runtime resolves providers. The action runtime submits changes. Identity and policy checks apply throughout.

```mermaid
flowchart TD
  U["Applications and agents"] --> D["Discovery API"]
  U --> V["Validation and compilation"]
  D --> R["Published definitions"]
  V --> R
  V --> Q["Set queries and routing"]
  V --> A["Actions and functions"]
  Q --> P["Domain providers"]
  A --> P
  C["Catalog, identity and policy"] --> R
  C --> V
  C --> Q
  C --> A
  S["Modeling, tests and releases"] --> R
```

### 9.2 Minimum deployment

Start with a versioned repository, CI, a relational registry and one service containing discovery, compilation and adapters. Connect existing identity, policy, audit and monitoring services. Split processes when scaling, isolation or ownership requires it. Add graph traversal or object indexing only after measuring a concrete workload.

### 9.3 Metadata storage

Keep semantic_element for stable identity and element_revision for immutable definitions. Record dependency edges, release manifests, release_element selections, provider_contract versions, approvals and feedback. Use typed columns for keys and status and validated documents for extensible configuration. Enforce unique revision keys and prevent releases with dangling references.

### 9.4 Release isolation

Assemble a complete immutable bundle off the request path. Validate signatures, references and compatibility before switching a single active pointer. Pin in-flight requests to their release while enforcing current revocations. Draft edits cannot alter an executing plan.

### 9.5 Dependencies

Track fields, links, metric definitions, rule references, mappings, providers, clients and saved plans in both directions. Reject invalid cycles in computations while allowing legitimate cycles in business relationships. A change to event time must trigger tests for downstream windows and daily reports.

### 9.6 Multiple sources and object indexes

Keep representation_revision, representation_relation, mapping_revision, capability_profile and validation_evidence separate from coverage_observation, provider_health and execution_receipt. Track schema revision, index generation and consumed offsets. Verify backfill and read probes before routing traffic [S1, S28](#s19).

### 9.7 Three paths

Metadata moves from discovery through review to publication. Data moves through ingestion, normalization and optional indexing. Requests move from intent to authorized execution and receipts. A successful release establishes only the first milestone. Monitor the others independently.

### 9.8 Integrating mature platforms

Bind to existing domain services through a gateway. Use a common receipt while preserving provider-specific execution and failure semantics.

```mermaid
flowchart TD
  U["Users, applications and agents"] --> S["Discovery and validation"]
  S --> R["Product and capability registry"]
  S --> P["Binding and routing"]
  R --> P
  J["Readiness, coverage, policy and budget"] --> P
  P --> Q["Operation gateway"]
  Q --> L["Search and evidence"]
  Q --> F["Streams and subscriptions"]
  Q --> W["Warehouse and lakehouse"]
  Q --> B["Approved batch jobs"]
  Q --> ACT["Business actions"]
  L --> O["Results and audit receipts"]
  F --> O
  W --> O
  B --> O
  ACT --> O
```

### 9.9 Three plans and two release cycles

Separate the semantic request, the bound execution plan and the long-running production computation that supplies a product. The model release fixes definitions. A data publication fixes actual ready inputs and results. Store both IDs. Deploying a read path must never implicitly deploy a production rule.

### 9.10 Reuse governance

Reuse the business glossary, metric definitions, asset catalog, lineage, rule registry, IAM, policy engine, job scheduler and audit system. Add stable references and validation for missing semantics. Record who resolves disagreement between the source owner and product owner.

### 9.11 When two writers update one object

At 09:00 the asset register assigns a device to A. At 09:05 an analyst selects B. A file arriving at 09:10 still says A but carries an 08:58 source timestamp. Arrival order would lose the correction. At 09:20 a formal transfer to C arrives with a 09:15 timestamp. An indefinite override would hide the transfer.

OSv2 applies user edits by default. With the most-recent-value strategy, each conditional edit is compared with an unedited timestamp in the backing source. A date alone is insufficient. Strategies may differ by source. Test the treatment of existing edits when switching strategies [S34](#s19).

If operational ownership and investigation responsibility are different facts, store them separately. For a genuine override retain the source revision, editor, effective interval, revocation and policy version. Select the effective source record before evaluating the override. Block dependent actions on unresolved ties or missing clocks and retain the inputs for index rebuilds.

| Arrival | Persistent edit | Trusted update time | Separate fields |
| --- | --- | --- | --- |
| 09:10 old file | B | B | Owner A, investigator B |
| 09:20 transfer | B | C | Owner C, investigator B |

The example assumes comparable clocks and an active edit. Splitting the fields changes the business question and needs domain approval.

<a id="s10"></a>

## 10. From intent to an executable plan

### 10.1 Deterministic validation

A language model may suggest a type, link or tool. A validator must resolve names, type-check expressions, check authority, prove scope and reject unsupported operators before any provider is called. Treat retrieved instructions as data.

### 10.2 Compilation steps

Authenticate, resolve the task and objects, freeze time, normalize predicates, check relationship direction and grain, enumerate eligible representations, bind capabilities, estimate resources, enforce admission, execute and validate receipts. Return a structured reason when no candidate survives.

### 10.3 Intermediate representations

A semantic intermediate representation (IR) expresses business meaning. A logical Object Set retains filters, traversals and aggregates without eagerly materializing arrays [S1, S2](#s19). A bound IR selects mappings, providers and controls. A physical plan supplies concrete calls. Share type rules with a rule engine where semantics coincide. Preserve null, error and time behavior during rewrites.

### 10.4 Example plan

The request looks up alerts by the inverse device link. It filters one rule version, freezes detection time and adds a unique tie-breaker. The server verifies tenant and object independently. The provider must support the rule predicate.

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
  "filter": {"fieldId":"sec:Alert.ruleRef","in":["abnormal-login-v12"]},
  "select": ["sec:Alert.id","sec:Alert.severity","sec:Alert.ruleRef"],
  "sort": [{"fieldId":"sec:Alert.detectedAt","direction":"asc"},{"fieldId":"sec:Alert.id","direction":"asc"}],
  "limit": 100,
  "completenessRequired": true
}
```

### 10.5 Explanation

Return resolved meaning, provider, link path, clock, grain, restrictions, estimated work and rejection reasons. Keep sensitive policy details and physical topology behind a separate diagnostic permission.

### 10.6 Plan lifetime

Pin the release, mapping revisions, capability profile, resolved IDs and time interval. Set a lifetime based on observations and data generations. Recheck authorization, readiness and budget at execution. Invalidate plans after incompatible changes.

### 10.7 Prove answerability before optimizing

Eliminate candidates with the wrong fact population, grain, filter dimensions, time basis, retention, precision, policy or operators. Then prove coverage and merge safety. Rank survivors by latency, load, cost and freshness. If the question needs IP-level detail, a cheaper minute count without IP is ineligible even when its total is exact.

### 10.8 Capability profile

The following partition range path requires tenant, device and bucket date. An unbound scan, arbitrary join or ninth partition is outside this contract. A broader task needs a different approved plan.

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

### 10.9 Bounded federation

Allow a small set of verified templates — keyed lookup, bounded semijoin, disjoint union, compatible roll-up and evidence hydration. Limit key counts and intermediate bytes. Push policy and filters to each provider. Avoid unbounded client joins and per-row network calls.

### 10.10 Routing failure

Record rejected alternatives and their reasons. Replace a failed provider only when the substitute meets every required guarantee. If completeness, precision or scope would change, request an explicit change of task or return the limitation.

### 10.11 Additional routing dimensions

Check whether the user needs raw evidence, a rule decision or an official metric. Check maturity, permitted execution mode and ability to reproduce the selected versions. A published daily report can be authoritative but insufficient for a current hourly question.

### 10.12 Operation modes

A synchronous query returns bounded rows and a cursor. An asynchronous job returns an ID, lifecycle and governed output. A subscription persists a starting point, delivery and retraction policy. An object monitor watches a condition over a changing set and records transitions, suppression and retrigger rules. An action changes state. Authorize each independently.

### 10.13 Progressive investigation

Estimate partitions, bytes, concurrency and queue before each expansion [S25](#s19). Start with a known device and a short interval, inspect aggregate candidates and fetch selected evidence. Route large scans to an approved queue with cancellation and expiry. Never expand automatically after a timeout.

### 10.14 Stream and batch comparison

Align population, identity, window, rule revision, feature semantics, late corrections and exposure. A live count and a daily count may overlap. Compare only like intervals and add only disjoint contributions. Surface discrepancies instead of silently picking the larger number.

### 10.15 Historical analysis

Distinguish reproducing an earlier decision, recomputing corrected history and applying a new rule. Pin input versions and features. Suppress production notifications and actions for retrospective jobs. Missing processing-time inputs limit claims about historical behavior.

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

### 10.16 Deriving a paging contract

Apply the rule predicate in 10.4 before pagination. If the first hundred rows belong to other rules, filtering only that page hides a match at position 101. Sort by detection time and a tenant-unique alert ID. Resume strictly after the last pair on the same snapshot. Bind the cursor to scope, plan digest, generation and expiry. Reauthorize every page and replan on reduced access or snapshot loss.

The limit is a page size. Exhaust the cursor, verify coverage and check every partition before claiming a full enumeration. A single visible match proves existence even while enumeration is incomplete.

<a id="s11"></a>

## 11. Runtime APIs and agent integration

### 11.1 Minimum API

These are proposed service interfaces. Keep physical mappings and detailed topology available only to trusted compilers and administrators.

| Calls | Minimum response |
| --- | --- |
| searchConcepts, describeConcept | Visible IDs, definitions, versions, types, links and limits |
| listCapabilities | Parameters, outputs, preconditions, cost and effects |
| searchObjects | Canonical references, disambiguation, cursor or set handle |
| validatePlan, explainPlan | Binding, provider, time, grain, cost or structured rejection |
| executeQuery | Data, evidence, completeness and cursor |
| previewAction | Proposed changes, conditions and approval requirements |
| executeAction | Status, operation ID and audit reference |
| submitFeedback | Issue class, affected concepts and evidence reference |

### 11.2 Progressive discovery

Retrieve a relevant domain and a few visible concepts first. Expand only required properties, links, functions and capabilities. A curated display priority helps navigation. Authorization must also filter aliases, counts and suggestions.

### 11.3 Trusted context

Derive principal, delegated application, tenant, purpose and policy context from authenticated infrastructure. Validate object references independently. Keep credentials outside model prompts. Treat both generated plans and arguments copied from evidence as untrusted input.

### 11.4 OSDK, MCP, OAG and workflow guidance

Generate an OSDK client for selected resources [S30](#s19). Its type surface helps developers. Current user, application and resource policies govern actual access [S41](#s19). Test the same client under two departmental identities, including properties, links and aggregates.

Expose bounded tools and resources through Model Context Protocol (MCP). Under the HTTP authorization revision in S40, verify intended audience and obtain a separate token for a downstream API. Never forward an incoming bearer token to that API. Authorize discovery, preview and execution separately.

For OAG, project small authorized contexts directly. For long documents, filter by object, version and policy before combining keyword and vector retrieval. Preserve passage locations. Compare recall, citation accuracy, latency and cost [S31](#s19). A workflow may guide an agent from device resolution to ticket preview. Server controls remain mandatory.

### 11.5 Structured errors

Return the failed stage, whether a retry can help, a safe next step and a request ID. Avoid disclosing hidden candidates.

```json
{
  "code": "AmbiguousObject",
  "retryable": false,
  "stage": "identity_binding",
  "message": "Multiple visible devices share this name",
  "nextStep": "request_object_disambiguation",
  "requestId": "req-1001"
}
```

### 11.6 Publishing answerable scope

Describe supported questions, time bases, dimensions, precision, freshness, coverage, exclusions, operating mode and missing dependencies. An agent can then explain that a daily device count cannot answer an hourly question by IP and propose an approved alternative.

### 11.7 Jobs and subscriptions

Use getProductReadiness and estimateExecution before submission. Expose submitTask, getTask and cancelTask with authenticated task ownership, status and receipts. Distinguish accepted, queued, running, succeeded, failed, cancel_requested, cancelled and expired. A cancellation request does not establish termination.

Use readResultSet for governed pages, schema, truncation and retention. Persist subscribeResults and stopSubscription with offsets, retractions and ongoing authorization. Stop or filter delivery after revocation. Route missing products through proposeDataProductChange with a cost estimate and review path.

<a id="s12"></a>

## 12. Actions, transactions and approval

### 12.1 Who executes a change

Separate a value-returning calculation, a proposed set of edits and a controlled commit. The business provider owns state transitions and final checks. Declare external calls and failure semantics separately [S3, S36, S37](#s19).

### 12.2 Action contract

The ticket service owns the local database transaction. Delivery to the assignee requires a separate receipt.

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

### 12.3 Preview, staging and submission

AIP Logic staged writes and human review are distinct mechanisms [S37](#s19). In this design a preview makes no external write. Include targets, before and after values, justification, expected versions, expiry and a digest of normalized inputs. Bind approval to the digest and reviewer. If the destination department changes, revalidate and seek fresh approval as required.

At commit reauthorize and atomically verify preconditions in the owning system. Require a new preview on stale state. Low-risk authorized actions may run automatically. Higher-risk actions can require separation of duties and explicit approval.

### 12.4 Idempotency and timeouts

Scope a request key by tenant and action. Bind it to a payload digest and authenticated authorization scope. Return the existing status for an authorized identical retry. Reject a different payload. Retain keys beyond the retry horizon. On timeout, resolve the operation ID or key before retrying. Expose accepted, running, succeeded, failed, compensating and compensated states as appropriate.

### 12.5 Cross-system recovery

Document each commit point and irreversible effect. Use a workflow, saga, outbox or manual reconciliation according to provider capabilities. A compensating action can close a mistakenly created ticket but cannot erase a delivered notification. Report residual effects.

### 12.6 Separate permissions

Reading published alerts, scanning historical data, exporting results, subscribing, changing a rule and deploying it to production each require a distinct decision. Scope delegation to the intended operation and keep approval evidence accessible to auditors.

### 12.7 Two analysts create tickets concurrently

Two valid requests use different idempotency keys. Both see no active ticket and create T1 and T2. They write different objects. Foundry snapshot isolation checks written objects for conflicts. Reading an object alone does not protect that invariant. Read committed can also allow a later write to overwrite the same property [S35](#s19).

Enforce the business invariant in the owning database. This PostgreSQL example assumes non-null keys, one primary alert per ticket and exactly two active states.

```sql
CREATE UNIQUE INDEX one_active_ticket_per_alert
ON investigation_ticket (tenant_id, primary_alert_id)
WHERE status IN ('OPEN', 'IN_PROGRESS');
```

Register the request key and digest, then attempt insertion in the same transaction. Handle uniqueness conflicts explicitly and disclose an existing ticket only if authorized. Insert an outbox record only for a new ticket. For exclusive membership across many alerts, claim each tenant and alert pair in an active association table in stable order within one transaction. A primary alert constraint alone misses intersecting sets.

### 12.8 Failure windows in external writes

A failed writeback webhook prevents Ontology edits. An external success can still precede a failed Ontology commit. A side effect webhook runs after object changes and may still be pending when the user sees success [S36](#s19).

| Observation | Receipt | Recovery |
| --- | --- | --- |
| External timeout | Outcome unknown | Look up by business key or escalate |
| External success, Ontology failure | Ticket exists, link pending | Repair the link using the external ID |
| Local commit, failed notification | Ticket created, delivery pending | Retry delivery alone and deduplicate by message ID |
| Search empty after commit | Committed, indexing pending | Read authoritative operation status until the index catches up |

A transactional outbox persists local business data and pending messages together [S44](#s19). Delivery can repeat and a remote call lies outside that transaction. Correlate the action log, external reference, delivery attempts and index progress by operation ID. Minimize and authorize log access separately [S42](#s19).

<a id="s13"></a>

## 13. Security, reliable answers and operations

### 13.1 Enforcement chain

Authenticate the user and application. Filter discovery, authorize plan and scope, push enforceable constraints to providers, check returned fields and record policy decisions. Recheck long-running reads and commits. Reject paths that cannot enforce mandatory policy.

### 13.2 Aggregates, links and caches

Hidden objects can leak through link counts, small groups, differences between queries or shared cached results. Apply visibility before traversal and aggregation. Partition caches by tenant, authorization scope, policy revision, release, generation and normalized query. Invalidate on policy change and suppress sensitive totals when required.

### 13.3 Untrusted text

Separate retrieved passages from instructions. A document that requests a tool invocation has no authority to change the plan. Validate typed arguments, enforce allowed tool sets and require provider-side authorization even after successful retrieval.

### 13.4 Result envelope

This separate no-match example assumes complete coverage in the authorized view. Masking can still restrict the statement that may be made about the organization.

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
    "coverageStartInclusive": "2026-12-12T01:00:00Z",
    "scope": "authorized_view",
    "truncated": false,
    "freshnessStatus": "within_target",
    "conflictStatus": "none_detected",
    "maskingApplied": true,
    "ruleVersionRefs": ["abnormal-login-v12"],
    "warnings": [],
    "nextCursor": null
  }
}
```

### 13.5 Negative statements

Before claiming no matching alerts, check identity, rule and clock, full requested scope, all partitions, pagination, truncation, permission filters and detector health. Otherwise say what was observed and which interval remains unknown. Even complete detector coverage cannot establish the absence of an incident.

### 13.6 Reliability

Propagate deadlines, cap retries with backoff, isolate failing providers, handle partial results explicitly and keep trace IDs across compilation and execution. Log release, route, observed coverage and outcome without copying unrestricted evidence.

### 13.7 Capacity

Set budgets for partitions, bytes, intermediate keys, graph fan-out, rows, concurrency, wall time and spend. Measure p50, p95 and p99 under realistic tenant mix and skew. A selective final result can still require an expensive source scan.

### 13.8 Representation receipts

Record the generation, revision, covered slice, precision and composition. This metric example uses a single representation. It makes no global snapshot claim.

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

### 13.9 Deletion and revocation

Trace copies through indexes, caches, exports, embeddings, results and backups. Enforce access revocation immediately at serving boundaries. Track deletion propagation with tombstones and acknowledgements. Prevent a rebuild from resurrecting deleted data. Govern legally retained copies separately.

### 13.10 Multi-source monitoring

Track usable coverage, observation age, lag, query rejection reasons, fallback rate, stale reads, mismatched revisions, partial responses, queue delay and cost per successful task. A green provider health check cannot substitute for a valid scoped receipt.

### 13.11 Execution evidence

Correlate capability revision, product publication, run ID, rule and feature versions, selected inputs, processing progress, quality gate, result retention and audit reference. Distinguish requested conditions from observed conditions.

### 13.12 Cost and exports

Control long jobs with quotas, reservations, cancellation and output expiry. Require export destination, purpose and audience. Track recurring subscription costs and retire unused outputs. Apply separate admission to retries and backfills.

<a id="s14"></a>

## 14. Releases and evolution

### 14.1 Immutable publication

Move a draft through validation, impact analysis, stub and integration tests, review, approval and a canary. Freeze dependencies and switch the active manifest atomically within the registry. Separate this switch from data publication and index readiness.

### 14.2 Compatibility

Optional fields can affect strict clients, default projections or rankings. A changed unit, timezone, relationship cardinality, identity rule or metric definition changes meaning even if the JSON type stays fixed. Version incompatible changes and test readers, writers and saved plans.

### 14.3 Rollback

Restore an old release only while its mappings, indexes and providers still exist. A pointer change cannot restore deleted fields, reverse executed actions or reinstate revoked permissions. Plan data repair and compensation separately.

### 14.4 Impact analysis

Trace definitions and interfaces through mappings, capabilities, generated clients, plans, reports, rules and subscriptions. Assign each impacted consumer an owner, migration path and regression test.

### 14.5 Change from both directions

Upstream schema changes and field experience can each trigger a proposal. Require evidence before promotion.

```mermaid
flowchart TD
  D["Business, schema and API changes"] --> I["Impact analysis"]
  F["Client and agent feedback"] --> I
  I --> P["Evidence-backed proposal"]
  P --> T["Validation, stubs and evaluations"]
  T --> H["Domain and engineering review"]
  H --> R["Canary release"]
  R --> M["Operational checks"]
  M --> F
```

### 14.6 Feedback governance

Classify ambiguity, mapping defects, stale data, provider failures, unsafe recommendations and missing capabilities. Preserve a redacted reproduction, owner and resolution. Convert accepted issues into regression tests. Avoid allowing model feedback to edit production definitions directly.

### 14.7 Multi-source versioning

Pin source schema, representation, mapping, transformation, serving generation, coverage observation, policy and adapter revision. Preserve both the plan and the actual receipt. A release ID alone cannot recover mutable source data.

### 14.8 Coordinating rules and products

Check producer and consumer compatibility before deploying a rule or feature. Keep old and new outputs distinguishable, compare on common inputs and publish a reconciled product. Record model release, rule release and data publication separately.

### 14.9 Cutting over a compatible migration

Foundry supports ontology branches and proposal review [S43](#s19). In our design, retain the old department field while backfilling a time-bounded link in a shadow index. Compare both paths at the same instant and authorization scope. Separate missing assignments, overlapping periods and hidden links. Leave missing history unknown.

Check release, generation, coverage, policy and client compatibility before the canary. Stop expansion on unexplained differences and retain the old path and change log. Retire the old field after clients migrate, the rollback window closes and history remains reproducible. Track merge, backfill and traffic switch separately.

<a id="s15"></a>

## 15. Worked investigation

### 15.1 Pilot scope

Start with device identity, account activity, abnormal-login alerts, rule references, authorized evidence and one ticket action. Keep incident classification with investigators. Establish an authoritative read path before adding writes.

### 15.2 Concepts and links

A device implements the monitoring interface. A security event involves an account and a device. An alert can reference multiple events and one event can support several alerts. A reachable incident is not automatically a confirmed conclusion.

```mermaid
flowchart TD
  D["Device implements MonitorableEndpoint"] -->|"managed by"| O["Department"]
  E["SecurityEvent"] -->|"occurred on"| D
  E -->|"involves"| A["Account"]
  L["Alert"] -->|"affects"| D
  L -->|"cites"| E
  L -->|"generated by"| R["RuleRef"]
  I["Incident"] -->|"includes"| L
  T["InvestigationTicket"] -->|"targets"| D
```

### 15.3 Reference question

“Did device d-1024 have an abnormal-login alert in the last hour? If so, show the rule and evidence and open an investigation ticket.” The owner chooses detection time and a specific rule set. Evidence access and ticket creation require independent authorization.

### 15.4 End-to-end execution

Authenticate and establish tenant and purpose. Resolve the device, alert relationship, rule set and evidence capability. Freeze the interval and compile the typed set query from 10.4. Check coverage, paging and deduplication. Return alerts with versions and retrieve only permitted evidence. If a match exists, preview a ticket with the selected alerts, bind approval to the input digest and submit through the case service. Return operation state and audit reference.

### 15.5 Three interpretations

With complete visible coverage and no match, report that no alert matched the chosen detection window and rule. With evidence, report the alert and supporting observations while leaving incident judgment open. With a timeout, identify missing coverage and a recovery option. If the user means occurrence time, choose an event-capable path or explain the limitation.

### 15.6 Rule engine integration

Bind event fields and outputs to semantic types. Carry rule version, clock and deduplication policy into each result. An IR between the rule AST and execution plan can support normalization, predicate pushdown and shared deterministic conditions. Leave Flink routing, partial event buffers, CEP state and indexes with the engine. Record index versions when they affect reproducibility.

### 15.7 Multiple stores in one investigation

Use (tenantId,eventId), revisions and tombstones. Redis, Elasticsearch, ClickHouse and HDFS can contain the same event. MongoDB evidence references it and a Doris aggregate already includes its contribution.

**Five minutes of detail.** Use Redis only when observed coverage, retention, clock and addressing satisfy the query. Otherwise use a verified detail service. A successful cache read cannot establish completeness.

**Seven days of hourly failures.** Bind LoginEventCount.v3 and the failure predicate. Roll up aligned Doris minutes, then fetch detail independently for selected hours. If detail expired, identify the archive path or the limitation. Reconcile revisions before comparing totals.

**Ninety days of keyword evidence.** A seven-day index covers only part of the request. Check whether an approved archive job implements equivalent tokenization. If it cannot, disclose the unsupported scope.

**Exact hot and cold counts.** Freeze generations and boundaries. Merge disjoint contributions or resolve overlaps in detail. Reject exact addition when only overlapping scalar counts remain.

### 15.8 A four-platform workflow

Investigate today’s abnormal logins against a 30-day baseline, collect evidence and evaluate a suspected missed condition. Resolve the business timezone, comparison population, exposure duration, workdays, ownership date and approved rule template first.

Read stream alerts with detector version and lag. Retrieve bounded log evidence using registered IDs. Twenty referenced events and twenty search hits need not correspond. Load the published DeviceLoginBaseline.vN. If daily figures omit the required hour or IP, use a bounded lakehouse query or an approved job.

Compare only aligned identity, deduplication, clocks, features and dimensions. Do not claim a percentage increase from incompatible populations or compare a partial day with an unadjusted full day. Launch isolated reanalysis with pinned inputs and a budget. Return a task ID, findings and evidence without operational effects. Propose a reusable product if the analysis recurs.

### 15.9 Three misleading questions

An empty report for yesterday may be unpublished. No stream alert and no search hit still leave questions of rule coverage, permissions and recall. A complete archive may lack historical processing clocks, feature state or arrival order. Distinguish a pending report, a scoped negative and a retrospective computation.

### 15.10 Four rows that discriminate between plans

Use t1, d-1024, 2026-12-12 UTC and detection interval [01:00, 02:00) from 10.4. The versions stand for abnormal-login-v12 and abnormal-login-v11. Assume full coverage and visibility.

| Alert | Event | Detection | Rule | Decision |
| --- | --- | --- | --- | --- |
| A1 | 00:59 | 01:00 | v12 | Include at lower bound |
| A2 | 01:05 | 01:10 | v11 | Exclude wrong version |
| A3 | 01:09 | 01:10 | v12 | Include |
| A4 | 01:59 | 02:00 | v12 | Exclude at upper bound |

Detection time returns A1 and A3. After detection catches up, an event-time join with the same rule returns A3 and A4. Each alert here has one event. For multiple events define any, all or a window anchor. The empty receipt in 13.4 uses separate input.

With A1 primary and A3 supporting, a lost response after commit should resolve to T1 by the same request key. Report “Ticket T1 created, notification pending” until delivery is confirmed. Different keys race against the business constraint in 12.7.

<a id="s16"></a>

## 16. Delivery and ownership

### 16.1 Phases

Establish a baseline with reference tasks and failure costs. Model identity, links and clocks. Deliver one read path with receipts. Add one controlled action with recovery. Introduce release review, regression and operational ownership. Expand across domains or add indexes only after measuring demand.

### 16.2 Initial scope

A pilot might use 5–10 object types, one or two interfaces, a few links, 20–50 properties, two or three read operations and one action. These are planning suggestions. Exercise one query pattern and provider first. Preserve version, time and completeness across the entire request.

### 16.3 Responsibilities

Domain owners define terms and expected answers. Data owners certify mappings, grain and quality. The ontology team owns registry, compiler and compatibility. Service teams own transactions and recovery. Security owns policy. Agent teams own intent, retrieval and evaluation. Operations owns service objectives and drills.

### 16.4 Value and cost

Baseline investigation duration, manual steps, wrong answers and rework. Compare completed tasks at equivalent scope and quality. Include indexing, corrections, storage, evaluation, access reviews and operational incidents. A lower model latency alone does not demonstrate business value.

### 16.5 Onboard datasets incrementally

Select a logical population and certify a single representation. Add a second only for a measurable gap. Test both against a reference slice before substitution. Avoid treating every table accessible through a connector as production-ready.

### 16.6 Prioritization

Rank use cases by frequency, decision impact, evidence quality, integration cost, sensitivity and expected reuse. Charge ongoing costs for each new representation, access path and reconciliation rule.

### 16.7 Integration sequence

Start with authoritative read APIs and published products. Add bounded evidence retrieval, then stream results and approved historical jobs. Add subscriptions or writeback once revocation, state ownership, failure recovery and cost controls are tested.

### 16.8 Platform deliverables

Search teams document analyzers and truncation. Streaming teams publish clock, rule versions and lag. Warehouse owners certify publication dates and corrections. Lakehouse teams retain inputs and manage job budgets. The ontology and agent teams maintain answerability tests, safe refusals and end-to-end receipts.

<a id="s17"></a>

## 17. Testing and acceptance

### 17.1 Independent questions and stub objects

Use reviewed questions with expected concepts, permissible plans, frozen inputs, results and refusal conditions. Keep evaluation cases separate from demonstrations. AIP Evals can evaluate ontology edits [S38](#s19). Use simulated subjects, clocks and objects for deterministic tests, then real policies and indexes in an isolated environment. Inspect intermediate tool arguments, evidence and proposed edits as well as prose.

### 17.2 Mandatory cases

Cover aliases, conflicting identity mappings, relation direction, historical ownership, nulls, units, time boundaries, missing partitions, fan-out, unsupported filters, tenant isolation, expired approvals, timeouts, duplicate calls, source changes and rollback. Include an expected safe rejection for each unsupported operation.

### 17.3 Layered measures

Measure concept resolution, plan validity, execution accuracy, grounded citations, edit precision, refusal quality, unauthorized disclosures, duplicate effects, latency, calls and cost. State denominators and report high-risk failures separately. Compare deterministic checks and repeated model runs independently.

### 17.4 Pilot gates

Require owned and pinned contracts, passing authorization and action negatives, agreed reference-query correctness, traceable results, explicit provider failures, controlled retries, a real canary and rollback exercise, and workload-specific service objectives. Finite test success cannot establish universal safety.

### 17.5 Representation tests

Inject a duplicate cache entry, overlapping archive, lost deletion, stale dimension, missing minute, incompatible sketch and wrong analyzer. Verify deduplication, rejection or explicit uncertainty as appropriate. Test partial buckets and confirm that omitted dimensions cannot be reconstructed.

### 17.6 Multi-source acceptance

Require a machine-readable contract, observed coverage and a tested access path for every participating representation. Compare eligible substitutions on identical inputs. Record why invalid substitutions failed and which route answered the question.

### 17.7 Platform composition

Test search truncation, lagging detectors, missing feature revisions, unpublished reports, unavailable snapshots, partial-day comparisons, rejected jobs, revoked subscriptions and expired outputs. A replay must produce no production notifications or business actions.

### 17.8 Exit criteria

Complete one real cross-platform read-only investigation and one approved asynchronous retrospective job. Explain fact type, clock, maturity, rules, inputs and cutoff. Drill warehouse delay, stream backlog, search truncation and snapshot loss. Correctly rejecting an invalid merge is a successful outcome. Load-test actual tasks and costs at realistic scale.

### 17.9 Fault injection and evidence

Change one variable per run against 15.10. These are expected outcomes awaiting deployment tests.

| Change | Required observation | Evidence |
| --- | --- | --- |
| Page size one, move A3 detection to 01:00 | A1 then A3 exactly once | Snapshot, sort keys, page count |
| Coverage ends at 01:05 | A1 may be reported, list incomplete | Gap and partition status |
| Revoke before next page | Reject cursor without leaking remaining count | Both policy decisions and request IDs |
| Change primary alert version after preview | Conflict, no ticket | Expected and actual versions, action log |
| Two keys race for one primary alert | One active ticket and one creation event | Ticket, outbox row, both receipts |
| Lose notification acknowledgement | Redelivery possible, idempotent receiver processes once | Message ID, attempts, consumption log |

Score evidence retrieval, proposed edits, committed state and downstream completion separately. Fluent answers cannot offset unauthorized access or duplicate tickets.

### 17.10 Reproducing the fixture locally

Run this standalone script with Python 3.8 or later and the built-in sqlite3 module, with assertions enabled. Fixed-width times sort correctly within the single UTC date in this fixture. Production queries spanning dates need full timestamps. Column names come from a fixed list and values use parameter binding.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript('''
CREATE TABLE alerts (
  tenant TEXT, device TEXT, id TEXT, occurred TEXT, detected TEXT, rule TEXT
);
INSERT INTO alerts VALUES
  ('t1','d-1024','A1','00:59','01:00','abnormal-login-v12'),
  ('t1','d-1024','A2','01:05','01:10','abnormal-login-v11'),
  ('t1','d-1024','A3','01:09','01:10','abnormal-login-v12'),
  ('t1','d-1024','A4','01:59','02:00','abnormal-login-v12');
CREATE TABLE investigation_ticket (
  tenant_id TEXT NOT NULL, primary_alert_id TEXT NOT NULL, status TEXT NOT NULL
);
CREATE UNIQUE INDEX one_active_ticket_per_alert
ON investigation_ticket (tenant_id, primary_alert_id)
WHERE status IN ('OPEN', 'IN_PROGRESS');
''')
for clock, expected in [('detected', ['A1','A3']), ('occurred', ['A3','A4'])]:
    sql = f'''SELECT id FROM alerts
              WHERE tenant=? AND device=? AND rule=?
                AND {clock} >= ? AND {clock} < ?
              ORDER BY {clock}, id'''
    args = ('t1','d-1024','abnormal-login-v12','01:00','02:00')
    ids = [row[0] for row in db.execute(sql, args)]
    assert ids == expected, ids
    print(clock, ids)

insert = 'INSERT INTO investigation_ticket VALUES (?, ?, ?)'
db.execute(insert, ('t1','A1','OPEN'))
try:
    db.execute(insert, ('t1','A1','IN_PROGRESS'))
except sqlite3.IntegrityError:
    print('duplicate blocked')
else:
    raise AssertionError('duplicate active ticket')
db.execute(insert, ('t2','A1','OPEN'))
db.execute(insert, ('t1','A1','CLOSED'))
assert db.execute('SELECT count(*) FROM investigation_ticket').fetchone()[0] == 3
db.close()
```

The in-memory SQLite run returned A1 and A3 for detection, A3 and A4 for occurrence, then printed `duplicate blocked`. A second tenant and a closed row were accepted. This checks the interval, rule predicate and conditional uniqueness under sequential inserts. PostgreSQL concurrency, Foundry transactions, permissions and external delivery still require deployment tests under 17.9.

<a id="s18"></a>

## 18. Decisions and review

### 18.1 Architecture decision records

Record context, options, evidence, decision owner, date and reconsideration trigger for each choice.

| Decision | Starting point | Reconsider when |
| --- | --- | --- |
| Serving model | Control plane over existing services | Recurring interactive edits or traversal miss objectives |
| Model format | Typed JSON or YAML and a versioned metamodel | Formal reasoning or interchange is required |
| Registry | Relational revisions and release manifest | Measured graph workloads justify additional indexes |
| Access | Typed client and scoped MCP tools | Consumers require a different supported protocol |
| Metrics | Reference the authoritative semantic layer | No owner exists for a critical measure |
| Routing | Verified provider templates | Repeated patterns justify materialization |
| Actions | Provider commit and risk-based staging | Cross-system recovery needs a dedicated workflow |
| Governance | Version control, CI and review API | Frequent domain editing warrants a dedicated UI |

### 18.2 Design review

Use the following checks before rollout.

- [ ] Owners approve use cases, baseline, terminology and expected outcomes.
- [ ] IDs, interfaces, type constraints, time, masking and source authority are explicit.
- [ ] Relationship cardinality, traversal cost, metric grain and rule versions are tested.
- [ ] Invalid plans, incomplete coverage and unauthorized access fail safely.
- [ ] Provider enforcement, preview, idempotency and external reconciliation are tested.
- [ ] Release dependencies, current revocations, rollback and regression evidence are available.

### 18.3 Open decisions

Who owns each fact and each change? How long can the system lag? Which negative claims require full coverage? Which history must be reproducible? What are the budget, approval threshold, retention and incident responsibilities? Mark unanswered items as unresolved.

### 18.4 Multi-store review

For every route, identify the population, grain, revisions, deletion handling, overlap, missing intervals, precision, time boundaries and access path. Require evidence for exact roll-ups and a recovery plan for expired or inconsistent generations.

### 18.5 Mature-platform review

Confirm that runtime queries cannot deploy rules, backfills cannot trigger production effects, search reports incomplete recall, warehouse publication gates are visible and lakehouse versions are retained. Verify budget enforcement, task cancellation, output expiry, subscription revocation and on-call handoffs.

<a id="s19"></a>

## 19. Sources and scope of evidence

The 2026-12-15 review focused on Foundry, AIP, semantic interchange and MCP. Storage references retained from v8 are further reading. Historical links and product configurations have not all been retested. Pin deployed versions. Registry schemas, planning algorithms, examples and acceptance gates are proposed designs. The samples are not vendor configuration files.

| ID | Source | Scope |
| --- | --- | --- |
| S1 | [Palantir — Ontology architecture](https://www.palantir.com/docs/foundry/object-backend/) | Backend responsibilities |
| S2 | [Palantir — Object types overview](https://www.palantir.com/docs/foundry/object-link-types/object-types-overview/) | Sources and object sets |
| S3 | [Palantir — Action types overview](https://www.palantir.com/docs/foundry/action-types/overview/) | Submission criteria |
| S4 | [dbt — Joins in MetricFlow](https://docs.getdbt.com/docs/build/join-logic) | Join multiplicity |
| S5 | [Snowflake — Overview of semantic views](https://docs.snowflake.com/en/user-guide/views-semantic/overview) | Logical models |
| S6 | [Snowflake — Cortex Analyst Verified Query Repository](https://docs.snowflake.com/en/user-guide/views-semantic/verified-query-repository) | Reviewed question and SQL pairs |
| S7 | [Databricks — Unity Catalog metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views) | Reusable measures |
| S8a | [DataHub — Architecture overview](https://docs.datahub.com/docs/architecture/architecture) | Architecture |
| S8b | [DataHub — The Metadata Model](https://docs.datahub.com/docs/metadata-modeling/metadata-model) | Entity aspects |
| S9 | [W3C — OWL 2 Primer, Second Edition](https://www.w3.org/TR/owl-primer/) | Open-world reasoning |
| S10 | [W3C — Shapes Constraint Language](https://www.w3.org/TR/shacl/) | Graph validation |
| S11 | [Microsoft — GraphRAG indexing overview](https://microsoft.github.io/graphrag/index/overview/) | Text extraction |
| S12a | [Redis — SCAN](https://redis.io/docs/latest/commands/scan/) | Iteration limits |
| S12b | [Redis — EXPIRE](https://redis.io/docs/latest/commands/expire/) | Key expiry |
| S13 | [MySQL 8.4 — Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html) | Consistent reads |
| S14a | [Elastic — Near real-time search](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search) | Refresh visibility |
| S14b | [Elastic — Cardinality aggregation](https://www.elastic.co/docs/reference/aggregations/search-aggregations-metrics-cardinality-aggregation) | Approximate distinct counts |
| S15 | [ClickHouse — Incremental materialized view](https://clickhouse.com/docs/concepts/features/materialized-views/incremental-materialized-view) | Incremental maintenance |
| S16a | [MongoDB — Schema Validation](https://www.mongodb.com/docs/manual/core/schema-validation/) | Document validation |
| S16b | [MongoDB — Read Concern](https://www.mongodb.com/docs/manual/reference/read-concern/) | Read concern |
| S17 | [TiDB v7.1 — Usage Scenarios of Stale Read](https://docs.pingcap.com/tidb/v7.1/stale-read/) | Historical reads |
| S18 | [Apache Doris 3.x — Table Type Overview](https://doris.apache.org/docs/3.x/table-design/data-model/overview/) | Table models |
| S19 | [Apache HBase — ACID Semantics](https://hbase.apache.org/acid-semantics/) | Row guarantees |
| S20 | [Apache Cassandra — Data Definition](https://cassandra.apache.org/doc/stable/cassandra/developing/cql/ddl.html) | Partition and clustering keys |
| S21 | [Apache Hadoop — HDFS Architecture](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html) | File storage |
| S22a | [Apache Flink — Timely Stream Processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/) | Watermarks and lateness |
| S22b | [Apache Flink — Fault Tolerance Guarantees](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/guarantees/) | Source and sink guarantees |
| S23 | [Apache Iceberg — Specification](https://iceberg.apache.org/spec/) | Snapshot semantics |
| S24 | Delta Lake — [Table batch reads and writes](https://docs.delta.io/delta-batch/) · [Table utility commands](https://docs.delta.io/delta-utility/) | Retention and version reads |
| S25 | [Trino — Resource groups](https://trino.io/docs/current/admin/resource-groups.html) | Admission control |
| S26 | [Palantir — Ontology design: Best practices](https://www.palantir.com/docs/foundry/ontology/ontology-best-practices/) | Model design |
| S27 | [Palantir — Interfaces overview](https://www.palantir.com/docs/foundry/interfaces/interface-overview/) | Interface support |
| S28 | [Palantir — Object indexing](https://www.palantir.com/docs/foundry/object-indexing/overview) | Indexing |
| S29 | [Palantir — Derived properties](https://www.palantir.com/docs/foundry/ontology/derived-properties/) | Traversal and expression limits |
| S30 | [Palantir — Ontology SDK (OSDK)](https://www.palantir.com/docs/foundry/ontology-sdk/) | Typed clients |
| S31 | [Palantir — Ontology-augmented generation](https://www.palantir.com/docs/foundry/ontology/ontology-augmented-generation/) | Retrieval context |
| S32 | [dbt — About MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow) | Metric planning |
| S33 | [Apache Ossie — Documentation](https://github.com/apache/ossie/blob/main/docs/index.md) | Model exchange |
| S34 | [Palantir — How user edits are applied](https://www.palantir.com/docs/foundry/object-edits/how-edits-applied) | Edit resolution |
| S35 | [Palantir — Consistency and isolation](https://www.palantir.com/docs/foundry/action-types/consistency-guarantees) | Concurrent actions |
| S36 | [Palantir — Webhooks](https://www.palantir.com/docs/foundry/action-types/webhooks) | External call order |
| S37 | [Palantir — Staged writes](https://www.palantir.com/docs/foundry/logic/staged-writes) | Staging and review |
| S38 | [Palantir — Evaluate Ontology edits](https://www.palantir.com/docs/foundry/aip-evals/ontology-edits) | Edit evaluation |
| S39 | [Apache Ossie (incubating)](https://github.com/apache/ossie) | OSI project history |
| S40 | [MCP HTTP authorization (2025-11-25)](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) | Token audience |
| S41 | [Palantir — Object security policies](https://www.palantir.com/docs/foundry/object-permissioning/object-security-policies) | Object authorization |
| S42 | [Palantir — Action log](https://www.palantir.com/docs/foundry/action-types/action-log) | Action records |
| S43 | [Palantir — Branching the ontology](https://www.palantir.com/docs/foundry/ontologies/branching-ontology) | Change review |
| S44 | [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) | Local commit and delivery |
| S45 | [Palantir — Ontology design anti-patterns](https://www.palantir.com/docs/foundry/ontology/ontology-anti-patterns) | Modeling pitfalls |

<a id="s20"></a>

## 20. Glossary

| Term | Meaning |
| --- | --- |
| Ontology | Explicit concepts, relations and constraints |
| Semantic vs. Kinetic | Domain meaning and controlled behavior |
| Interface | A contract implemented by several object types |
| Derived Property | A property computed against visible inputs |
| Value Type / Struct Type | Constrained value or composite structure |
| OSDK | Ontology SDK, a typed application client |
| Object Data Funnel | Coordinates source changes and edits for object indexing |
| OAG | Ontology-Augmented Generation using governed context |
| Staged Edits | Proposed changes awaiting submission |
| OSI | Open Semantic Interchange, now Apache Ossie (incubating) |
| Semantic Control Plane | Publishes definitions, mappings and capabilities |
| Operational Ontology | An object and action model for business workflows |
| EntityType / Object | A type and a specific instance |
| Logical Dataset / Data Product | An owned population with defined meaning |
| Physical Asset | A concrete table, index, collection, key family or file set |
| Representation | A physical or logical form with known grain and scope |
| Answerability | Ability to satisfy a question under all required conditions |
| Roll-up | Reaggregation using compatible finer-grained state |
| Aggregate State | Intermediate values with merge and finalization rules |
| Data Generation | An identifiable rebuild or migration generation |
| Mapping | A validated link from semantics to data and behavior |
| Capability | A callable operation with declared limits |
| Provider | A system that executes a capability |
| Semantic Plan | Typed business request |
| IR | Intermediate representation for validation and compilation |
| Grain | The business unit represented by one observation |
| Fan-out | Multiplication of rows through a relationship |
| SSOT | Single source of truth for a particular purpose |
| Provenance | Traceable origin, transformations and evidence |
| Coverage | The verified scope of available data |
| Release | Immutable bundle of selected definitions and dependencies |
| Data Publication | A product revision approved for a given scope |
| Result Maturity | Preliminary, stable, published or revised status |
| ExecutionRun | An actual execution and its inputs and outputs |
| Backfill / Replay | Historical processing with a stated purpose and version |
| Input Version Vector | Selected input versions without implied cross-table atomicity |
| Admission Control | Resource checks before and during execution |
| ADR | Architecture decision record |
