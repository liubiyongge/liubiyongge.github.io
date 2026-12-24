---
permalink: /
title: "Biyong Liu (刘必勇)"
excerpt: "Systems Engineer — Distributed Storage & Database Engines -> LLM Serving, GPU Kernels & Self-Evolving Inference"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am **Biyong Liu (刘必勇 / `liubiyongge`)**, a systems engineer focused on the intersection of **distributed storage & database internals** and **LLM inference systems, GPU kernels, and verification-driven self-evolving engines**.

Before pivoting deeply into AI infrastructure and GPU performance engineering, I built production distributed database storage internals in **OceanBase** and conducted graduate research on **LSM-trees and ZNS SSDs** at Huazhong University of Science and Technology (HUST).

---

## Systems Engineering & Open-Source Proof of Work

### LLM Serving, GPU Kernels & Self-Evolving Inference
- **SGLang Upstream Contributor ([`sgl-project/sglang#18843`](https://github.com/sgl-project/sglang/pull/18843), Merged):** Implemented the **SLRU eviction policy** and fixed a `RadixCache` `hit_count` accounting bug to improve KV-cache hit stability under RAG and batch-scan workloads. Also authored fused OpenAI Triton kernels (`RMSNorm + interleaved RoPE`) for SGLang-Diffusion DiT attention blocks.
- **[`Triton-Tutorial`](https://github.com/liubiyongge/Triton-Tutorial):** Built an open-source, bilingual (EN/CN) interactive OpenAI Triton GPU programming tutorial and LeetCode-style practice platform (Vue + Monaco Editor + FastAPI sandboxed GPU execution).
- **Current Research Focus:** Automated GPU kernel optimization (`FlashInfer-Bench`), KV-cache storage tiering, and **verification-first self-evolving inference engines** (minimizing $C_{\text{verify}}$ via execution-free proxies, differential testing, and hardware-grounded cascades).

### Distributed Databases & Storage Systems
- **OceanBase Storage Engine ([34 merged production C++ commits](https://github.com/oceanbase/oceanbase/commits?author=liubiyongge)):** Core contributor to OceanBase Direct Load & Incremental Direct Load storage pipelines (`ObDirectLoad*`, `ObTableLoad*`, `delete_insert_engine`, heap table local unique index support, CLOG macro block inspection, and storage concurrency/GC reliability). Earlier built a storage-layer parallel data migration tool achieving ~60x speedup over SQL-layer migration.
- **Distributed Consensus & Storage Engines:** Member & contributor at [`eraft-io/eraft`](https://github.com/eraft-io/eraft/pull/158) (PR `#158`), author of [`BlockDB`](https://github.com/liubiyongge/BlockDB) (block-grained LSM-tree compaction with YCSB), and RDMA/ZenFS/RocksDB internals.

---

## Selected Peer-Reviewed Publications

*(Note: For academic disambiguation, my computer systems publications are indexed strictly under the DOIs below.)*

1. **LifetimeKV: Narrowing the Lifetime Gap of SSTs in LSMT-Based KV Stores for ZNS SSDs**  
   **Biyong Liu** (1st Author), Yuan Xia, Xueliang Wei, Wei Tong. *IEEE 41st International Conference on Computer Design (ICCD 2023, CCF-B)*, pp. 300–307.  
   [[DOI: 10.1109/iccd58817.2023.00053](https://doi.org/10.1109/iccd58817.2023.00053)] — Reduced ZNS SSD GC migration by **71%** and increased throughput by **108%** over RocksDB.
2. **ZNSKV: Reducing Data Migration in LSMT-Based KV Stores on ZNS SSDs**  
   Denghui Wu, **Biyong Liu** (2nd Author), Wei Zhao, Wei Tong. *IEEE 40th International Conference on Computer Design (ICCD 2022, CCF-B)*, pp. 411–414.  
   [[DOI: 10.1109/iccd56317.2022.00067](https://doi.org/10.1109/iccd56317.2022.00067)] — Reduced write amplification by **34%**, boosted throughput by **32%**, and improved space utilization by **1.7x**.
3. **Exploring Nonintrusive Measurements of Spatio-Temporal Portrait of Microservices**  
   Tao Zeng, Zichen Xu, Dan Wu, Xiaoling Li, **Biyong Liu**, et al. *Software: Practice and Experience (SPE)*, Vol. 54, No. 10, 2024.  
   [[DOI: 10.1002/spe.3234](https://doi.org/10.1002/spe.3234)]
4. **Nonintrusive Measurement on Temporal and Spatial Features of Microservice Inferences**  
   Xiaoling Li, Tao Zeng, **Biyong Liu**, et al. *IEEE SmartWorld / 19th UIC 2022*.  
   [[DOI: 10.1109/smartworld-uic-atc-scalcom-digitaltwin-pricomp-metaverse56740.2022.00030](https://doi.org/10.1109/smartworld-uic-atc-scalcom-digitaltwin-pricomp-metaverse56740.2022.00030)]

---

## Curated Technical Writing (Bilingual Index)

I publish deep-dive engineering notes in Chinese on Zhihu (**[悟悠](https://www.zhihu.com/people/liu-bi-yong-84)**, 27 original articles) and bilingual essays on this blog:

### Series 1: GPU Kernel & Nsight Compute Profiling (12 Articles, Chinese)
- **Foundations & Bandwidth Budgeting:** Roofline modeling; why theoretical HBM traffic diverges from Nsight measurements; deriving execution time from compute/data budgets.
- **Real Kernel Case Studies:** End-to-end Nsight Compute dissection of `silu_and_mul` and `RMSNorm`; pinpointing `Long Scoreboard` stalls down to exact instructions.
- **Microarchitecture Deep Dives:** Understanding Warp Stalls; Occupancy vs. latency hiding; coalesced memory access & shared-memory tiled transpose; hiding input load latency with ILP; accurate CUDA kernel benchmarking methodology.

### Series 2: SGLang & Distributed LLM Serving Internals (14 Articles, Chinese)
- **Execution & Parallelism:** CUDA Graph mechanics in SGLang Prefill & Decode; unified sharding mental model across DP, TP, PP, EP, PCP, and DCP; long-context parallelism (PCP, DCP, Helix).
- **Attention & MoE Engineering:** Explicit KV reconstruction vs. implicit Q absorption in MLA inference; choosing SGLang MLA Attention Backends; choosing `--moe-runner-backend` vs. `--moe-a2a-backend`; TP vs. EP tradeoffs for MoE (communication, matrix shapes, weight reuse).
- **Prefill-Decode Disaggregation & Latency:** SGLang Prefill PP scheduling & skipping redundant communication for lower TTFT; Skip-Softmax for long-context Prefill acceleration; Decode resource allocation in PD-disaggregated serving; why single-node low-latency Decode usually avoids PP.

---

## Education

- **M.S. in Computer Architecture (Storage Systems & Techniques)**, Huazhong University of Science and Technology (HUST WNLO, Data Storage & Application Lab), 2021–2024 *(Recommended Admission / 保送)*.
- **B.E. in Network Engineering (Rank #1 in Major)**, Nanchang University (Qianhu / Jiluan Honors Experimental Class), 2017–2021. *ASC19 Student Supercomputer Challenge 2nd Prize (Top 8% globally); CUMCM National 2nd Prize (Captain).*

---

## Contact

I enjoy connecting with systems engineers and researchers working on **LLM serving, GPU kernels, storage/KV-cache tiering, and self-evolving AI infrastructure**.

- **GitHub:** [github.com/liubiyongge](https://github.com/liubiyongge)
- **X (Twitter):** [@liubiyongge](https://x.com/liubiyongge)
- **Zhihu:** [悟悠 (liu-bi-yong-84)](https://www.zhihu.com/people/liu-bi-yong-84)
- **Email:** `liubiyongge@163.com`
