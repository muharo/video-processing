# Kubernetes Video Processing Scheduler

A custom video processing scheduler for Kubernetes that optimizes resource utilization and reduces total processing time and costs when handling large video datasets.

---

## Overview

Kubernetes is the industry-leading container orchestration platform, but its default scheduler is not optimal for all workloads. Video processing is a CPU-intensive operation where the default scheduler lacks awareness of per-video resource requirements (size, encoding, etc.), leading to uneven node utilization.

This project demonstrates that by controlling the **order** in which video tasks are queued — without modifying the Kubernetes scheduler itself — processing time can be reduced by **6–10%**, translating to meaningful cost savings at scale.

---

## Architecture

```
Youtube8M dataset
      |
      v
  NFS Share  <--------------------+
      |                           |
      v                           |
  Scheduler (K8s Pod)             |
      |                           |
      v                           |
RabbitMQ Queue                    |
      |                           |
      v                           |
 Workers (K8s Jobs) --------------+
 (write output back to NFS)
```

**Components:**

| Component | Type | Description |
|---|---|---|
| Scheduler | Kubernetes Pod | Reads videos from NFS, orders them by strategy, pushes tasks to RabbitMQ |
| RabbitMQ Controller | Kubernetes Pod | Message broker for task distribution |
| RabbitMQ Service | Kubernetes Service | Exposes RabbitMQ internally via DNS |
| Workers | Kubernetes Jobs | Each worker processes exactly one video, writes output to NFS |
| NFS Share | Persistent Volume | Shared storage across all nodes for input/output and logs |

---

## Scheduling Algorithms

The scheduler supports four ordering strategies when publishing tasks to the queue:

| Algorithm | Description |
|---|---|
| **FIFO** | Alphabetical order (baseline, effectively random by size) |
| **SFF** | Smallest File First |
| **LFF** | Largest File First |
| **SFLF** | Alternates smallest then largest from a sorted list |

### Key finding: LFF wins

Testing on a 256-video dataset showed **LFF consistently outperforms all other strategies** by 2.5–3% over FIFO/SFF/SFLF. The intuition: starting with the largest videos ensures the most resource-demanding tasks are evenly distributed across nodes from the beginning, preventing a "long tail" at the end where one node is still processing a heavy video while others are idle.

---

## Dynamic Parallelism

The optimal parallelism value for a mixed dataset is:

```
P = N * (c + 1)
```

where `N` = number of Kubernetes nodes and `c` = CPU cores per node.

However, for **large video files**, disk I/O becomes the bottleneck (CPU finishes faster than output is written). In this case, a slightly higher parallelism of `N * (c + 2)` performs better.

**LFF with Dynamic Parallelism (LFF-DP)** exploits this by:
1. Starting at `N * (c + 2)` for the largest files
2. Stepping down to `N * (c + 1)` as smaller files are processed

Result on a 256-video dataset:
- **5.3% improvement** over plain LFF
- **7.4% improvement** over FIFO

---

## Format-Based Sorting

When the dataset contains mixed video encodings (e.g. `.mp4` and `.webm`), processing time correlates strongly with file size **only within the same codec**. The solution:

1. Sort the entire dataset by video format/encoding
2. For each format subset, apply the LFF-DP algorithm

This yields **7–10% total improvement** over FIFO depending on dataset composition.

### Why encoding matters

Pearson correlation between video size and execution time:

| Dataset | Correlation (size vs. execution) |
|---|---|
| Mixed formats | -0.15 (very weak) |
| MP4 only | **0.89 (strong)** |

---

## Results

### On-premise vs. AWS

| Environment | Videos | Nodes (cores) | Parallelism | Algorithm | Execution time |
|---|---|---|---|---|---|
| Local | 256 | 3 (2) | 9 | FIFO | 3h 23m 02s |
| Local | 256 | 3 (2) | 12→9 | LFF-DP | **3h 02m 55s** (-9.9%) |
| AWS | 256 | 4 (4) | 20 | FIFO | 1h 28m 36s |
| AWS | 256 | 4 (4) | 24→20 | LFF-DP | **1h 21m 25s** (-8.1%) |

### Large dataset (4096 videos)

Processing a dataset that ran for nearly a full day, LFF-DP achieved a **1 hour 10 minute improvement** — a **5.2% reduction** in total execution time.

### Cost projection

On a production cluster of 20 nodes (`a1.4xlarge` @ $0.408/hr, ~$4,002/month):

| Period | Savings |
|---|---|
| Daily | $8.57 |
| Weekly | $59.98 |
| Monthly | $257.04 |
| Yearly | $3,127.32 |

That's a **6.4% reduction** in monthly infrastructure costs.

---

## Repository Structure

```
.
├── data_generator/          # Scripts to download videos from the YouTube-8M dataset
├── docs/                    # Thesis documentation and figures
├── rabbitmq/                # Kubernetes manifests for RabbitMQ controller and service
├── tests/                   # Test result spreadsheets and execution logs
├── utils/                   # Helper scripts (publish tasks, cleanup, Telegram notifications)
├── video_scheduler/         # Scheduler Dockerfile and Kubernetes manifest
└── video_worker/            # Worker Dockerfile, worker script, and dynamic parallelism scripts
```

---

## Getting Started

### Prerequisites

- A running Kubernetes cluster
- `kubectl` configured
- Docker Hub account (for custom images)
- NFS share mounted on all nodes

### 1. Set up shared storage

Configure an NFS share on the master node and mount it on all worker nodes. Create a Kubernetes PersistentVolume pointing to that share.

### 2. Download video dataset

```bash
cd data_generator
# Download videos from a specific YouTube-8M category
./downloadvideos.sh
```

Requires `youtube-dl` and `ffmpeg`.

### 3. Deploy RabbitMQ

```bash
kubectl apply -f rabbitmq/rabbitmq-controller.yaml
kubectl apply -f rabbitmq/rabbitmq-service.yaml
```

### 4. Deploy the scheduler

```bash
kubectl apply -f video_scheduler/video_scheduler.yaml
```

The scheduler reads videos from the NFS share, orders them by the configured strategy, and pushes tasks to the RabbitMQ queue.

### 5. Deploy workers

**Static parallelism:**
```bash
kubectl apply -f video_worker/video_worker.yaml
```

**Dynamic parallelism (recommended):**
```bash
cd video_worker/dynamic
./dynamic_parallelism.sh
```

The dynamic script adjusts parallelism in-flight using a YAML template, stepping down from `N*(c+2)` to `N*(c+1)` at a configurable threshold.

### 6. Monitor progress

```bash
kubectl describe job video-worker
```

Logs on the NFS share:
- `processing_*.log` — task dequeue order
- `execution_*.log` — completion order, execution time, and video metadata (`|`-delimited for easy import into Excel)

---

## Technologies

- **[Kubernetes](https://kubernetes.io)** — Container orchestration
- **[FFmpeg](https://ffmpeg.org)** — Video processing (decode, encode, transcode, scale)
- **FFprobe** — Video metadata extraction (size, duration, frames, bitrate, codec)
- **[RabbitMQ](https://www.rabbitmq.com)** + **librabbitmq** — Task queue and AMQP messaging

---

## Key Insights

1. **Encoding matters more than size** for predicting processing time across a mixed dataset. Sort by format first, then by size within each format.
2. **LFF beats SFF**: Scheduling largest files first ensures heavy tasks are spread early, preventing late-stage bottlenecks.
3. **Optimal parallelism is not "as many as possible"**: Over-provisioning degrades performance. The sweet spot is `N * (c + 1)` for small/mixed files, `N * (c + 2)` for large files.
4. **Improvements scale with dataset size**: A few percent on 256 videos becomes over an hour saved on 4096 videos running daily.
