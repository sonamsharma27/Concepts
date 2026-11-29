# Numbers to Know

## 1. Hardware & Infrastructure

| Resource | Number to Remember | Interview Significance |
|---|---:|---|
| Large general-purpose server RAM | ~512 GiB | A single machine can handle significant working sets |
| Memory-optimized server RAM | ~4 TB | Huge datasets can fit in memory |
| Extreme RAM server | ~24 TB | RAM is no longer limited to tens of GB |
| Local SSD storage | ~60 TB | Large local datasets, caches, or storage |
| Local HDD storage | ~336 TB | Cost-effective, high-capacity storage |
| Object storage (S3) | Virtually unlimited | Store large files outside application/database servers |

## 2. Network Operations

| Operation | Approximate Latency |
|---|---:|
| Same AZ (datacenter) | Sub-millisecond |
| Cross-AZ, same region | ~1–2 ms |
| Cross-region | ~50–150 ms |
| Internet RTT | ~10–200+ ms, depending on geography |

## 3. Latency Numbers — Quick Memorization

| Operation | Approximate Latency | Relative Scale |
|---|---:|---|
| CPU operation | ~1 ns | Extremely fast |
| L1 cache | ~0.5–1 ns | Fastest |
| L2 cache | ~3–10 ns | |
| RAM | ~50–100 ns | |
| SSD random read | ~100 μs | |
| HDD seek | ~5–10 ms | |
| Network, same AZ | Sub-ms | |
| Network, cross-AZ | ~1–2 ms | |
| Cross-region network | ~50–150 ms | |

## 4. Storage & Data-Size Numbers

| Data | Approximate Size |
|---|---:|
| 1 KB | \(10^3\) bytes |
| 1 MB | \(10^6\) bytes |
| 1 GB | \(10^9\) bytes |
| 1 TB | \(10^{12}\) bytes |
| 1 PB | \(10^{15}\) bytes |

### Typical Payload Sizes

| Data Type | Rough Size |
|---|---:|
| Integer | 4–8 bytes |
| UUID | 16 bytes (binary) |
| Timestamp | 8 bytes |
| Short text | 100 bytes–1 KB |
| JSON API response | 1–10 KB |
| Profile metadata | 1–5 KB |
| Image | 100 KB–5 MB |
| Audio clip | 1–10 MB |
| Video | 10 MB–GBs |
| Large uploaded file | GBs |

### Quick Storage Calculations

| Dataset | Storage |
|---|---:|
| 1 million × 1 KB | ~1 GB |
| 10 million × 1 KB | ~10 GB |
| 100 million × 1 KB | ~100 GB |
| 1 billion × 1 KB | ~1 TB |
| 1 million × 10 KB | ~10 GB |
| 100 million × 10 KB | ~1 TB |

## 5. Availability Numbers

| Availability | Downtime Allowed per Year | Downtime per Month (Approx.) |
|---|---:|---:|
| 99% | 3.65 days | 7.3 hours |
| 99.9% (3 nines) | 8.76 hours | 43.8 minutes |
| 99.99% (4 nines) | 52.6 minutes | 4.38 minutes |
| 99.999% (5 nines) | 5.26 minutes | 26 seconds |
| 99.9999% (6 nines) | 31.5 seconds | 2.6 seconds |

## 6. Hardware Numbers from the Hello Interview Article

| Resource | Number |
|---|---:|
| General-purpose server memory | 512 GiB |
| Memory-optimized server | 4 TB RAM |
| Extreme memory server | 24 TB RAM |
| Local SSD | 60 TB |
| Local HDD | 336 TB |
| Standard network | 25 Gbps |
| High-performance network | 50–100 Gbps+ |
| Same-AZ latency | Sub-1 ms |
| Cross-AZ latency | 1–2 ms |
| Cross-region latency | 50–150 ms |