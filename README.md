# TopoVision-2B

**TopoVision-2B** is a 2B-parameter vision-language model specialized in parsing software architecture diagrams, flowcharts, and event-driven pipelines into structured, directed JSON graphs (`direction`, typed `nodes`, and conditional `edges`).

Built on the **Qwen3.5-2B** multimodal backbone, TopoVision-2B was post-trained using a two-stage **Supervised Fine-Tuning (SFT) + Reinforcement Learning with Verifiable Rewards (RLVR / GRPO)** pipeline to preserve decision branch labels, recover multi-branch fan-in convergence, and eliminate dropped arrows.

![TopoVision-2B Architecture Extraction & Audit Demo](topovision.png)

## Pretrained Weights (Hugging Face)

| Release | Format | Target Runtime | Link |
| :--- | :--- | :--- | :--- |
| **TopoVision-2B** | 16-bit Safetensors | `transformers` / `vLLM` | [Raja526/TopoVision-2B](https://huggingface.co/Raja526/TopoVision-2B) |
| **TopoVision-2B-GGUF** | `Q8_0` + `F16` mmproj | `llama.cpp` (4 GB VRAM / CPU) | [Raja526/TopoVision-2B-GGUF](https://huggingface.co/Raja526/TopoVision-2B-GGUF) |

## Benchmark Results (30 Unseen Architectures)

Evaluated locally in `Q8_0` GGUF format on an **NVIDIA Quadro P1000 (4 GB VRAM)** at `1024` vision tokens (`-c 2048 --temp 0`) across 30 unseen system architecture diagrams (**15 Graphviz** in-distribution + **15 Mermaid** zero-shot out-of-distribution):

| Split | Diagrams (N) | JSON Valid | Node Recall | **Node F1** | Edge Recall | **Directed Edge F1** | Avg Latency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Graphviz (In-Distribution)** | 15 | 100.0% | 100.0% | **98.2%** | 98.7% | **95.5%** | 19.81s |
| **Mermaid (Zero-Shot OOD)** | 15 | 100.0% | 100.0% | **95.7%** | 95.8% | **90.8%** | 19.30s |
| **Overall Combined** | **30** | **100.0%** | **100.0%** | **97.0%** | **97.3%** | **93.2%** | **19.56s** |

## Real-Time Use Cases
- **Infrastructure-as-Code (IaC) Compilation:** Compiles Lucidchart, Draw.io, or Mermaid architecture diagrams into `docker-compose.yml` sandboxes and Kubernetes manifests.
- **Automated Architecture Linting:** Runs graph analysis on extracted topologies to flag single points of failure (SPOFs), missing failover paths, and orphan services before deployment.
- **Legacy Runbook Digitization:** Converts static flowchart PDFs into executable Temporal workflows, Apache Airflow DAGs, or LangGraph state machines.
- **Air-Gapped GraphRAG Indexing:** Extracts dependency graphs from proprietary diagrams 100% locally on 4 GB VRAM hardware without external cloud APIs.

## Inference Quickstart (`llama.cpp`)

```bash
llama-mtmd-cli \
  -m Qwen3.5-2B.Q8_0.gguf \
  --mmproj Qwen3.5-2B.F16-mmproj.gguf \
  --image architecture.png \
  --image-min-tokens 1024 \
  --image-max-tokens 1024 \
  -c 2048 \
  -ngl 99 \
  --temp 0 \
  -p "Parse this flowchart diagram into a directed JSON graph with 'direction', 'nodes' (id, label, node_type), and 'edges' (source, target, condition). Return ONLY valid JSON."
