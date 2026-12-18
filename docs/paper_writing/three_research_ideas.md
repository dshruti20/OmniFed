# OmniFed: three research ideas

## At a glance

All three ideas build on parts of OmniFed that already run across Frontier and Lux. They differ in which part of a federated round they improve.

| Idea | Question it answers | Main lever | Builds on | First experiment |
| --- | --- | --- | --- | --- |
| 1. Staleness-tolerant aggregation with per-facility compression | How can fast facilities stop waiting for slow ones? | The server folds in each update as it arrives, weighted by its age; each facility picks its compression from its own link | gRPC server that only aggregates, DiLoCo, TopK and QSGD, per-facility `global_comm` compressor, gRPC link timers | Measure each facility's link and compute time |
| 2. Fixed pieces streamed through a server that keeps no model | How can a large model pass through a small server? | Many ranks each send a different piece; the server adds a piece, returns it, forgets it | TorchTitan clients, `state_chunks.py`, the optimized gRPC design | Time breakdown of one round today |
| 3. Grouping a facility's GPUs into clients | How many clients should one facility be? | Number of clients per facility, plus an inner and an outer sync interval | Stages C and D, hierarchical topology, DiLoCo | Grouping sweep inside one facility |

## Idea 1: Staleness-tolerant gRPC aggregation with per-facility adaptive compression

Facilities differ in GPUs, link speed to the server and batch-queue behavior, yet today every round waits for the slowest one. This idea lets the server accept each facility's update when it arrives, and lets each facility choose how hard to compress for its own link.

```
Each facility sends when ready, compressed to suit its own link

  Facility A                light or no compression      +-----------------------------------+
  fast link to the server  <------------------------->   | Server                            |
                                                         |                                   |
  Facility B                heavy compression            | Numbers each model version        |
  slow link to the server  <------------------------->   | Applies each update on arrival    |
                                                         | Weights it by age and compression |
  Facility C                arrives late, weighted less  | Sends back the newest version     |
  long wait in its queue   <------------------------->   |                                   |
                                                         +-----------------------------------+
```

Each facility sends when its own round ends. The server applies the update at once, weighted by its age and by how hard it was compressed.

### The pitch

Today's rounds are synchronous: round time is the slowest facility's compute plus transfer, and fast facilities sit idle. Two changes, used together:

1. **Staleness-tolerant aggregation.** The server keeps a version number for the global model. A facility pulls version v, trains, and sends its update. The server applies it at once, weighted by how many versions have passed since v.
2. **Per-facility compression.** Each facility measures its own send time and picks a compression level (dense, int8, int4, TopK at a few ratios) that fits a time budget.

The two interact. Compression shortens transfer, so updates arrive less stale, but it adds error. Error feedback at the facility keeps the dropped part for later rounds.

Research question: an update can be stale, compressed, or both. How should the server weigh it, and how should each facility choose its compression, to get the best model quality per wall-clock hour?

Hypotheses to test:

- A server weight that accounts for both age and compression level does better than one that accounts for age alone.
- Matching compression to each link reduces staleness, because slow facilities finish sending sooner.
- Together, the two give lower perplexity at a fixed wall-clock budget than either one alone.

### Where it fits in OmniFed

| Status | Pieces |
| --- | --- |
| Already runs | gRPC server that only aggregates (hierarchical and centralized); each facility yaml picks its own `global_comm` compressor, e.g. `hierarchical_llama400_facility1.yaml`; TopK and QSGD; DiLoCo for classic and TorchTitan clients; Frontier + Lux runs; gRPC link timers (`tests/test_grpc_link_timers.py`) |
| In progress | Compression on updates instead of weights, real bit packing, error feedback |
| New | Server applies updates one at a time, with a model version and a staleness weight; each facility picks its compression level each round from its measured send time; error feedback that carries over when the level changes |

Today the per-facility compressor is fixed for the whole run. In this idea it follows the measured link time.

### Closest work

- [FedQueue](https://ai4s-ppfl.github.io/highlights/20260522%20-%20FedQueue.pdf) (ICML 2026): queue-aware, staleness-weighted aggregation across HPC facilities. Its public summary focuses on queue waits; whether it also adapts compression is worth confirming in the paper.
- [HALoS](https://proceedings.mlr.press/v267/kim25y.html) (ICML 2025): hierarchical asynchronous local SGD across regions.
- [FedBuff](https://arxiv.org/abs/2106.06639) (AISTATS 2022): buffered asynchronous aggregation.
- [Kimad](https://arxiv.org/abs/2312.08053) (2023): compression adapted to measured bandwidth, inside one data center.
- [DiLoCoX](https://arxiv.org/abs/2506.21263) and [SparseLoCo](https://arxiv.org/abs/2508.15706) (2025): heavy compression of DiLoCo updates at LLM scale, one level for all workers.

The opening for this idea is the combination: few large facilities, very different links, compression chosen per facility, and a server weight that sees both age and compression.

### Experiments

Llama-400M for the sweeps, one confirmation at Llama 1B or 8B with TorchTitan clients.

| # | What it shows | Setup | Compare | Measure |
| --- | --- | --- | --- | --- |
| E1 | How much the facilities differ | Each facility's link to the server (Frontier internal, Lux, later VT) and its compute time per round, at 400M and 1B | Facilities side by side | Send time, compute time, idle time per round |
| E2 | Staleness tolerance removes waiting without hurting quality | 2–3 facilities, DiLoCo, one fixed compression level | Synchronous (today) vs staleness-tolerant with an age-only weight | Perplexity vs wall-clock hours and vs tokens; idle time |
| E3 | Per-facility compression beats one level for all | Synchronous rounds, to isolate compression | All dense; all at one level; each facility at its own level | Round time, bytes sent, perplexity vs wall-clock |
| E4 | The two together beat each alone | Both changes on; one stress case where a facility leaves at its time limit and rejoins | Each change alone; age-only weight vs age-and-compression weight | Perplexity at a fixed wall-clock budget; rounds lost in the stress case |

If E1 shows the links are close, facilities can still differ in a realistic way: give them different numbers of nodes, as real sites do.

### Precautions and what to look for

- **Size of the spread.** The idea gains most when facilities differ a lot, so E1 shows how much room there is before the larger runs.
- **Stale updates and outer momentum.** DiLoCo's outer momentum can carry an old update further than intended. Watch the loss curve right after a stale arrival; a smaller outer step for stale updates is a simple first guard.
- **Mixed formats at the server.** When one facility sends TopK and another sends dense, check on a small model that the server's sum matches a dense reference.
- **Error feedback across level changes.** Keep each facility's leftover across rounds and track its size; it should stay bounded.
- **Fair share of data.** Slower facilities send fewer updates, so the model can lean toward faster facilities' data. Track validation loss on each facility's own held-out data.
- **Server memory.** Here the server keeps the current global model and its outer momentum, at least twice the model size in fp32. Check the login node or VT machine has room for the planned sizes.
- **Run-to-run variation.** Arrival order changes between runs. Log it, and repeat the key comparisons with two or three seeds.
- **Position against FedQueue early.** Read it closely and state which parts it covers and which this idea adds.

## Idea 2: Fixed pieces streamed through a server that keeps no model

Cut the model into fixed pieces. Many ranks each send a different piece. The server adds one piece from all facilities, sends it back, and forgets it, so it stays small for any model size and no single rank or filesystem holds the whole model.

```
With fixed pieces, no rank, filesystem or server holds the whole model

Today
  [Every rank      ] --> [Lustre    ] --> [Leader           ] --> [Server          ]
  [writes shards   ]     [all shards]     [reads all shards,]     [holds full model]
  [to Lustre       ]     [on disk   ]     [builds full model]     [and momentum    ]
  Leader, Lustre and server each grow with model size; the return trip runs the same path backward

With fixed pieces
  +-- One facility, model sharded --+                       +----------------------------------+
  |  [Rank 0  holds piece 1]  <--- piece 1, sum 1 --->      | Server                           |
  |  [Rank 1  holds piece 2]  <--- piece 2, sum 2 --->      | Adds piece k from every facility |
  |  [Rank 2  holds piece 3]  <--- piece 3, sum 3 --->      | Returns the sum, then forgets it |
  +---------------------------------+                       | Holds no model and no momentum   |
                                                            | Outer step runs in each facility |
                                                            +----------------------------------+
                                                                          ^
                                                                          |
                                                            [Other facilities send and receive
                                                             the same pieces]
```

Today the leader, Lustre and the server each hold the full model. With fixed pieces, every rank sends its own piece and the server keeps only the piece it is adding.

### The pitch

Today, for a TorchTitan client (`save_and_consolidate` and `load_global_model` in `src/omnifed/torchtitan/backend.py`):

1. Every rank writes its shards to Lustre.
2. The leader reads them all and builds one full model on its CPU, then sends it over gRPC.
3. The server holds the full model plus DiLoCo outer momentum (`algorithm_torchtitan/diloco.py`).
4. The return trip runs the same steps backward: leader, Lustre, every rank reloads.

The leader, Lustre and the server each grow with model size. Three rules remove them:

1. **Fixed pieces.** A piece is a parameter name plus an index range, cut the same way in every facility.
2. **Many senders.** Whichever rank already holds a piece sends it. Nobody builds the full model.
3. **The server only adds.** It keeps no model. Each facility applies the DiLoCo outer step to its own shards; every facility applies the same step to the same sum, so all stay identical.

Hypotheses to test:

- Today's round time is dominated by the leader merge and the Lustre round trip, not by the network.
- Sending from many ranks gets close to the measured network ceiling.
- Server memory stays flat as the model grows.
- Facilities with different sharding combine correctly at no extra cost.
- Cheaper rounds allow more frequent syncs, which gives better perplexity in the same wall-clock time.

### The piece table

The table is built once at startup and never sent each round.

| Kept by | Contents |
| --- | --- |
| Server | The list of pieces (name, start, length) and how many facilities send each one. Each message names its piece, as the keys in `state_chunks.py` already do (`name.__omnifed_slice__.<start>`). The sum goes back on the connection the piece came in on. |
| Each facility | Which of its ranks owns which piece, worked out from its own sharding. |

When facilities shard differently, each sends its cut points at startup and the server merges them. Every rank then sends only whole pieces.

### Where it applies

| Client type | What changes |
| --- | --- |
| TorchTitan (model split across GPUs) | All three rules apply; the leader merge and the Lustre round trip go away |
| Hierarchical, 1-GPU clients | After the inner all-reduce every client holds the same model, so client i sends piece i; returned pieces are shared inside the facility |
| Centralized, 1-GPU clients | Pieces stream and the server stays small |

### Where it fits in OmniFed

| Status | Pieces |
| --- | --- |
| Already runs | TorchTitan clients in centralized and hierarchical runs; Frontier + Lux with the server on a login node; DiLoCo; piece keys in `state_chunks.py`; per-phase timers in `backend.py` |
| In progress | `transport_mode: optimized` behind the `ModelExchange` interface: overlap with the backward pass, partitioned chunking, raw bytes, compress then chunk |
| New | Piece table; sending from every rank; a server that forgets each piece; outer step on facility shards; mixed sharding across facilities |

### Closest work

- NVFlare 2.6–2.8 ([tensor disk offload](https://nvflare.readthedocs.io/en/main/design/tensor_disk_offload.html), [tensor downloader](https://nvflare.readthedocs.io/en/main/programming_guide/tensor_downloader.html)): streams tensors in chunks and aggregates as they arrive; the server still holds about one model, and the client builds the full model first.
- [Xu et al.](https://arxiv.org/abs/2511.16450) (FLLM 2025): message quantization and container and file streaming in NVFlare.
- [Mittone and Aldinucci](https://arxiv.org/abs/2609.20359) (Euro-Par 2026): FedAvg rounds over FSDP and HSDP shards inside one cluster, same layout everywhere, no server.
- [APPFL cross-facility](https://arxiv.org/abs/2603.19544) and [Photon](https://arxiv.org/abs/2411.02908): whole-model transfer.

### Experiments: start with

| # | Question | Setup | Measure |
| --- | --- | --- | --- |
| E1 | Where does a round spend its time today? | Llama 1B and 8B TorchTitan clients, Frontier + Lux, server on a login node, at least 3 rounds | Existing timers: sharded save, leader merge, gRPC send, server add, gRPC return, reload; server peak memory |
| E2 | What can the network carry? | One stream vs many streams between Frontier compute, Lux compute and Frontier login (VT later), at a few piece sizes | GB/s per path; this is the ceiling for E3 |

### Experiments: main comparisons

| # | Question | Setup | Measure |
| --- | --- | --- | --- |
| E3 | Round time and server memory as the model grows | 400M, 1B, 8B (70B if the allocation allows); add one rule at a time: no leader merge, many senders, server forgets, overlap | Time per round component; server peak memory |
| E4 | Correct sums, also with mixed sharding | Compare every piece with a reference average; then Frontier and Lux with different sharding | Largest difference from the reference; round time |
| E5 | Same quality in less time | DiLoCo at the same sync interval, today vs pieces; then the shorter interval that cheaper rounds allow | Perplexity vs wall-clock and vs tokens |

Compare against:

- OmniFed today: leader merge, whole model.
- An NVFlare-style path: leader merge, then chunks into a server holding one model.
- A direct all-reduce between facility leaders, with no server, as a reference point.
- The network ceiling from E2.

### Precautions and what to look for

- **E1 sets the story.** If the merge and Lustre take most of the round, lead with removing them. If the network takes most of it, lead with many streams and overlap.
- **Network reach.** Frontier or Lux compute nodes may not be allowed to open connections to an outside server. Check early; a few gateway nodes per facility can forward pieces and still skip the merge and Lustre steps.
- **Tensor-parallel shards are strided.** FSDP and pipeline parallel come first; tensor parallel can follow.
- **Exact sums.** The order of floating-point adds changes the last bits. Adding in a fixed facility order gives the same result on every run.
- **Same outer step everywhere.** Compare a checksum of a few pieces across facilities after each round to confirm they stay identical.
- **Many connections into one server.** Watch server CPU and open connections; the server can be split across processes by piece range if needed.
- **A missing piece.** If a rank fails mid-round, its piece never arrives. A timeout and a resend of that round keep recovery simple.

## Idea 3: Grouping a facility's GPUs into clients

In OmniFed, client size is a config setting, so the same facility can run as one large synchronous client or as several smaller ones. This idea asks which grouping, and which pair of sync intervals, gives the best model per hour for a given model size, facility size and link.

```
The same facility can run as one large client or several smaller ones

                                   [Server: only aggregates]
                    outer sync over gRPC  |  (to every option below)
        +------------------------+------------------------+------------------------+
        | One large client       | k mid-sized clients    | One GPU per client     |
        | k = 1, Stage D today   | two levels of DiLoCo   | k = G, Stage C today   |
        |                        |                        |                        |
        | [TorchTitan client   ] | [Client 1]<->[Client k]| [GPU][GPU][GPU][GPU]   |
        | [all G GPUs          ] | [G/k GPUs]   [G/k GPUs]|                        |
        | [syncs every step    ] |                        |                        |
        | no inner level         | inner sync every few   | inner sync across      |
        |                        | steps                  | G clients              |
        +------------------------+------------------------+------------------------+
```

The two ends already run in OmniFed. The middle option, several mid-sized clients with an inner and an outer sync, is the new setting this idea explores.

### The pitch

A facility with G GPUs can run as:

- one large synchronous TorchTitan client (Stage D today), or
- k smaller clients that do local SGD among themselves over the fast in-facility network, plus a slower sync across facilities: two levels of DiLoCo.

There are two intervals. The inner interval is the number of local steps between syncs inside the facility, over TorchDist. The outer interval is the number of inner rounds between syncs across facilities, over gRPC. k = 1 is today's fat client; k = G is one GPU per client (Stage C).

Questions:

- Which k, inner interval and outer interval give the best perplexity per wall-clock hour?
- Should a large facility and a small facility group differently?
- Does the answer change with model size, since a large model needs a minimum number of GPUs per client to fit in memory?

Hypotheses to test:

- A few mid-sized clients beat one large client when the per-step sync inside a large client takes a large share of step time.
- The best k grows with facility size and shrinks with model size.
- Smaller clients lose less work when one node fails.

### Where it fits in OmniFed

| Status | Pieces |
| --- | --- |
| Already runs | One GPU per client (Stage C); one TorchTitan client per facility (Stage D); hierarchical topology with TorchDist inside a facility and gRPC across; facility yamls give `local_comm` and `global_comm` their own compressors; DiLoCo |
| New | More than one TorchTitan client per facility; an inner sync interval separate from the outer one (a new setting, name to be agreed); a DiLoCo outer step at both levels |

### Closest work

- [HALoS](https://proceedings.mlr.press/v267/kim25y.html) (ICML 2025): two-tier asynchronous local SGD with a server per region.
- [Mittone and Aldinucci](https://arxiv.org/abs/2609.20359) (Euro-Par 2026): FedAvg rounds mixed with FSDP and HSDP steps inside one cluster.
- [Photon](https://arxiv.org/abs/2411.02908) (MLSys 2025): each client switches between distributed training and local SGD based on its connectivity.
- [Lin et al.](https://arxiv.org/abs/1808.07217) (ICLR 2020): hierarchical local SGD.

The opening for this idea is the per-facility grouping question across HPC facilities of very different size, with a server that only aggregates.

### Experiments

| # | Question | Setup | Compare | Measure |
| --- | --- | --- | --- | --- |
| E1 | Best grouping inside one facility | Llama 1B, one facility of 8 Frontier nodes: 1 client of 8 nodes, 2 of 4, 4 of 2, 8 of 1; a few inner intervals | The groupings against each other | Perplexity vs wall-clock and vs tokens; tokens per second; in-facility communication time |
| E2 | Adding the outer level | Frontier + Lux, the best two or three groupings from E1, a few outer intervals | One TorchTitan client per facility (today); flat, where every client talks to the server directly | Same as E1, plus bytes over the wide-area link |
| E3 | Unequal facilities | One large facility (8 nodes) with one small one (1–2 nodes) | Same grouping in both vs a grouping chosen per facility | Perplexity vs wall-clock; idle time per facility |
| E4 | Model size | The best and worst groupings from E1, repeated at 8B, where each client needs several GPUs | 1B ranking vs 8B ranking | Whether the ranking holds |

### Precautions and what to look for

- **Fair comparison.** Hold total tokens and global batch size the same across groupings, and give each grouping the same small learning-rate tuning budget.
- **Memory floor.** Large models need several GPUs per client, so fewer groupings are possible. Report that as part of the answer.
- **Distinct data per client.** Check that each client in a facility reads its own data shard.
- **Small differences.** Groupings may differ by only a little; repeat the key points with two or three seeds.
- **Cost.** Run the sweeps at 400M or 1B and confirm one point at 8B.
- **Failures as data.** Log NCCL timeouts per grouping (job 5946375 is one inside a large client). They show how robust each grouping is in practice.
