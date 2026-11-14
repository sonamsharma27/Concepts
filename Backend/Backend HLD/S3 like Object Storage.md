# S3-like Object Storage — SDE-2/SDE-3 Interview Preparation Notes

Let's consolidate our entire discussion into an interview-preparation document.

The objective is not just to remember the answers. It is to develop a structured way of thinking so that, when an interviewer introduces a new failure scenario, you can reason through it independently.

I'd divide this preparation into four parts:

1. Questions we discussed, with the points your answers should cover.
2. Important concepts and architectural decisions to remember.
3. Additional interview questions we haven't explored yet.
4. A checklist for presenting the complete S3 architecture in an interview.

---

## Part 1. Questions we discussed

### 1. Requirements gathering

#### Q1. What functional requirements would you clarify with the interviewer?

Your answer should cover:

- Create a bucket.
- Upload an object.
- Download an object.
- List objects within a bucket.
- Delete an object.
- Support object versioning.
- Multipart uploads for large objects.
- Potentially support object metadata and range-based reads.

We explicitly included versioning in our scope.

#### Q2. What clarifying questions should you ask before finalizing requirements?

Base your questions on:

| Area | Questions to ask |
| --- | --- |
| Scale | Number of users, objects, requests per second, total storage |
| Object size | Average and maximum object size |
| Traffic | Read-heavy or write-heavy workload? Bursty traffic? |
| Consistency | Strong consistency or eventual consistency? |
| Durability | What durability SLA is expected? |
| Availability | What availability SLA is required? |
| Replication | Do we need cross-region replication? |
| Retention | How long should objects be retained? |
| Lifecycle | Should objects move to cheaper storage tiers? |
| Security | Encryption at rest, encryption in transit, access control? |
| Versioning | Should multiple versions of an object be retained? |

Interview tip: don't ask all these questions mechanically. Pick the ones that materially affect your architecture.

For example, consistency, object size, and durability can substantially influence your design.

### 2. Non-functional requirements

#### Q3. What are the most important NFRs for an S3-like system?

Your answer should include:

- Durability: objects should not be lost. We discussed the 11-nines durability target.
- Availability: the service should remain accessible. We discussed four-nines availability.
- Latency: low latency for object reads and writes.
- Scalability: support millions of users and billions of objects.
- Cost efficiency: optimize storage costs, especially for infrequently accessed data.
- Consistency: define the guarantees for object writes, reads, listing and updates.
- Security: encryption, authorization and isolation between tenants.

Important distinction:

Durability and availability are not interchangeable.

A system can be highly durable but temporarily unavailable. Similarly, a highly available system can return incorrect or stale data.

### 3. Object storage versus cold storage

#### Q4. Is cold storage different from S3 object storage?

Your answer should cover:

- Object storage is the storage architecture.
- Storage classes represent different cost and access characteristics.
- Hot storage prioritizes frequent access and low latency.
- Infrequent-access storage reduces storage cost but may introduce retrieval charges.
- Archival storage optimizes for low storage cost, potentially at the expense of retrieval latency.

Examples to remember:

- S3 Standard
- S3 Standard-IA
- S3 Glacier
- S3 Glacier Deep Archive

Follow-up: how would you move objects between storage classes?

Pointers:

- Lifecycle policies.
- Last-access or age-based policies.
- Metadata tracking the current storage class.
- Background migration workers.
- Safe migration and verification before updating the object's location metadata.
- Retrieval workflows for archived objects.

### 4. Single blob versus chunked storage

#### Q5. Would you store a 10 GB object as one blob or split it into chunks?

You correctly identified that chunking is beneficial for large objects.

Your answer should cover these trade-offs:

| Dimension | Single blob | Chunked representation |
| --- | --- | --- |
| Metadata overhead | Lower | Higher |
| Retry cost | Potentially high | Retry individual chunks |
| Parallel uploads | Less flexible | Easier |
| Parallel reads | Less flexible | Easier |
| Reassembly | Minimal | Additional coordination |
| Range reads | Implementation-dependent | Can be efficient |
| Small objects | Usually simpler | May be unnecessary overhead |

Additional pointers:

- Parallelism improves throughput when sufficient network and storage bandwidth exist.
- Parallelism does not reduce the total amount of data transferred.
- If all chunks are on one physical disk, parallel reads might compete for resources.
- Streaming reassembly avoids loading the entire object into memory.
- Chunking for multipart upload does not necessarily mean permanent chunked physical storage.

Very important distinction:

There are three separate decisions:

1. How the client uploads the object.
2. How the system physically stores the object.
3. How the system distributes redundancy across storage nodes.

Don't conflate them.

### 5. Reassembly and read latency

#### Q6. What is the cost of reassembling chunks?

Your answer should cover:

- Fetching chunks from different storage nodes.
- Reading metadata to identify chunk locations.
- Maintaining the correct ordering.
- Network communication between nodes.
- CPU and memory overhead.
- Handling slow or unavailable chunks.

Production optimization:

- Stream chunks instead of buffering the entire object.
- Fetch independent chunks concurrently.
- Apply backpressure.
- Support range-based reads.
- Avoid unnecessary data movement through intermediary services.

#### Q7. How does chunking improve read latency?

Pointers:

- Parallel retrieval.
- Higher aggregate bandwidth.
- Range-based reads.
- Better distribution across storage nodes.

But mention that the actual benefit depends on network bandwidth, disk throughput, concurrency and object size.

### 6. Replication versus erasure coding

#### Q8. How would you ensure an object remains retrievable if a storage node fails?

You identified two approaches correctly.

#### Approach A: Replication

- Store multiple copies of each chunk.
- Distribute replicas across different failure domains.
- Read from another replica if one node fails.
- Repair missing replicas asynchronously.

#### Approach B: Erasure coding

- Divide data into data fragments.
- Generate additional parity fragments.
- Distribute fragments across storage nodes.
- Reconstruct missing fragments using the remaining fragments.

Example: 5+3 Reed-Solomon configuration.

- Five data fragments.
- Three parity fragments.
- Eight total fragments.
- Any five valid fragments can reconstruct the original data.

Storage comparison:

| Strategy | Storage required for 10 GB |
| --- | --- |
| 3x replication | 30 GB |
| 5+3 erasure coding | 16 GB |

Follow-up: which would you choose?

A good answer:

- Replication for frequently accessed data and simpler recovery.
- Erasure coding for storage efficiency, particularly for colder data.
- Potentially combine both approaches across storage tiers.

Do not claim that this hybrid strategy is universally optimal. It depends on workload and failure requirements.

### 7. Detecting and recovering corrupted data

#### Q9. What happens if a chunk is corrupted rather than unavailable?

This was one of the most important distinctions we discussed.

Your answer should have three stages:

1. Detection
   - Calculate a checksum and compare it against the expected checksum stored in metadata.
2. Recovery
   - With replication, retrieve a healthy replica. With erasure coding, reconstruct the corrupted fragment.
3. Repair
   - Write the recovered fragment to healthy storage and restore the desired redundancy.

Additional pointers:

- Calculate checksums during upload.
- Verify checksums during retrieval.
- Use background scrubbing to detect latent corruption.
- Never trust a storage node merely because it returned a successful response.

#### Q10. What is the difference between an erasure and an error?

- Erasure: we know which fragment is missing or invalid.
- Error: a fragment contains incorrect data, but we don't initially know which fragment is incorrect.

Checksums help identify corrupted fragments so that they can be treated as known erasures.

### 8. How does erasure coding work on actual files?

#### Q11. How do we generate parity fragments from something like JSON?

The key concept:

Erasure coding operates on bytes, not on the semantic content of an object.

Your answer should cover:

1. JSON is serialized into bytes.
2. The byte stream is divided into data fragments.
3. The encoding algorithm generates parity fragments.
4. Data and parity fragments are stored.
5. During reconstruction, decoding produces the original bytes.
6. The client receives the original JSON.

Know these terms:

| Term | Meaning |
| --- | --- |
| Data fragment | Encoded portion of original bytes |
| Parity fragment | Redundant information derived from data |
| Encoding | Generating parity |
| Decoding | Recovering original data |
| Reconstruction | Regenerating missing/corrupted fragments |
| Reed-Solomon | Common erasure-coding algorithm |

We used XOR as an introductory example, but production systems commonly use finite-field arithmetic with Reed-Solomon codes.

### 9. When should an upload be acknowledged?

#### Q12. When should the system return successful upload acknowledgment?

We discussed three possibilities:

- After one copy is stored.
- After two out of three replicas are stored.
- After all three replicas are stored.

Your answer should be based on:

- Durability SLA.
- Failure-domain placement.
- Write latency.
- Replication factor.
- Synchronous versus asynchronous replication.
- Recovery guarantees.

For erasure coding, similarly distinguish between receiving all fragments and having enough durably persisted fragments to meet the intended failure tolerance.

Don't automatically equate quorum with durability. A quorum is useful only when the placement and failure assumptions support the required guarantee.

### 10. Handling incomplete uploads

#### Q13. What if a client disconnects halfway through uploading a large object?

Your answer should include:

- Multipart upload.
- Unique upload ID.
- Individual part identifiers.
- Durable part metadata.
- Client-side retries.
- Idempotent part uploads.
- Background cleanup of abandoned uploads.
- Expiration of incomplete upload sessions.

#### Q14. Should incomplete objects be visible to readers?

No.

Use an object-level state machine:

- `IN_PROGRESS`
- `FINALIZING`
- `COMPLETED`
- `ABORTED`

Only committed objects should be visible through `GET` and `LIST` operations.

#### Q15. How do you clean up incomplete uploads?

Pointers:

- Track upload creation time and expiry.
- Run background garbage collection.
- Identify abandoned sessions.
- Mark them aborted.
- Delete associated fragments.
- Make cleanup idempotent.
- Avoid deleting fragments belonging to an active or successfully committed upload.

### 11. Handling retries and duplicate requests

#### Q16. What if a chunk was successfully persisted, but the client never received the acknowledgment?

Your answer should cover:

- Client timeout.
- Server-side durable part status.
- Querying part status.
- Retrying only missing chunks.
- Idempotent chunk upload.
- Same upload ID and part number across retries.

A part can be identified by:

`(uploadId, partNumber)`

The server should independently calculate and validate the checksum.

#### Q17. What if the metadata service crashes after committing the object but before returning a success response?

This was an important scenario.

Your answer should cover:

- Client retries only the finalize API.
- Same uploadId is reused.
- Server checks the upload session state.
- If already completed, return the existing result.
- Do not upload all chunks again.
- Finalization must be idempotent.
- Metadata publication and completion state must be atomic.

#### Q18. How do you prevent duplicate finalization?

Pointers:

- Unique upload ID.
- Idempotency key.
- Conditional metadata update.
- Database uniqueness constraints.
- Atomic transaction or equivalent conditional commit.
- Concurrency control for simultaneous finalize requests.

#### Q19. How does the server identify an already uploaded chunk without receiving the entire payload again?

Your answer should cover:

- Check `(uploadId, partNumber)` before accepting payload.
- Check previously committed checksum.
- Return existing success if the checksum matches.
- Reject conflicting content or follow an explicitly defined replacement policy.
- Use shared, strongly consistent coordination for concurrent requests.

#### Q20. What if two requests upload the same chunk concurrently to different servers?

Pointers:

- Atomic reservation of the part identifier.
- Shared metadata store.
- Conditional insert / compare-and-set.
- Upload lease.
- Lease expiry.
- Fencing token to prevent stale owners from committing.
- Idempotent commit.
- Checksum validation.

---

## Part 2. Important questions we haven't fully resolved

These are particularly important because they build directly on the problems we encountered.

### 1. Concurrent chunk uploads and recovery

#### Q21. What if the first chunk upload reserves a part number, but the server crashes halfway through receiving it?

Pointers:

- Distinguish `RESERVED`, `UPLOADING`, `COMMITTED`, and `FAILED`.
- Use leases with expiry.
- Allow another request to take over after lease expiration.
- Use fencing tokens to prevent an old request from committing after takeover.
- Persist the chunk only after full payload receipt and checksum validation.
- Make retries idempotent.

#### Q22. What if the same chunk is uploaded with a different checksum?

Pointers:

- Same `(uploadId, partNumber)` but different content.
- Is replacement allowed?
- Reject conflicting requests by default, unless multipart semantics explicitly permit replacing an uncommitted part.
- Use checksums to validate content.
- Ensure an older upload attempt cannot overwrite a newer committed attempt.

#### Q23. What if a storage node fails while writing a fragment?

Pointers:

- Write acknowledgment semantics.
- Partial-write detection.
- Retry on another node.
- Replication or erasure coding recovery.
- Background repair.
- Metadata reconciliation.

### 2. Metadata consistency and atomicity

#### Q24. What happens if all fragments are written, but the metadata service crashes before committing the object?

Pointers:

- Fragments exist, but the object is not visible.
- Upload session remains incomplete or finalizing.
- Retry finalization.
- Reconcile fragment metadata.
- Garbage collect abandoned fragments after a safe retention period.

#### Q25. How do you ensure metadata and physical storage don't become inconsistent?

Pointers:

- Metadata is the authoritative logical mapping.
- Data writes should happen before publishing object metadata.
- Atomic metadata publication.
- Idempotent operations.
- Background reconciliation.
- Orphan-fragment cleanup.

Remember: a relational database transaction generally cannot atomically commit writes to independent storage nodes. You need a protocol that handles partial success.

#### Q26. How would you handle two clients uploading to the same object key simultaneously?

Pointers:

- Define overwrite semantics.
- Optimistic concurrency control.
- Version IDs.
- Conditional writes.
- Generation numbers or ETags.
- Atomic metadata updates.
- Prevent lost updates.

### 3. Storage architecture

#### Q27. How would you organize physical storage across millions or billions of objects?

Pointers:

- Logical object key versus physical storage location.
- Object metadata index.
- Storage nodes.
- Partitioning.
- Consistent hashing or another placement strategy.
- Replication and failure domains.
- Hotspot detection.

#### Q28. How would you partition the metadata database?

Pointers:

- Bucket ID and object key.
- Hash-based partitioning.
- Range-based partitioning for ordered listing.
- Hot partitions.
- Rebalancing.
- Metadata replication.
- Consistency guarantees.

#### Q29. What if one object becomes extremely popular and receives millions of reads?

Pointers:

- CDN.
- Caching.
- Read replicas.
- Load balancing.
- Request coalescing.
- Hot-object detection.
- Cache invalidation.

#### Q30. How would you handle billions of objects inside one bucket?

Pointers:

- Efficient prefix-based listing.
- Pagination and continuation tokens.
- Avoid full table scans.
- Partition metadata by bucket and key.
- Consistent listing semantics.
- Efficient indexing.

---

## Part 3. Additional interview questions we haven't discussed

These are the next areas I'd prioritize for an SDE-2/SDE-3 interview.

### A. APIs and data modeling

High priority.

| Question | Pointers your answer should cover |
| --- | --- |
| How would you design the object metadata schema? | Bucket ID, object key, version ID, size, checksum, storage class, location, timestamps |
| How would you design the bucket schema? | Bucket ID, owner, region, policies, creation time, versioning configuration |
| How would you design upload APIs? | Initiate, upload part, list parts, complete, abort |
| How would you design download APIs? | GET, HEAD, Range requests |
| How would you implement object listing? | Prefix, delimiter, pagination, continuation token |
| How would you implement versioning? | Version ID, latest-version pointer, historical metadata |
| How would you implement deletion? | Tombstones, delete markers, version-specific deletion |

One particularly important question:

#### How would you represent an object whose data is distributed across multiple storage nodes?

Your metadata should provide a logical-to-physical mapping.

For example:

```text
ObjectMetadata
  bucketId
  objectKey
  versionId
  size
  checksum
  storageClass
  erasureCodingPolicy
  fragmentManifestId
```

The manifest could contain:

```text
FragmentManifest
  fragmentId
  fragmentIndex
  fragmentType
  storageNodeId
  physicalLocation
  checksum
  status
```

The object metadata should not need to contain every physical storage detail directly. Separating the manifest allows storage placement and repair operations to evolve independently.

### B. Distributed systems and consistency

High priority.

#### Q31. What consistency guarantees should an S3-like service provide?

Pointers:

- Strong read-after-write consistency.
- Overwrite visibility.
- Delete visibility.
- LIST consistency.
- Concurrent writes.
- Metadata versus data consistency.

#### Q32. How would you implement cross-region replication?

Pointers:

- Asynchronous versus synchronous replication.
- Replication lag.
- Conflict resolution.
- Regional failures.
- Recovery point objective (RPO).
- Recovery time objective (RTO).
- Versioning and replication checkpoints.

#### Q33. What happens if two regions simultaneously update the same object?

Pointers:

- Concurrent writes.
- Version IDs.
- Conflict detection.
- Last-write-wins versus explicit conflict resolution.
- Conditional writes.
- Consistency model.

#### Q34. How would you guarantee durability during an availability-zone failure?

Pointers:

- Failure-domain-aware placement.
- Replication across AZs.
- Erasure coding across independent failure domains.
- Write acknowledgment policy.
- Failure detection.
- Repair and rebalancing.

#### Q35. What happens when a metadata node fails?

Pointers:

- Metadata replication.
- Leader election.
- Quorum.
- Consensus.
- Failover.
- Stale reads.
- Recovery.

### C. Storage and performance optimization

High priority.

#### Q36. How would you support partial object downloads?

Pointers:

- HTTP Range requests.
- Byte offsets.
- Mapping byte ranges to fragments.
- Fetch only the required fragments.
- Streaming.

#### Q37. How would you optimize small-object storage?

Pointers:

- Per-object metadata overhead.
- Filesystem overhead.
- Metadata batching.
- Packing small objects into larger storage segments.
- Indexing and retrieval complexity.
- Avoiding excessive fragmentation.

#### Q38. How would you optimize storage costs?

Pointers:

- Storage classes.
- Erasure coding.
- Lifecycle policies.
- Compression where appropriate.
- Deduplication, if justified.
- Storage utilization.
- Retrieval and migration costs.

#### Q39. How would you perform background data repair?

Pointers:

- Periodic scrubbing.
- Checksum verification.
- Detect under-replicated objects.
- Reconstruct missing fragments.
- Repair queues.
- Rate limiting.
- Prioritization based on redundancy level.

#### Q40. How would you handle a storage node joining or leaving the cluster?

Pointers:

- Data rebalancing.
- Consistent hashing or placement maps.
- Replication factor maintenance.
- Background migration.
- Avoiding excessive network traffic.
- Failure-domain constraints.

### D. Security and multi-tenancy

Medium priority.

#### Q41. How would you isolate different customers' data?

Pointers:

- Tenant ID.
- Bucket ownership.
- IAM policies.
- Access-control lists.
- Authorization at object and bucket level.
- Preventing cross-tenant data leakage.

#### Q42. How would you implement encryption?

Pointers:

- TLS for data in transit.
- Encryption at rest.
- Envelope encryption.
- Data Encryption Keys (DEKs).
- Key Encryption Keys (KEKs).
- KMS integration.
- Key rotation.

#### Q43. How would you prevent unauthorized access to an object?

Pointers:

- Authentication versus authorization.
- IAM policies.
- Pre-signed URLs.
- Expiration.
- Scoped permissions.
- Audit logging.

### E. Operational and failure scenarios

Medium priority.

#### Q44. How would you detect a slow or unhealthy storage node?

Pointers:

- Heartbeats.
- Health checks.
- Latency monitoring.
- Error rates.
- Timeouts.
- Circuit breakers.
- Failure detection versus actual failure.

#### Q45. How would you prevent a repair operation from overwhelming the cluster?

Pointers:

- Repair prioritization.
- Background queues.
- Rate limiting.
- Resource isolation.
- Backpressure.
- Recovery bandwidth.

#### Q46. What happens if the metadata service says an object exists, but its physical fragments are missing?

Pointers:

- Metadata-to-storage consistency.
- Integrity checks.
- Repair from redundancy.
- Missing-fragment detection.
- Unrecoverable-object handling.
- Alerts and reconciliation.

---

## Part 4. How to structure your complete S3 interview answer

This is the sequence I'd recommend following when you get an S3-like object storage design question.

### Your interview execution plan

1. Requirements gathering
   - Clarify scale, object sizes, consistency, versioning, retention, durability and availability.
2. Functional and non-functional requirements
   - Lock scope and define measurable goals.
3. Data model
   - Define `Bucket`, `ObjectMetadata`, `ObjectVersion`, `UploadSession` and `FragmentManifest`.
4. API design
   - Define bucket creation, multipart upload, download, listing, deletion and versioning APIs.
5. High-level architecture
   - Draw API Gateway, metadata service, object storage nodes, metadata database, placement service and background workers.
6. Deep dive: upload
   - Multipart upload, chunk identification, retries, checksums, parity generation and commit protocol.
7. Deep dive: storage and durability
   - Replication, erasure coding, failure domains, reconstruction and repair.
8. Deep dive: download
   - Metadata lookup, fragment retrieval, streaming, range requests and caching.
9. Scalability and reliability
   - Sharding, hot objects, metadata bottlenecks, cross-region replication and disaster recovery.
10. Cost optimization
   - Storage classes, lifecycle management, erasure coding and archival storage.

---

## Part 5. What I'd prioritize for your preparation

You don't need to master all 46 questions before moving forward.

I'd prioritize them as follows.

### Priority 1 — Must master

- Multipart upload and retries.
- Idempotency and atomic finalization.
- Replication versus erasure coding.
- Checksums and data corruption.
- Object metadata and fragment manifests.
- Consistency guarantees.
- Object listing and pagination.
- Failure handling and recovery.

### Priority 2 — Strong SDE-3 depth

- Metadata sharding.
- Concurrent writes.
- Cross-region replication.
- Lifecycle management.
- Range-based downloads.
- Storage-node failures and rebalancing.
- Background repair and scrubbing.
- Hot-object handling.

### Priority 3 — Additional depth

- Encryption and KMS.
- Small-object optimization.
- Multi-tenant isolation.
- Advanced caching.
- Disaster recovery.
- Operational monitoring.

---

## Part 6. Feedback on your interview performance

Based on our discussion, here's what I'd focus on improving.

| Area | My assessment |
| --- | --- |
| Identifying requirements | Good |
| Asking clarifying questions | Good, needs more breadth |
| Chunking trade-offs | Developing |
| Replication and erasure coding | Good fundamentals |
| Checksums and corruption | Good after clarification |
| Retry mechanisms | Good reasoning |
| Idempotency | Developing |
| Distributed transactions | Needs more practice |
| Failure scenarios | Improving |
| Production-level precision | Needs more depth |

Three habits will make a significant difference.

### 1. Always distinguish detection, recovery and repair

For example, a checksum detects corruption. A replica or erasure code recovers the data. A background repair process restores redundancy.

These are three separate responsibilities.

### 2. Always think about the state of the system after a failure

When an interviewer says a server crashes, ask yourself:

- What has already been persisted?
- What has been acknowledged?
- What is the authoritative state?
- Can the operation be retried?
- Can the system recover without duplicating work?

This is particularly important for distributed systems interviews.

### 3. Don't jump to solutions before establishing guarantees

For example, saying "we'll use quorum" is not enough.

Explain:

- What constitutes a quorum?
- Where are replicas placed?
- What happens if a failure occurs immediately after acknowledgment?
- How is redundancy restored?

That's the difference between naming a technology and demonstrating architectural understanding.

---

## My recommended next exercise

Before moving to another system design problem, I'd like you to complete the S3 design from scratch.

Don't refer to these notes initially.

Try to produce:

1. Functional and non-functional requirements.
2. Data model.
3. API contracts.
4. High-level architecture diagram.
5. Upload and download workflows.
6. Failure handling and durability strategy.

Then we can conduct a mock SDE-3 interview, where I'll challenge architectural decisions rather than give you hints immediately.

The goal is to get you comfortable driving the design independently, not just answering individual questions.
