# 1. Requirements Gathering

## Q1. What are the functional requirements of an ad-click analytics system?

**Answer pointers:**

- Ingest click events generated when users click advertisements.
- Track clicks against individual advertisements.
- Support aggregation at different levels:
  - Advertisement
  - Campaign
  - Advertiser
  - Country and device type
- Retrieve total clicks over a specified time range.
- Retrieve time-series metrics over a specified time range.
- Identify top-performing advertisements over a given window.
- Support historical reporting and reconciliation.

## Q2. What non-functional requirements would you establish?

**Answer pointers:**

| Requirement | Explanation |
|---|---|
| Accuracy | Click counts must be correct because they influence advertising revenue and billing. |
| Availability | Partial failures should not make the entire analytics system unavailable. |
| Latency | Dashboard metrics should be available within a few minutes, preferably around one minute. |
| Scalability | Support increasing click volumes and traffic spikes. |
| Durability | Avoid losing accepted click events. |
| Fault tolerance | Recover from consumer, broker, and database failures. |
| Cost efficiency | Store and process large event volumes economically. |

> **Important interview distinction:** Accuracy and freshness are different. A dashboard can be slightly delayed while still eventually producing accurate counts.

## Q3. What do you mean by accuracy in an analytics system?

**Answer pointers:**

- Avoid counting the same business event twice.
- Handle delayed and out-of-order events.
- Ensure failed processing can be replayed.
- Reconcile aggregated results against raw events.
- Define how invalid, fraudulent, or filtered clicks affect the metric.
- Establish a clear metric definition: raw clicks versus validated clicks.

# 2. Back-of-the-envelope Estimation

## Q4. How would you estimate ingestion throughput?

Given 50 million clicks per day:

$$
EPS = \frac{50{,}000{,}000}{86{,}400}
$$

$$
EPS \approx 579
$$

Assuming a peak multiplier of 5:

$$
Peak\ EPS \approx 2{,}900
$$

**Answer pointers:**

- Average traffic is approximately 580 events/sec.
- Peak traffic is approximately 2,900 events/sec.
- Design ingestion capacity for peak traffic, with additional headroom.
- Consider burst duration, not just peak QPS.

## Q5. How would you estimate daily storage?

Assume each click event is 0.5 KB.

$$
50M \times 0.5KB = 25GB/\text{day}
$$

With a replication factor of 3:

$$
25 \times 3 = 75GB/\text{day}
$$

For seven days of replicated retention:

$$
75 \times 7 = 525GB
$$

**Answer pointers:**

- Raw event storage: 25 GB/day.
- Replicated storage: approximately 75 GB/day.
- Include metadata, indexes, compression, and storage overhead in the actual estimate.
- Estimate aggregated storage separately.
- Consider retention and archival policies.

## Q6. How do capacity estimates influence architecture decisions?

| Estimate | Architectural decision |
|---|---|
| Peak EPS | Ingestion service capacity |
| Event size | Network bandwidth |
| Daily storage | Storage infrastructure |
| Retention | Kafka and object storage policies |
| Replication | Fault tolerance and disk requirements |
| Aggregation cardinality | Database and table design |
| Dashboard QPS | Caching and read scalability |

> **Interview tip:** Don't stop after calculating numbers. Explain which architectural decisions those numbers influence.

# 3. Data Model and API Design

## Q7. What should an individual click event contain?

**Our proposed schema:**

```java
class AdClickEvent {
    UUID eventId;

    String adId;
    String campaignId;
    String advertiserId;

    String userId;
    String country;
    String deviceType;
    String ipAddress;

    Instant eventTimestamp;
    Instant ingestionTimestamp;
}
```

**Answer pointers:**

- eventId: uniquely identifies an individual click event.
- adId: ad-level aggregation.
- campaignId: campaign-level aggregation.
- advertiserId: advertiser-level aggregation.
- eventTimestamp: actual time of the click.
- ingestionTimestamp: time our backend received the event.
- country, deviceType: analytical dimensions.
- userId, ipAddress: fraud detection and user-level analytics, subject to privacy requirements.

## Q8. Why do we need both event timestamp and ingestion timestamp?

**Answer pointers:**

- Event timestamp determines the actual event-time aggregation window.
- Ingestion timestamp tells us when the system received the event.
- Their difference gives ingestion delay.
- Helps detect delayed events.
- Supports debugging and operational monitoring.

$$
Delay = IngestionTimestamp - EventTimestamp
$$

## Q9. How would you generate a unique event ID?

This is a question we raised but haven't fully resolved yet.

**Answer pointers:**

- Generate a unique ID at the trusted event-generation layer, preferably when the click is first captured.
- A UUIDv4 or suitably generated UUIDv7 is a reasonable option.
- Reuse the same event ID across retries of the same click.
- Do not generate a new ID on every retry.
- The backend should validate and preserve the ID.
- A unique event ID identifies a business event; it does not itself prevent duplicates.

**Example:**

First attempt:

```
event_id = click-123
```

Retry after timeout:

```
event_id = click-123
```

> A UUID alone cannot tell us whether two separate requests represent the same real-world click. That depends on the event-generation and retry contract.
>
> Also, client-generated identifiers should not be trusted as proof that a click is legitimate. The backend must validate the event and apply fraud controls.

## Q10. How would you design the API to retrieve click metrics?

**Proposed API:**

```
GET /v1/ads/{adId}/metrics/clicks
    ?from=2026-11-14T10:00:00Z
    &to=2026-11-14T11:00:00Z
```

**Minimal response:**

```json
{
  "adId": "ad_123",
  "clickCount": 12500
}
```

**For time-series data:**

```
GET /v1/ads/{adId}/metrics/clicks
    ?from=...
    &to=...
    &granularity=HOUR
```

**Response:**

```json
{
  "adId": "ad_123",
  "clickCount": 12500,
  "dataPoints": [
    {
      "from": "2026-11-14T10:00:00Z",
      "to": "2026-11-14T11:00:00Z",
      "count": 6200
    },
    {
      "from": "2026-11-14T11:00:00Z",
      "to": "2026-11-14T12:00:00Z",
      "count": 6300
    }
  ]
}
```

**Answer pointers:**

- Use GET for read-only metrics retrieval.
- Make the metric explicit in the resource path.
- Use UTC timestamps.
- Prefer half-open intervals: [from, to).
- Validate time ranges.
- Make granularity optional.
- Return total count by default.
- Return data points when the client requests a time-series breakdown.
- Include authorization checks to ensure advertisers can access only their own metrics.

## Q11. Why do we need granularity?

**Answer pointers:**

Granularity determines the resolution of time-series results.

For example:

- MINUTE: minute-level breakdown.
- HOUR: hourly breakdown.
- DAY: daily breakdown.

Granularity and storage granularity are separate decisions.

You can store minute-level aggregates and derive hourly or daily results by summing minute-level records.

Multiple rollup levels can improve query performance but introduce additional storage and consistency complexity.

## Q12. Why return individual data points instead of only total clicks?

**Answer pointers:**

- Total clicks provide a summary.
- Data points show performance trends.
- Advertisers need to identify traffic spikes and dips.
- Supports graphs and time-series analysis.
- Helps identify suspicious traffic patterns.

Support both rather than forcing every client to retrieve a large time series.

# 4. Database Fundamentals and Raw-Event Storage

## Q13. What is the difference between OLTP and OLAP databases?

| OLTP | OLAP |
|---|---|
| Transactional workloads | Analytical workloads |
| Frequent small reads/writes | Large scans and aggregations |
| Row-oriented storage is common | Column-oriented storage is common |
| Low-latency transactions | High-throughput analytical queries |

**PostgreSQL, MySQL**  **ClickHouse, BigQuery, Snowflake**

**Why ClickHouse?**

Our workload involves:

- Large-scale event aggregation.
- Grouping by advertisement and time.
- Filtering by country and device.
- Time-series analytical queries.

ClickHouse's columnar storage, compression, sorting, and analytical execution make it a strong candidate.

## Q14. What is columnar storage, and why is it useful?

**Answer pointers:**

- Row-oriented storage stores all fields of a row together.
- Columnar storage stores values of the same column together.
- Analytical queries often access only a few columns.
- Columnar storage reduces unnecessary disk reads.
- Similar values compress efficiently.
- Particularly useful for aggregations over large datasets.

## Q15. What should the raw events table contain?

**Our proposed schema:**

```sql
CREATE TABLE raw_click_events
(
    event_id UUID,
    ad_id String,
    campaign_id String,
    advertiser_id String,
    user_id String,
    event_timestamp DateTime64(3, 'UTC'),
    ingestion_timestamp DateTime64(3, 'UTC'),
    country LowCardinality(String),
    device_type LowCardinality(String),
    ip_address IPv6
)
ENGINE = MergeTree
PARTITION BY toYYYYMMDD(event_timestamp)
ORDER BY (ad_id, event_timestamp);
```

> This is an illustrative starting schema, not a finalized production DDL.

## Q16. Why store raw events separately from aggregated data?

**Important design decision**

**Answer pointers:**

Raw events:

- Durable historical event records.
- Reconciliation and auditing.
- Rebuilding aggregates.
- Investigating missing or duplicate events.
- Fraud investigations.

Aggregated tables:

- Dashboard query serving.
- Fast count retrieval.
- Time-series queries.
- Top-ad queries.

Normal dashboard queries should not scan raw events.

## Q17. What is the difference between partitioning and sharding?

**This was an important conceptual discussion.**

**Partitioning:**

- Splits a dataset into smaller logical or physical pieces.
- Can happen within one database server.
- Helps query pruning and data management.

**Sharding:**

- Distributes data across multiple independent database servers.
- Enables horizontal scaling of storage and processing.
- Requires a strategy for distributing and routing queries.

**Example:**

Suppose we have 100 million users and 10 partitions distributed evenly across 5 servers.

- 10 logical partitions.
- 2 partitions per server.
- 5 database servers.

This architecture uses both partitioning and sharding.

> **Important:** partitioning does not automatically imply distribution across servers.

## Q18. When does a database create partitions?

**Answer pointers:**

- Depends on the database's partitioning strategy.
- Can be based on time ranges, hash values, or other partitioning expressions.
- In ClickHouse, partition values are derived from PARTITION BY.
- It does not automatically create partitions whenever the table reaches a fixed size threshold.
- Partitioning and physical data parts are different concepts.

## Q19. What is the difference between a partition and a data part in ClickHouse?

**Answer pointers:**

- A partition groups data according to the partitioning expression.
- A data part is a physical immutable storage unit.
- Inserts create new data parts.
- Background merges combine smaller parts.
- Too many tiny inserts create excessive parts and merge overhead.
- Batch ingestion is generally preferable.

## Q20. How would you choose the raw events table's sorting key?

**Our proposed starting point:**

```
ORDER BY (ad_id, event_timestamp)
```

**Answer pointers:**

- Align the sorting key with common query patterns.
- ad_id first helps ad-scoped reconciliation.
- event_timestamp second helps time-range filtering.
- ClickHouse uses sparse indexes based on the sorting key.
- An event ID at the end is optional and does not make event-ID-only lookups efficient.

## Q21. How would you choose raw-event retention?

**Answer pointers:**

- Consider reconciliation requirements.
- Consider legal and privacy requirements.
- Consider storage costs.
- Use TTL policies for automatic expiration.
- Archive older raw events to cheaper object storage when necessary.
- Keep enough historical data to rebuild aggregates within the required recovery horizon.

# 5. Ingestion Architecture

## Q22. Describe the end-to-end ingestion flow.

**This is where we paused in the actual interview.**

**Our proposed architecture should be:**

```
Publisher Website / Mobile App

User clicks an advertisement


Ingestion API

Validation, event ID, ingestion timestamp


Kafka: Raw Click Events


Raw Event Writer

Batch inserts


Raw Events Store



Stream Aggregator

Deduplication and aggregation


Aggregated Output

Kafka topic or transactional sink


Aggregate Writer


Aggregated Tables
```

> An important correction to our initial discussion: the raw-event writer and stream aggregator should consume from Kafka independently. Aggregation should not depend on the raw database writer completing successfully.
>
> This prevents the raw database from becoming a bottleneck in the real-time aggregation pipeline.

## Q23. What does the ingestion service do?

**Answer pointers:**

1. Receives the click request.
2. Validates required fields.
3. Validates the ad and campaign context as appropriate.
4. Preserves the stable event ID.
5. Assigns a trusted ingestion timestamp.
6. Adds relevant source metadata.
7. Publishes the event to Kafka.
8. Returns an acknowledgment after successful durable publication.

> Don't acknowledge an event as accepted before the required durability condition is satisfied.

## Q24. Should the ingestion service generate the event ID?

**Answer pointers:**

- Ideally, the trusted click-generation layer creates a stable ID when the click is first captured.
- A UUID is one possible implementation.
- Every retry must reuse that ID.
- The ingestion service should preserve it and validate its format.
- If the client cannot generate a stable ID, the backend can issue an idempotency token or establish an equivalent retry contract.
- A new ID on every retry defeats deduplication.

## Q25. What delivery guarantee should we use from ingestion to raw storage?

**Answer pointers:**

- At-least-once delivery is a reasonable default.
- The raw writer should tolerate redelivery.
- Use stable event IDs and deduplication.
- Batch writes to ClickHouse.
- Commit Kafka offsets only after the sink has durably accepted the corresponding batch.
- Define replay and recovery behavior.

> We don't need end-to-end exactly-once semantics for every component if the sink provides idempotent business outcomes.

# 6. Kafka and Distributed Processing

**This is one of the most important sections for your interview preparation.**

## Q26. Why introduce Kafka instead of writing directly to the database?

**Answer pointers:**

- Decouples ingestion from downstream consumers.
- Buffers traffic spikes.
- Supports independent consumers.
- Enables replay.
- Provides durable event storage within configured retention.
- Allows horizontal scaling of processing workers.
- Prevents downstream database outages from immediately blocking ingestion, subject to broker capacity.

## Q27. What is the difference between at-most-once, at-least-once, and exactly-once?

| Guarantee | Behavior |
|---|---|
| At-most-once | Events may be lost but aren't processed more than once within the defined boundary. |
| At-least-once | Events aren't silently skipped under the assumed failure model, but may be processed multiple times. |
| Exactly-once | Each event contributes to the defined processing result exactly once within a specified boundary. |

## Q28. Does Kafka exactly-once automatically deduplicate duplicate client events?

**Answer:** No.

**Answer pointers:**

- Kafka sees two separately published records as two events.
- Exactly-once processing does not identify duplicate real-world clicks.
- Use a stable event_id.
- Maintain business-level deduplication state.
- Ignore already-processed events.

## Q29. How does Kafka Streams provide exactly-once processing?

**High-priority revision topic**

This is the question I specifically want you to master.

**Answer pointers:**

- Kafka transactions coordinate output records and input offsets.
- Kafka Streams also coordinates state-store changelog updates.
- read_committed consumers see only committed transactional output.
- Crash before commit: transaction aborts and input can be replayed.
- Crash after commit: output and offsets are already committed.
- This prevents duplicate processing results within the Kafka-managed boundary.

**Critical limitation:**

Kafka's exactly-once guarantees do not automatically cover arbitrary external database writes.

## Q30. How do you prevent double counting if the processor crashes after updating an aggregate but before committing the offset?

**Must-master question**

Consider:

1. Consume click-123
2. Increment count from 100 to 101
3. Crash before offset commit
4. Kafka redelivers click-123

**Answer pointers:**

Use an idempotent sink.

**For a transactional relational database:**

```sql
BEGIN;

INSERT INTO processed_events(event_id)
VALUES ('click-123')
ON CONFLICT DO NOTHING;

-- Increment only if the insert succeeded.

UPDATE ad_aggregates
SET click_count = click_count + 1
WHERE ad_id = 'ad-456';

COMMIT;
```

The deduplication record and aggregate update must be in the same transaction.

**On redelivery:**

- The unique event ID already exists.
- The insert does nothing.
- The aggregate is not incremented again.

**On transaction rollback:**

- Neither operation persists.
- The event can be safely replayed.

## Q31. What if the sink is ClickHouse instead of PostgreSQL?

**Must-master question**

We discussed this explicitly, and you should be able to explain why the previous answer cannot simply be copied.

**Answer pointers:**

- ClickHouse is an OLAP database, not a conventional transactional OLTP database.
- Do not assume standard ACID transactions and unique constraints.
- Consider deterministic insert deduplication tokens for supported insert workflows.
- Consider idempotent batch writes and stable batch identifiers.
- Consider maintaining durable deduplication state in a separate transactional system if needed.
- Use materialized views or aggregation engines carefully, understanding their retry and deduplication limitations.

> The correct solution depends on the exact ClickHouse table engine and ingestion pattern.

## Q32. What is the difference between exactly-once processing and exactly-once business outcomes?

**Answer pointers:**

- Exactly-once processing describes guarantees within a processing system.
- Exactly-once business outcomes concern the final effect on business data.
- External side effects require their own idempotency or transactional mechanism.
- Client retries can create duplicate business events even when Kafka processing is exactly once.

# 7. Kafka Partitioning and Sharding

## Q33. How would you choose the Kafka partition key?

We discussed hashing by ad_id.

```
partition = hash(ad_id) % number_of_partitions
```

**Answer pointers:**

- All events for the same advertisement go to the same partition.
- Preserves partition-level ordering for that advertisement.
- Allows parallel processing across advertisements.
- Does not guarantee perfectly even traffic distribution.
- Popular advertisements can create hot partitions.

**Alternative:** partition by event_id.

- More uniform distribution is generally possible.
- Events belonging to the same advertisement can reach different partitions.
- Aggregation may require coordination across consumers.

> **Interview trade-off:** Choose the partition key based on ordering, aggregation parallelism, and workload skew.

## Q34. How many Kafka partitions should we create?

**Answer pointers:**

Consider:

- Peak event throughput.
- Throughput per consumer.
- Number of consumers.
- Required processing parallelism.
- Broker capacity.
- Future growth.

Don't derive the partition count solely from the number of events per second.

A partition is also the maximum unit of parallelism for a consumer group.

## Q35. What happens if one advertisement generates most of the traffic?

**Answer pointers:**

- Hashing by ad ID can create a hot partition.
- Monitor per-partition throughput and consumer lag.
- Consider a compound key such as (ad_id, bucket_id) to distribute a hot ad's traffic.
- This sacrifices single-partition ordering for that ad.
- Use downstream aggregation to combine partial counts.

## Q36. What is the difference between Kafka partitioning and database sharding?

**Answer pointers:**

- Kafka partitions distribute messages within a topic.
- Database sharding distributes stored records across database servers.
- Both enable horizontal scalability.
- Their routing strategies and consistency implications are different.

## Q37. What happens when a Kafka consumer crashes?

**Answer pointers:**

- Kafka detects the consumer failure through group membership and heartbeats.
- A rebalance occurs.
- Partitions are reassigned.
- The new consumer resumes from committed offsets.
- Uncommitted events may be redelivered.
- Consumers and sinks must tolerate duplicate processing.

## Q38. How would you handle Kafka consumer lag?

**Answer pointers:**

- Monitor lag per partition.
- Check processing throughput and incoming event rate.
- Scale consumers up to the partition limit.
- Optimize processing and batch sizes.
- Increase partitions if appropriate.
- Investigate hot partitions and slow database writes.
- Avoid scaling consumers blindly when the sink is the bottleneck.

# 8. Stream Processing and Aggregation

**This is the next major section of our interview. We haven't designed it fully yet.**

## Q39. How would you aggregate click events in real time?

**Answer pointers:**

- Use a stream-processing framework such as Kafka Streams, Flink, or Spark Structured Streaming.
- Consume raw click events from Kafka.
- Validate and deduplicate events.
- Group events by aggregation dimensions.
- Apply event-time windows.
- Maintain incremental aggregation state.
- Publish aggregation updates or results to a downstream sink.

**Potential aggregation key:**

```
(ad_id, country, device_type, time_bucket)
```

The exact dimensions depend on the dashboard requirements.

## Q40. Why use event time instead of processing time?

**Important concept**

**Answer pointers:**

- Event time represents when the click actually happened.
- Processing time represents when the stream processor handled it.
- Network delays can cause events to arrive late.
- Processing-time aggregation can put delayed events in incorrect windows.
- Event-time aggregation preserves the actual temporal meaning of the metric.

**Example:**

```
Click happened:       10:00 AM
Reached our system:   10:03 AM
Processed:            10:04 AM
```

The click belongs to the 10:00 AM window, not the 10:04 AM window.

## Q41. How would you handle late-arriving events?

**Answer pointers:**

- Use event-time windows.
- Configure an allowed lateness period.
- Maintain window state for the configured period.
- Update the corresponding historical aggregate when a late event arrives.
- Define what happens when events arrive beyond the allowed lateness.
- Support reconciliation or correction workflows.

> **Important:** Watermarks are estimates of event-time completeness, not proof that no more late events will arrive.

## Q42. What is a watermark?

**Answer pointers:**

- A watermark represents the stream processor's estimate of event-time progress.
- It helps determine when a window is sufficiently complete.
- It allows the system to manage late events and release state.
- It does not guarantee that an older event cannot arrive later.

## Q43. What windowing strategy would you use?

**Understand these three:**

| Window | Behavior | Example |
|---|---|---|
| Tumbling | Fixed, non-overlapping intervals | Every 1 minute |
| Sliding | Overlapping intervals | Every 5 minutes, updated every minute |
| Session | Groups activity separated by inactivity gaps | User activity sessions |

For our system, tumbling windows are a natural starting point for minute-level aggregates.

For queries such as the last 10 minutes, we can combine minute-level aggregates.

## Q44. How would you support the last 10 minutes, last hour, and last day?

**Answer pointers:**

- Maintain minute-level aggregates.
- Sum the relevant minute buckets for short and medium windows.
- Introduce hourly or daily rollups if query volume or latency justifies them.
- Avoid repeatedly scanning raw events.
- Handle partially completed windows carefully.

## Q45. How would you calculate top-performing advertisements?

**Answer pointers:**

- Maintain click counts grouped by advertisement.
- Aggregate counts over the requested time window.
- Rank advertisements by count.
- Use a top-K algorithm or query-time ranking depending on cardinality and freshness requirements.
- Consider distributed aggregation across partitions or shards.
- Handle ties and define ranking semantics.

**A possible query:**

```sql
SELECT
    ad_id,
    SUM(click_count) AS total_clicks
FROM ad_minute_aggregates
WHERE time_bucket >= now() - INTERVAL 1 HOUR
GROUP BY ad_id
ORDER BY total_clicks DESC
LIMIT 10;
```

## Q46. How would you handle duplicate events inside the stream processor?

**Answer pointers:**

- Maintain a deduplication key based on event_id.
- Use stateful stream processing.
- Maintain the IDs for an appropriate retention period.
- Ignore events already processed.
- Coordinate state updates and output commits.
- Understand the cost of keeping millions of event IDs in memory or durable state.

> Don't assume that hashing by ad ID automatically solves deduplication.

# 9. Aggregated Storage and ClickHouse

## Q47. What should the minute-level aggregation table contain?

**A possible schema:**

```sql
CREATE TABLE ad_minute_aggregates
(
    ad_id String,
    campaign_id String,
    advertiser_id String,
    time_bucket DateTime,
    country LowCardinality(String),
    device_type LowCardinality(String),
    click_count UInt64
)
ENGINE = SummingMergeTree
PARTITION BY toYYYYMMDD(time_bucket)
ORDER BY
(
    ad_id,
    time_bucket,
    country,
    device_type
);
```

> This is a starting design. The engine and sorting key need to match the chosen aggregation-write strategy and query patterns.

**Answer pointers:**

- Include the grouping dimensions.
- Include the time bucket.
- Store the aggregated metric.
- Choose a suitable table engine.
- Choose partitioning and sorting based on query patterns.

## Q48. Why use an aggregated table instead of querying raw events?

**Answer pointers:**

- Much smaller data volume.
- Faster dashboard queries.
- Lower disk I/O.
- Less computational work.
- Predictable query latency.

## Q49. How do you update aggregated counts in ClickHouse?

**Answer pointers:**

- Understand MergeTree-family engines.
- SummingMergeTree can combine rows with matching sorting keys during background merges.
- Background merging is asynchronous.
- Queries must account for potentially unmerged rows, often using sum(click_count) and appropriate grouping.
- Don't assume every inserted row is immediately physically merged.

## Q50. How would you choose between MergeTree, SummingMergeTree, and AggregatingMergeTree?

| Engine | Typical use |
|---|---|
| MergeTree | General analytical storage |
| SummingMergeTree | Summing numeric metrics |
| AggregatingMergeTree | Storing aggregate states, such as complex aggregate functions |

> Understand the difference between storing raw aggregate values and storing aggregate function states.

## Q51. How would you handle corrections to already aggregated data?

**Answer pointers:**

- Use signed adjustments or compensating records where supported by the design.
- Rebuild affected aggregation windows when necessary.
- Use versioned aggregate snapshots or controlled replacement strategies.
- Ensure downstream consumers don't apply corrections twice.
- Keep raw events available for reconciliation.

## Q52. Should we maintain minute, hourly, and daily aggregates?

**Answer pointers:**

- Minute-level aggregation is a reasonable starting point.
- Hourly and daily rollups can reduce query work.
- Additional rollups increase storage and processing complexity.
- Late-event corrections must propagate to every affected rollup.
- Choose based on query latency, query volume, and data cardinality.

# 10. Query-Serving Architecture and API Optimization

## Q53. How does the dashboard retrieve metrics?

**Answer pointers:**

```
Dashboard
    |
    v
Metrics API
    |
    v
Query Service
    |
    v
Aggregated ClickHouse Tables
    |
    v
Response
```

- Authenticate the advertiser.
- Validate query parameters.
- Select the appropriate aggregation table.
- Execute the analytical query.
- Return totals or time-series data.

## Q54. How would you optimize dashboard query latency?

**Answer pointers:**

- Pre-aggregated tables.
- Appropriate sorting keys.
- Partition pruning.
- Materialized views where useful.
- Query caching for frequently requested windows.
- Limit expensive arbitrary time-range queries.
- Control concurrency and query resource usage.

## Q55. Would you introduce Redis caching?

**Answer pointers:**

**Potentially, yes.**

**Good candidates:**

- Frequently requested campaign metrics.
- Top-performing advertisements.
- Repeated dashboard queries.
- Recent aggregate snapshots.

**Trade-offs:**

- Cache invalidation.
- Stale metrics.
- Additional infrastructure.
- Memory cost.

For rapidly changing metrics, short TTLs or explicit version-based invalidation may be appropriate.

## Q56. How would you support campaign-level aggregation?

**Answer pointers:**

**Two possibilities:**

1. Aggregate directly by campaign_id.
2. Retrieve individual ad-level aggregates and sum them.

Direct campaign-level pre-aggregation is usually more efficient when campaign-level queries are frequent.

**The API could be:**

```
GET /v1/campaigns/{campaignId}/metrics/clicks
    ?from=...
    &to=...
```

Avoid repeatedly summing millions of ad records for common campaign dashboards.

## Q57. How would you support filtering by country and device?

**Answer pointers:**

- Include these dimensions in aggregation keys where needed.
- Support corresponding API query parameters.
- Choose sorting keys based on common filters.
- Be mindful of cardinality explosion.
- Don't create every possible dimension combination without understanding query requirements.

## Q58. How would you support arbitrary time windows efficiently?

**Answer pointers:**

- Use minute-level aggregation as a base.
- Combine complete buckets.
- Handle partial first and last buckets correctly.
- Consider reading raw events for partial intervals if exact boundary precision is necessary and minute-level data is insufficient.
- Introduce additional rollups when justified.

# 11. Reliability, Failure Handling and Recovery

**This section is especially important because our NFRs emphasize correctness and availability.**

## Q59. What happens if the raw database goes down?

**Answer pointers:**

- Kafka continues buffering events within available capacity and retention.
- Raw writer retries.
- Consumer offsets should not advance past unpersisted events.
- Monitor lag and disk capacity.
- Resume consumption after recovery.
- Define what happens if the outage exceeds Kafka retention.

## Q60. What happens if the aggregation database goes down?

**Answer pointers:**

- Aggregation processing can continue if its downstream output is durable and has sufficient capacity.
- Buffer aggregate results in Kafka where appropriate.
- Pause or slow consumption when necessary.
- Retry writes.
- Replay after recovery.
- Ensure sink idempotency.

## Q61. How would you recover if aggregated data is corrupted?

**Answer pointers:**

- Identify the affected time range and aggregation dimensions.
- Retrieve raw events from durable storage.
- Replay them through the aggregation pipeline.
- Rebuild affected aggregates.
- Avoid double-counting existing valid results.
- Verify the rebuilt counts against reconciliation checks.

## Q62. What happens if Kafka runs out of disk space?

**Answer pointers:**

- Monitor disk utilization and retention.
- Apply backpressure.
- Scale broker storage or cluster capacity.
- Investigate slow consumers.
- Ensure replication and retention policies are appropriate.
- Alert before disk exhaustion.

## Q63. What if a consumer keeps failing on one particular event?

**Answer pointers:**

- Retry transient failures with backoff.
- Distinguish transient errors from poison messages.
- Send permanently failing messages to a dead-letter topic when appropriate.
- Record error context.
- Provide controlled replay.
- Don't silently discard events.

## Q64. How would you handle data reconciliation?

**Answer pointers:**

- Compare raw event counts with aggregated counts.
- Reconcile per ad, campaign, and time bucket.
- Identify missing or duplicate aggregation.
- Rebuild affected windows.
- Maintain reconciliation jobs and discrepancy metrics.
- Define how corrections become visible to dashboard consumers.

## Q65. What if the entire aggregation pipeline needs to be replayed?

**Answer pointers:**

- Preserve raw events or durable source events.
- Create a new consumer group or controlled replay workflow.
- Replay from the appropriate offsets or archived event range.
- Use isolated output tables or versioned aggregates.
- Validate results before switching dashboard reads.
- Avoid mixing replayed data with production counts without a deduplication or replacement strategy.

# 12. Scalability, Monitoring and Operational Considerations

## Q66. How would you scale the ingestion service?

**Answer pointers:**

- Stateless ingestion instances.
- Horizontal scaling behind a load balancer.
- Batch publication to Kafka where suitable.
- Connection pooling.
- Rate limiting and backpressure.
- Monitor request latency, failures, and Kafka publish latency.

## Q67. How would you scale the aggregation service?

**Answer pointers:**

- Increase Kafka partition count when necessary.
- Increase consumer instances up to available partition parallelism.
- Optimize aggregation state.
- Use local state stores and checkpoints.
- Watch for skew and hot keys.
- Benchmark processing throughput.

## Q68. What metrics would you monitor?

| Component | Important metrics |
|---|---|
| Ingestion | Requests/sec, error rate, latency |
| Kafka | Consumer lag, broker disk, replication health |
| Stream processor | Processing rate, checkpoint duration, late events |
| Raw writer | Insert latency, batch size, retries |
| ClickHouse | Query latency, disk usage, merge activity |
| Aggregates | Reconciliation discrepancies, freshness |
| API | p50, p95, p99 latency, error rate |

## Q69. How would you detect inaccurate metrics?

**Answer pointers:**

- Compare raw and aggregated counts.
- Track duplicate-event rates.
- Track late-event rates.
- Monitor missing windows.
- Alert on unexpected count discrepancies.
- Run periodic reconciliation.

## Q70. How would you manage cost?

**Answer pointers:**

- Compress raw event data.
- Batch inserts.
- Use appropriate retention.
- Archive historical events.
- Avoid excessive aggregation dimensions.
- Use pre-aggregation selectively.
- Use TTL and storage tiers.
- Right-size Kafka partitions, brokers, and ClickHouse nodes.

# 13. Advanced SDE-3 Follow-up Questions

These are questions that can distinguish a candidate who understands the architecture from one who can reason about production failure scenarios.

| Question | What your answer should cover |
|---|---|
| What if one ad receives 40% of all clicks? | Hot partitions, skew, key splitting |
| What if a click arrives 24 hours late? | Watermarks, allowed lateness, reconciliation |
| What if a campaign changes ownership? | Metadata consistency and historical attribution |
| What if a campaign is deleted? | Historical data retention and referential semantics |
| How do you avoid inconsistent minute and hourly aggregates? | Single source of truth, rollups, correction propagation |
| What if an advertiser requests a 2-year report? | Archival, rollups, historical query optimization |
| What if the same event arrives with two different IDs? | Business-level deduplication limitations and fraud heuristics |
| How do you support exactly-once aggregation across multiple databases? | Transaction boundaries, idempotency, outbox/inbox patterns |
| How do you handle regional failures? | Replication, disaster recovery, replay |
| How do you prevent one advertiser from overwhelming the system? | Quotas, isolation, rate limiting |
| How do you handle schema evolution? | Schema registry, backward compatibility, versioning |
| How do you handle GDPR deletion requirements? | PII minimization, retention, deletion propagation |

# 14. Your Highest-Priority Revision List

These are the questions I'd prioritize before an actual HLD interview. They cover the areas where you need the strongest conceptual clarity.

**Priority 1 — Must master**

**Critical**

- [ ] How does Kafka exactly-once processing work?
- [ ] Why doesn't Kafka exactly-once guarantee external database writes?
- [ ] How do you prevent double counting after a consumer crash?
- [ ] How do you implement atomic deduplication and aggregate updates?
- [ ] How does ClickHouse differ from a transactional relational database?
- [ ] How do you handle late-arriving events and event-time windows?
- [ ] How do you choose Kafka partition keys and handle hot partitions?

**Priority 2 — Strong SDE-2/SDE-3 depth**

**Important**

- [ ] Difference between partitioning and sharding
- [ ] OLTP vs OLAP and columnar storage
- [ ] ClickHouse MergeTree engine variants
- [ ] Data parts, partition pruning and sorting keys
- [ ] Watermarks and allowed lateness
- [ ] Tumbling vs sliding windows
- [ ] Materialized views and pre-aggregation
- [ ] Idempotent database sinks and replay

**Priority 3 — Architecture completion**

**Follow-up**

- [ ] Design ingestion API and acknowledgment semantics
- [ ] Design complete raw and aggregate table schemas
- [ ] Design campaign and top-ad queries
- [ ] Handle database and broker outages
- [ ] Design historical replay and reconciliation
- [ ] Caching and dashboard query optimization
- [ ] Monitoring, capacity growth and disaster recovery

# 15. A Few Answers You Should Be Able to Deliver Perfectly

These are particularly important because they are easy to get wrong in an interview.

**A. Exactly-once processing**

Kafka supports exactly-once processing through transactional producers and coordinated offset commits. Kafka Streams can atomically commit output records, consumed offsets, and state-store changelog updates. However, these guarantees are bounded to Kafka-managed processing. External database writes require additional idempotency or transactional mechanisms to prevent duplicate business effects.

**B. Database partitioning vs sharding**

Partitioning divides a dataset into smaller logical or physical segments. Sharding distributes data across independent database servers. A sharded database can also partition data within each shard. They are complementary concepts, not mutually exclusive alternatives.

**C. Raw events vs aggregated storage**

Raw events are our durable historical source for reconciliation, auditing, and rebuilding aggregates. Aggregated tables are optimized for dashboard queries. We should keep these responsibilities separate so that dashboard traffic doesn't repeatedly scan raw click events.

**D. Event time vs ingestion time**

Event time determines which aggregation window a click belongs to. Ingestion time tells us when our system received it. We need both to handle delayed events correctly and monitor ingestion latency.

**E. Why OLAP?**

Our workload involves analytical queries over large volumes of click data. A columnar OLAP database such as ClickHouse is suitable because it supports efficient scans, compression, filtering, and aggregations. A transactional database would be a better fit for workloads requiring frequent small transactional updates and strong relational constraints.

# 16. How We'll Complete This Interview

We have covered requirements, estimates, event modeling, APIs, raw storage fundamentals, Kafka fundamentals, and the beginning of ingestion architecture.

We haven't yet completed the actual architecture design. The remaining interview should follow this sequence:

1. Complete ingestion design
   - API contract, validation, event ID generation, Kafka publishing, acknowledgments, retries.
2. Finalize Kafka architecture
   - Topics, partitions, replication, partition keys, consumer groups.
3. Design the aggregation service
   - Deduplication, event-time windows, watermarks, late events, state management.
4. Finalize database schemas
   - Raw events, minute aggregates, optional rollups, sorting and partitioning.
5. Complete end-to-end architecture
   - Connect all components and explain the complete data flow.
6. Deep dives
   - Failure recovery, correctness, top-K queries, scaling, caching, and reconciliation.
7. Final interview review
   - Defend architectural choices, explain trade-offs, and handle interviewer challenges.

> My recommendation: Don't memorize all 70 questions as isolated answers. Master the seven critical questions first, and then understand how each architectural component connects to the next.
>
> The most important thing I want you to improve is moving from knowing which components to use to explaining why those components are needed, what guarantees they provide, and what happens when they fail.