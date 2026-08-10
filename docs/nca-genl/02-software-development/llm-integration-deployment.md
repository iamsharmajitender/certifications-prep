# LLM Integration & Deployment

> Domain: **Software Development (24%)**. NVIDIA lists "LLM integration and deployment" explicitly and this is where NVIDIA-specific inference tooling appears.

## Training vs inference

- **Training** — learn weights (compute-heavy, batch, offline).
- **Inference** — use the trained model to generate outputs (latency-sensitive, often real-time).

Most deployment concerns are about **inference**: latency, throughput, cost, memory.

## Serving LLMs via APIs

- Expose the model behind an **API endpoint** (REST/gRPC); apps send prompts, receive completions.
- **Streaming** (token-by-token, server-sent events) improves perceived latency.
- **Batching** multiple requests together improves GPU throughput; **continuous/in-flight batching** is the modern optimization.
- Managed model APIs (OpenAI-style) vs **self-hosted** (control, privacy, cost at scale).

## NVIDIA inference stack (recognize each)

| Component | Purpose |
|---|---|
| **NVIDIA NIM** (NVIDIA Inference Microservices) | Prebuilt, optimized, containerized model endpoints with a standard API for easy deployment |
| **Triton Inference Server** | Serve models from any framework (PyTorch, TF, ONNX, TensorRT); dynamic batching, multi-model, multi-GPU |
| **TensorRT / TensorRT-LLM** | Compile/optimize models for fast GPU inference (kernel fusion, quantization, paged KV cache) |
| **NeMo** | Build/train/customize models before deployment |
| **CUDA / cuDNN** | Low-level GPU acceleration primitives |
| **NGC** | Catalog of GPU-optimized containers/models |

Exam framing: **Triton = general inference server; TensorRT-LLM = LLM inference optimizer; NIM = packaged microservice endpoint.**

## Optimization techniques for inference

| Technique | What it does | Trade-off |
|---|---|---|
| **Quantization** (FP16/BF16/INT8/INT4) | Lower-precision weights → less memory, faster | Small accuracy loss |
| **Distillation** | Train a smaller "student" to mimic a large "teacher" | Smaller/faster, some quality loss |
| **Pruning** | Remove low-importance weights | Smaller model |
| **KV cache** | Cache attention keys/values so past tokens aren't recomputed | Uses memory, speeds decoding |
| **Batching** | Process many requests per GPU pass | Higher throughput, some latency |
| **Speculative decoding** | Small model drafts, large model verifies | Faster generation |
| **Mixed precision** | FP16/BF16 compute | Faster, less memory |

**Quantization** is the headline technique: it shrinks memory footprint so large models fit on fewer/smaller GPUs and run faster, with minimal accuracy loss. INT8/INT4 are common for deployment.

## Key deployment metrics

- **Latency** — time to response. Often split into **TTFT** (time to first token) and **TPOT/inter-token latency**.
- **Throughput** — tokens or requests per second (drives cost efficiency).
- **Cost per token / per request.**
- **GPU memory** — must fit model weights + KV cache + activations.
- **Accuracy/quality** — don't optimize speed into wrong answers.

There's a **latency vs throughput trade-off**: larger batches raise throughput but can raise per-request latency.

## Scaling & parallelism (training + large-model inference)

- **Data parallelism** — replicate model, split the data batch across GPUs.
- **Tensor / model parallelism** — split a single model's layers/tensors across GPUs (needed when a model doesn't fit on one GPU; Megatron).
- **Pipeline parallelism** — split layers into stages across GPUs.

## Practical integration concerns

- **Prompt/version management**, **caching** frequent responses, **rate limiting**, **timeouts/retries**.
- **Guardrails** on inputs/outputs (see Trustworthy AI) — e.g., NeMo Guardrails.
- **Observability** — log prompts/latency/token usage; monitor for drift and abuse.
- **Cost control** — cache, right-size the model, quantize, use smaller models where possible.

## Quantization in more depth

Precision formats and their trade-offs:

| Format | Bits | Note |
|---|---|---|
| **FP32** | 32 | Full precision; training default historically |
| **FP16 / BF16** | 16 | Mixed-precision training/inference; BF16 has larger range, more stable |
| **INT8** | 8 | Common inference quantization; ~4× smaller than FP32 |
| **INT4 / NF4** | 4 | Aggressive; used by QLoRA; largest savings, more accuracy risk |

- **Post-training quantization (PTQ)** — quantize an already-trained model (fast, no retraining).
- **Quantization-aware training (QAT)** — simulate quantization during training for better accuracy.
- **Weight-only vs weight+activation** quantization trade accuracy for speed differently.

Memory intuition: a 7B model is ~28 GB in FP32, ~14 GB in FP16, ~7 GB in INT8, ~3.5 GB in INT4 — which decides how many/what GPUs you need.

## Batching and the latency/throughput curve

- **Static batching** — wait to fill a batch; simple but adds latency and wastes cycles when requests finish at different times.
- **Dynamic batching** (Triton) — group requests arriving close together.
- **Continuous / in-flight batching** (vLLM, TensorRT-LLM) — add/remove sequences from the batch as they start/finish → far higher GPU utilization for LLM serving.
- **PagedAttention** — manages the KV cache in non-contiguous "pages" to reduce memory fragmentation and fit more concurrent requests.

Fundamental trade-off: bigger batches raise **throughput** (tokens/sec across users) but can raise **per-request latency**.

## Where inference time goes

Autoregressive generation has two phases:
- **Prefill** — process the whole prompt in parallel → produces the first token (drives **TTFT**).
- **Decode** — generate tokens one at a time, reusing the **KV cache** (drives **inter-token latency / TPOT**).

Long prompts make prefill expensive; long outputs make decode expensive. This framing explains many optimization choices.

## Deployment patterns & operational concerns

- **Managed API vs self-hosted** — managed = fast to start, per-token cost, data leaves your boundary; self-hosted = control, privacy, better unit economics at scale, ops burden.
- **Autoscaling** — scale replicas to traffic; GPUs are expensive, so scale-to-zero and right-sizing matter.
- **Caching** — cache identical/similar prompts and embeddings to cut cost/latency.
- **Fallbacks & timeouts** — degrade gracefully (smaller model, cached answer) on overload.
- **Model/prompt versioning** — track which model+prompt produced which output; enable rollback.
- **Cost controls** — smaller/quantized models, caching, max-token limits, routing easy queries to cheap models.
- **Guardrails & PII filtering** on inputs and outputs (see Trustworthy AI).
- **Observability** — log latency (TTFT/TPOT), token usage, error rates, and quality/drift signals.

## Edge & on-device

Smaller/quantized/distilled models (or NVIDIA Jetson for edge) enable **local inference** — lower latency, offline capability, and data privacy (data never leaves the device), at the cost of model capability.

## Exam signals

- **Triton (general serving) vs TensorRT-LLM (LLM optimization) vs NIM (microservice endpoint).**
- **Quantization** = lower precision → less memory + faster inference, minor accuracy loss.
- **Distillation** = small student mimics large teacher.
- **KV cache** speeds autoregressive decoding by reusing past attention state.
- Deployment metrics: **latency (TTFT), throughput, cost, GPU memory**; batching trades latency for throughput.
- **Tensor/model parallelism** when a model doesn't fit on one GPU; data parallelism to scale training throughput.
