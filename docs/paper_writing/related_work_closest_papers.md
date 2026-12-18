# OmniFed related work: closest papers to read

@Shruti

## Purpose

These 14 papers are the published work closest to OmniFed as it stands today, ranked by how directly a reviewer would compare them to it. OmniFed today means cross-silo federated training of large models, a central server that only aggregates, and facilities with their own local communicator. Facilities reach the server over gRPC, compression sits on the communicator, and a client can be a multi-node TorchTitan job. This setup has run across Frontier and Lux.

Two facts stand out. Most of the closest work appeared in 2026 on DOE leadership systems, and papers 1, 2, 3 and 6 use Frontier. Three OmniFed authors (Kotevska, Tyagi, Wang) are co-authors of paper 5, and Kotevska is also an author of papers 1 and 6.

Venues and years were checked against arXiv listings, proceedings pages and authors' pages. Descriptions come from abstracts and project highlights, not full texts. Papers 1, 2 and 5 are arXiv preprints with no venue yet.

## At a glance

Papers 1–7 are the closest work, 8–10 are the frameworks reviewers will compare against, and 11–14 cover low-communication training and the transport layer.

| # | Paper | Venue | Year |
| --- | --- | --- | --- |
| 1 | [Cross-Facility LLM Pre-training on HPC](https://arxiv.org/abs/2610.03457) | arXiv preprint | 2026 |
| 2 | [Scalable Cross-Facility Federated Learning for Scientific Foundation Models on Multiple Supercomputers](https://arxiv.org/abs/2603.19544) | arXiv preprint | 2026 |
| 3 | [FedQueue: Queue-Aware Federated Learning for Cross-Facility HPC Training](https://arxiv.org/abs/2605.02125) | ICML | 2026 |
| 4 | [Photon: Federated LLM Pre-Training](https://proceedings.mlsys.org/paper_files/paper/2025/hash/185087ea328b4f03ea8fd0c8aa96f747-Abstract-Conference.html) | MLSys | 2025 |
| 5 | [From Pilots to Production: Lessons in Cross-Institutional Federated Training and AI for Science](https://arxiv.org/abs/2609.39803) | arXiv preprint | 2026 |
| 6 | [Scalable Federated Learning for Scientific Foundation Models on Leadership-Class Systems](https://dx.doi.org/10.1145/3805621.3807639) | EuroMLSys (with EuroSys) | 2026 |
| 7 | [Placing the Control Plane: Cloud-Native Federated Learning Across Batch-Scheduled HPC](https://arxiv.org/abs/2611.30381) | SC26 Workshops (ECHO) | 2026 |
| 8 | [Advances in APPFL](https://arxiv.org/abs/2409.11585) | IEEE CCGrid | 2025 |
| 9 | [Flight: A FaaS-Based Framework for Complex and Hierarchical Federated Learning](https://arxiv.org/abs/2409.16495) | Future Generation Computer Systems | 2026 |
| 10 | [NVIDIA FLARE: Federated Learning from Simulation to Real-World](https://arxiv.org/abs/2210.13291) | NeurIPS Workshop on Federated Learning | 2022 |
| 11 | [DiLoCo: Distributed Low-Communication Training of Language Models](https://arxiv.org/abs/2311.08105) | arXiv | 2023 |
| 12 | [OpenDiLoCo](https://arxiv.org/abs/2407.07852) | arXiv; listed at ICML 2024 | 2024 |
| 13 | [Streaming DiLoCo with Overlapping Communication](https://arxiv.org/abs/2501.18512) | arXiv | 2025 |
| 14 | [Understanding Communication Backends in Cross-Silo Federated Learning](https://arxiv.org/abs/2604.10859) | IEEE ICC | 2026 |

## Tier 1: closest work

These seven papers train or fine-tune large models across separate HPC sites, or study where the server and clients should run. Read them first.

### 1. Cross-Facility LLM Pre-training on HPC: Elastic Aggregation, Lease-Based Data Allocation, and Queue-Aware Placement

*arXiv preprint, 2026 (v1 Oct 2, v2 Dec 16). Palanciyan, van Osch, van der Wal, Kotevska, Kok.* [arXiv](https://arxiv.org/abs/2610.03457)

Pre-trains one LLM across three batch-scheduled supercomputers with no shared filesystem, up to 7,400 km apart: Snellius (H100), LUMI and Frontier (MI250X). It extends DiLoCo so sites can join or leave between rounds. A lease service hands out corpus blocks and reclaims them when a site fails, and placement uses scheduler wait estimates. Qwen3-0.6B on C4 reaches perplexity 33.4 across three sites versus 28.2 centralized.

### 2. Scalable Cross-Facility Federated Learning for Scientific Foundation Models on Multiple Supercomputers

*arXiv preprint, 2026 (Mar 20). Y. Li, Z. Li, Chard, Foster, Munson, Madduri, K. Kim (Argonne).* [arXiv](https://arxiv.org/abs/2603.19544)

A cross-facility FL framework built on APPFL, with Globus Compute and Globus Transfer orchestrating four DOE leadership supercomputers. It measures how hardware and scheduler differences affect training, and shows algorithm choice matters under real HPC scheduling. It fine-tunes an LLM on a chemistry instruction dataset; a DOE highlight reports LLaMA-2 7B on Aurora, Polaris, Frontier and Perlmutter.

### 3. FedQueue: Queue-Aware Federated Learning for Cross-Facility HPC Training

*ICML 2026. Y. Li, Dey, Z. Li, Raghavan, Madduri, K. Kim.* [arXiv](https://arxiv.org/abs/2605.02125)

Argues that batch-queue wait, not compute speed, dominates wall time in cross-facility FL. It predicts each facility's queue delay online, admits updates up to a cutoff, buffers late ones, and down-weights stale updates. It proves O(1/√R) convergence for non-convex objectives under bounded staleness. A real cross-facility run improves 20.5% over baselines; simulations cut time to target accuracy by up to 60%.

### 4. Photon: Federated LLM Pre-Training

*MLSys 2025. Sani et al. (Cambridge, Flower).* [Proceedings](https://proceedings.mlsys.org/paper_files/paper/2025/hash/185087ea328b4f03ea8fd0c8aa96f747-Abstract-Conference.html)

A complete open-source system on Flower for cross-silo federated pre-training of LLMs from scratch, up to 7B parameters. Its 7B models reach better perplexity than centralized pre-training. It cuts wall time 35% versus distributed baselines by communicating 64× to 512× less, and converges about 2× faster than DiLoCo. It is the best-known peer-reviewed federated LLM pre-training system.

### 5. From Pilots to Production: Lessons in Cross-Institutional Federated Training and Artificial Intelligence for Science

*arXiv preprint, 2026 (v1 Sep 30, v2 Oct 14). Kotevska, Carlson, Gao, Jeanson, Y. Li, Naseri, Ryu, Tyagi, Watkins, Wang, Madduri, K. Kim.* [arXiv](https://arxiv.org/abs/2609.39803)

A lessons paper drawn from five federated AI efforts across DOE labs, industry and open source. One case is CHANDLER: Sandia, Los Alamos and Livermore train one LLM with torchtitan as the local trainer. That team compared NVFlare, Flower and APPFL on Llama 3.x at 1B, 8B and 70B. It covers memory, reliability, synchronization, privacy and trust, and lists open problems such as asynchronous federation.

### 6. Scalable Federated Learning for Scientific Foundation Models on Leadership-Class Systems

*EuroMLSys '26 (co-located with EuroSys), 2026. Kotevska, Nguyen, Ferreira da Silva, Engelmann, Balaprakash (ORNL).* [DOI](https://dx.doi.org/10.1145/3805621.3807639)

Claims the first system-level characterization of federated fine-tuning of pretrained foundation models on an exascale machine, Frontier, with up to 96 clients. It tests accuracy under data heterogeneity, client dropout and differential-privacy noise. Its main finding is that communication and synchronization, not learning, are the bottleneck at scale.

### 7. Placing the Control Plane: Cloud-Native Federated Learning Across Batch-Scheduled HPC

*SC26 Workshops (ECHO workshop), IEEE 2026, pp. 2973–2982. Wright, Day, Daniels, S. Li, MacLeod, Baxter, Kawafi, Lane, Woods, Alam.* [arXiv](https://arxiv.org/abs/2611.30381)

Asks where the FL server and each client's long-running control process should live when HPC only offers time-limited batch jobs. The server sees only updates and metadata, so it can sit on neutral infrastructure; the client process must stay inside its site. It runs unmodified FLARE-wrapped Flower across Isambard-AI, Isambard 3 and Zenith, and proposes Kubernetes-as-a-service for the client side.

## Tier 2: frameworks reviewers will compare against

These are the general FL frameworks behind most of the Tier 1 deployments. A reviewer will ask how OmniFed differs from each.

### 8. Advances in APPFL: A Comprehensive and Extensible Federated Learning Framework

*IEEE CCGrid 2025. Z. Li et al. (Argonne).* [arXiv](https://arxiv.org/abs/2409.11585)

The main DOE FL framework, and the base of papers 2 and 3. It is modular, handles heterogeneity and security, and supports MPI, gRPC and Globus Compute as backends. It evaluates communication efficiency, privacy, compute and resource use, with case studies of vertical, hierarchical and decentralized FL. The OmniFed workshop paper cites only the 2022 APPFL version.

### 9. Flight: A FaaS-Based Framework for Complex and Hierarchical Federated Learning

*Future Generation Computer Systems, vol. 174, 2026. Hudson, Hayot-Sasson, Babuji, Baughman, Pauloski, R. Chard, Foster, K. Chard.* [arXiv](https://arxiv.org/abs/2409.16495)

FL over multi-tier hierarchies, not just two tiers, built on Globus Compute. It supports asynchronous aggregation and separates the control plane from the data plane. Against Flower, it scales to 2,048 simultaneous devices, and its hierarchy cuts communication overhead by more than 60%. It is the closest prior work that treats hierarchical topology as a first-class feature.

### 10. NVIDIA FLARE: Federated Learning from Simulation to Real-World

*NeurIPS 2022 Workshop on Federated Learning. Roth et al. (NVIDIA).* [arXiv](https://arxiv.org/abs/2210.13291)

A component-based FL SDK that runs the same code in simulation and production. It provisions security credentials for real deployments and includes homomorphic encryption and privacy filters. Its gRPC layer chunks and streams large messages automatically. It orchestrated CHANDLER (paper 5) and wraps Flower in paper 7.

## Tier 3: low-communication training and transport

These papers cover the algorithms that make cross-site LLM training cheap enough to run, and how the bytes move between sites.

### 11. DiLoCo: Distributed Low-Communication Training of Language Models

*arXiv, 2023. Douillard et al. (Google DeepMind).* [arXiv](https://arxiv.org/abs/2311.08105)

Trains on poorly connected islands of devices. Each island takes many local AdamW steps, then an outer Nesterov-momentum step is applied to the averaged update. It communicates about 500× less than standard data-parallel training. It is the base algorithm of papers 1 and 4, and DiLoCo is already an algorithm in OmniFed.

### 12. OpenDiLoCo: An Open-Source Framework for Globally Distributed Low-Communication Training

*arXiv 2024; listed at ICML 2024, likely a workshop. Jaghouar, Ong, Hagemann (Prime Intellect).* [arXiv](https://arxiv.org/abs/2407.07852)

An open replication of DiLoCo scaled past 1B parameters and trained across two continents and four countries. It ships a torch.distributed version and a peer-to-peer version on the Hivemind library. The Llama-150M and Llama-1B starting weights used in OmniFed's C4 runs come from Prime Intellect.

### 13. Streaming DiLoCo with Overlapping Communication: Towards a Distributed Free Lunch

*arXiv, 2025. Douillard et al. (Google DeepMind, Google Research).* [arXiv](https://arxiv.org/abs/2501.18512)

Splits the model into fragments that synchronize at different times, overlaps communication with compute, and quantizes what workers exchange. It approaches data-parallel quality with far lower peak bandwidth. These are the same levers as OmniFed's planned optimized gRPC path: overlap, partitioned chunks and smaller payloads.

### 14. Understanding Communication Backends in Cross-Silo Federated Learning

*IEEE ICC 2026. Ziashahabi, He, Avestimehr (USC, FedML).* [arXiv](https://arxiv.org/abs/2604.10859)

Benchmarks MPI, gRPC and PyTorch RPC for cross-silo FL, point-to-point and end-to-end, across model sizes and realistic networks. It adds gRPC+S3, a hybrid backend for sending large models across geo-distributed sites, with up to 3.8× end-to-end speedup over plain gRPC. It is the closest study to OmniFed's gRPC and TorchDist measurements.

## Background and sources

The OmniFed workshop paper already cites most of the older framework papers, so they are not ranked above. One recent position paper is useful for framing.

- [Flower: A Friendly Federated Learning Research Framework](https://arxiv.org/abs/2007.14390) — arXiv, 2020
- [FedML: A Research Library and Benchmark for Federated Machine Learning](https://arxiv.org/abs/2007.13518) — arXiv, 2020
- [FederatedScope-LLM](https://arxiv.org/abs/2309.00363) — KDD, 2024
- [Research in Collaborative Learning Does Not Serve Cross-Silo Federated Learning in Practice](https://arxiv.org/abs/2510.12595) — Kuo, Yadav, Smith, arXiv, 2025. Compares the top 200 cited cross-silo FL papers with 21 practitioner interviews and finds the research agenda misaligned with practice.

**How details were checked.** The arXiv pages for papers 1, 2, 3, 5, 7, 9 and 14 were opened directly, along with the [AI4S-PPFL publications page](https://ai4s-ppfl.github.io/publications/) that confirms FedQueue at ICML 2026. The ACM and ORNL pages for paper 6 refused automated access, so its authors and venue come from search listings. Flight's journal volume comes from a publisher listing, not the arXiv page.

**Other sources:**

- [DOE highlight: first cross-facility FL deployment](https://ai4s-ppfl.github.io/highlights/20251118%20-%20APPFL%20Deployment.pdf)
- [DOE highlight: FedQueue](https://ai4s-ppfl.github.io/highlights/20260522%20-%20FedQueue.pdf)
- [Sandia Lab News: three national security laboratories, one AI model](https://www.sandia.gov/labnews/2025/12/18/three-national-security-laboratories-one-ai-model/)
- [OmniFed at the SC'25 ExHetAI workshop](https://sc25.supercomputing.org/proceedings/workshops/workshop_pages/ws_exhetai106.html)
