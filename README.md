# Aprameya C V

**AI engineer at Oracle** · Bengaluru, India

I build and deploy agentic and generative AI systems on cloud infrastructure, from fine-tuning and GPU serving to the networking and Terraform underneath. Most of what follows is measured rather than described: every repository ships its own benchmark, and the result that did not work is reported next to the one that did.

[Portfolio](https://aprameyacv.site) · [LinkedIn](https://www.linkedin.com/in/aprameyacv/) · [Hugging Face](https://huggingface.co/apracv) · [Email](mailto:aprameyacv01@gmail.com)

## Featured repositories

| Repository | What it does | Result |
|---|---|---|
| [**pramana**](https://github.com/Aprameya-C-V/pramana) | Open-source 2B and 0.8B decision models that return a probability for every option plus a separate confidence score. LoRA on soft gold labels, decoupled calibration, 0.8B to 2B cascade. | 80% accuracy across 2,000 decisions, 0.038 confidence calibration error |
| [**hbc-rag**](https://github.com/Aprameya-C-V/hbc-rag) | Agentic RAG for legal contract QA: planner and verifier under a hop cap, pgvector HNSW and full-text retrieval fused by reciprocal rank fusion, with a paired evaluation harness. | Four passages per hop instead of one raised clause hit from 47% to 58% and halved median latency |
| [**cg-bi**](https://github.com/Aprameya-C-V/cg-bi) | Two-tier multimodal cascade for wind turbine blade inspection: a cheap model labels every image, the uncertain 36% escalate to a stronger one. | 92% critical-defect recall at 47% of the strong tier's cost |
| [**speclane**](https://github.com/Aprameya-C-V/speclane) | Reproducible vLLM serving profile for 27B FP8 and 9B models under agent-style traffic, with a baseline and one-change-at-a-time sweep. | Multi-token prediction lifted throughput from 78 to 175 tokens/s at no measured accuracy cost |
| [**edge-ai-inference-engine-k3s**](https://github.com/Aprameya-C-V/edge-ai-inference-engine-k3s) | Quantized GGUF serving behind an OpenAI-compatible API on a CPU-only K3s cluster, Helm-packaged, with inference metrics driving pod autoscaling. | 14 to 16 tokens/second sustained, replicas scaled on inference load |
| [**autonomous-clinical-data-pipeline**](https://github.com/Aprameya-C-V/autonomous-clinical-data-pipeline) | Agentic ingestion for HL7v2 and FHIR R4, with semantic mapping to ICD-10-CM and SNOMED-CT. | Medallion analytics over mapped records in DuckDB |

Also: [autonomous-clinical-data-pipeline](https://github.com/Aprameya-C-V/autonomous-clinical-data-pipeline) (HL7v2 and FHIR R4 ingestion), [demand-forecasting-platform](https://github.com/Aprameya-C-V/demand-forecasting-platform) (scheduled retraining, champion and challenger promotion, drift monitoring) and [agentic-supply-chain-operations-platform](https://github.com/Aprameya-C-V/agentic-supply-chain-operations-platform) (five-stage multi-agent workflow with an evaluation harness).

## What I work with

- **Agents and RAG:** ADK, LangGraph, LangChain, Deep Agents, OpenAI SDK, MCP; hybrid retrieval, pgvector, guardrails, agent memory
- **Inference and training:** vLLM, llama.cpp, speculative decoding, FP8 KV cache, CUDA, LoRA fine-tuning, Hugging Face
- **Cloud and infrastructure:** AWS, Google Cloud, OCI (Enterprise AI, Dedicated AI Clusters, OKE, landing zones, VCN, IAM, disaster recovery), Terraform
- **DevOps and languages:** Linux, Docker, Kubernetes (K3s, OKE), Helm, Prometheus, CI/CD; Python, TypeScript, SQL

## Recognition

- **Mastery Award**, Oracle EMEA TE Recognition Program, for a trademark platform serving hundreds of thousands of images.
- **EMEA Regional Winner and Global Top 15** of 150+ teams, Oracle internal hackathon, with a real-time speech-to-speech voice agent.

---

<sub>Bengaluru, India · open to applied AI and forward-deployed engineering roles.</sub>
