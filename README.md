# Enabling Edge-Native Inference for Lightweight Large Language Models with KubeEdge

## Summary

This RFC proposes a practical validation and reference architecture for running lightweight large language model inference on edge nodes managed by KubeEdge. The goal is to prove that KubeEdge can act as an edge-native infrastructure layer for generative AI workloads by covering the complete workflow: model packaging, edge-node scheduling, service exposure, lifecycle management, performance measurement, and operational documentation.

The proposal is intended for the CNCF KubeEdge project **"Edge-Native Inference for Lightweight LLMs"** in **2026 Term 2**.

The work is intentionally validation-first. It does not introduce a new KubeEdge model-serving CRD in the first phase. Instead, it uses existing KubeEdge and Kubernetes primitives to run two complementary inference profiles:

- **llama.cpp profile** for constrained CPU-first edge nodes using quantized GGUF models.
- **vLLM profile** for GPU-capable edge nodes where throughput, batching, and accelerator utilization are important.

Both profiles expose an OpenAI-compatible HTTP API so the same benchmark client, test prompts, and validation workflow can be reused across runtimes.

## Motivation

AI services are moving closer to where data is produced. Edge-side inference can reduce request latency, preserve privacy-sensitive data locally, reduce cloud bandwidth usage, and keep basic intelligence available during unstable cloud-edge connectivity.

KubeEdge already extends Kubernetes application orchestration and device management to edge hosts. It provides cloud-edge coordination through CloudCore and EdgeCore, edge workload management through Edged, local metadata support through MetaManager, and edge autonomy when the cloud-edge network is unstable. These properties make KubeEdge a strong candidate for managing lightweight LLM workloads at the edge.

The practical gap is that running generative AI at the edge requires more than starting a container. A useful reference must answer:

- how model artifacts are packaged and cached on edge nodes.
- how inference workloads are scheduled to heterogeneous edge hardware.
- how services are exposed to local and cloud clients.
- how startup, readiness, restart, and cleanup are handled.
- how latency, memory, CPU, GPU, and stability are measured.
- where KubeEdge behavior works well today and where examples, docs, or code fixes are needed.

This project will produce that reference by validating real lightweight LLM deployments on KubeEdge.

## Architecture Decision

Adopt a dual-runtime validation architecture:

- Use **llama.cpp** as the baseline runtime for small, quantized models on CPU-first or low-memory edge nodes.
- Use **vLLM** as the accelerated runtime for GPU-capable edge nodes and higher-throughput serving.
- Keep the workload interface consistent by exposing OpenAI-compatible HTTP endpoints from both runtimes.
- Use existing Kubernetes and KubeEdge resources for deployment, scheduling, image pre-pull, service exposure, and lifecycle validation.
- Capture operational gaps as issues or PRs instead of designing a new KubeEdge AI API before validation.

This design keeps the first phase grounded in what users can run today. It also produces a fair comparison between resource-efficient local inference and accelerator-backed high-throughput inference under KubeEdge.

## Goals

- Deploy and run at least one lightweight LLM on a KubeEdge edge node.
- Validate end-to-end inference through an OpenAI-compatible API.
- Provide two runtime profiles: `llama.cpp` and `vLLM`.
- Document model packaging and local model caching options.
- Validate scheduling to edge nodes through node labels, selectors, and resource requirements.
- Validate service exposure for local edge clients and cloud-side clients.
- Measure startup time, model load time, memory usage, CPU/GPU usage, inference latency, tokens per second, and runtime stability.
- Validate lifecycle behavior, including restart recovery and temporary cloud-edge disconnection.
- Identify and fix KubeEdge or example-repository issues found during validation.
- Publish a user-facing blog or website document explaining how to deploy lightweight LLMs on KubeEdge.

## Non-Goals

- Build a full model-serving platform inside KubeEdge in the first phase.
- Introduce a new `ModelService`, `InferenceService`, or AI-specific KubeEdge CRD before validation proves the need.
- Train or fine-tune LLMs on edge nodes.
- Support large multi-node distributed inference in the first phase.
- Replace projects such as KServe, Ray Serve, Triton, Ollama, llama.cpp, or vLLM.
- Guarantee production-grade SLOs for every edge hardware class.
- Design a full RAG system, vector database, or agent framework. A lightweight local Q&A or summarization scenario is included only as a validation workload.

## Terminology

- **Edge node**: A host joined to KubeEdge and running EdgeCore.
- **Inference runtime**: The server process that loads a model and serves generation requests. This proposal validates llama.cpp and vLLM.
- **Model artifact**: The model files required by the runtime, such as GGUF files for llama.cpp or Hugging Face model files for vLLM.
- **Inference service**: A Kubernetes workload and Service that expose model inference on an edge node.
- **Runtime profile**: A deployable configuration for one runtime, model, resource shape, and benchmark path.
- **Benchmark client**: A small client that sends prompts, records latency, measures tokens per second, and captures runtime behavior.
- **Edge autonomy**: The ability for already-deployed edge workloads to continue running during temporary cloud-edge connectivity loss.

## High-Level Architecture

```mermaid
graph TB
    User[User or Benchmark Client] --> API[Kubernetes API Server]
    API --> CloudCore[CloudCore]
    CloudCore <--> EdgeCore[EdgeCore]

    subgraph Cloud
        API
        CloudCore
        Scheduler[Kubernetes Scheduler]
        Metrics[Metrics and Logs Collector]
    end

    subgraph Edge Node
        EdgeCore
        Edged[Edged]
        MetaManager[MetaManager and Local Metadata]
        Cache[(Model Cache Volume)]
        Service[Inference Service]
        Runtime{Inference Runtime}
    end

    Scheduler --> Edged
    Edged --> Service
    Service --> Runtime
    Cache --> Runtime
    Metrics --> Runtime

    Runtime --> Llama[llama.cpp llama-server]
    Runtime --> VLLM[vLLM OpenAI Server]
```

KubeEdge manages the edge workload lifecycle, while the selected inference runtime owns model loading and request handling. The runtime is replaceable as long as it exposes the same HTTP API contract.

## Runtime Profiles

### Profile 1: llama.cpp

The llama.cpp profile is the default baseline for constrained edge devices.

| Field | Value |
| --- | --- |
| Runtime | `llama-server` |
| Container image | `ghcr.io/ggml-org/llama.cpp:server` |
| Primary model | `Qwen/Qwen3-0.6B-GGUF` |
| Model format | GGUF |
| Target hardware | CPU-first edge nodes, optional GPU offload |
| API | OpenAI-compatible `/v1/chat/completions` |
| Strengths | Low memory footprint, quantized model support, simple deployment |
| Tradeoffs | Lower throughput than GPU-oriented runtimes |

Example runtime command:

```bash
llama-server \
  -m /models/qwen3-0.6b-q4_k_m.gguf \
  -c 2048 \
  --host 0.0.0.0 \
  --port 8080 \
  --metrics
```

This profile validates whether small GGUF models can run on resource-constrained KubeEdge nodes with acceptable startup time, memory usage, and latency.

### Profile 2: vLLM

The vLLM profile validates GPU-capable edge nodes and higher-throughput serving.

| Field | Value |
| --- | --- |
| Runtime | vLLM OpenAI-compatible server |
| Container image | `vllm/vllm-openai:latest` |
| Primary model | `Qwen/Qwen3-0.6B` |
| Model format | Hugging Face model files |
| Target hardware | GPU-capable edge nodes |
| API | OpenAI-compatible `/v1/chat/completions` |
| Strengths | Throughput, batching, accelerator utilization |
| Tradeoffs | Higher image size, memory needs, and hardware requirements |

Example runtime command:

```bash
vllm serve Qwen/Qwen3-0.6B \
  --host 0.0.0.0 \
  --port 8000
```

This profile validates whether KubeEdge can manage accelerator-backed LLM serving on edge nodes and expose the same API as the llama.cpp baseline.

## Runtime Selection Policy

The proposal uses a clear runtime selection rule:

| Edge hardware | Recommended runtime | Reason |
| --- | --- | --- |
| CPU-only, memory constrained | llama.cpp | GGUF quantization and lower memory footprint |
| CPU-only, moderate memory | llama.cpp first, vLLM optional | llama.cpp is simpler; vLLM CPU mode can be explored if useful |
| NVIDIA GPU edge node | vLLM and llama.cpp comparison | vLLM should show stronger throughput and batching |
| AMD GPU edge node | vLLM ROCm profile if supported | Useful for accelerator validation |
| Unknown or unstable hardware | llama.cpp | Lower operational risk for baseline validation |

The RFC should not claim that one runtime is universally better. The outcome should show which runtime fits which edge profile.

## End-to-End Workflow

```mermaid
sequenceDiagram
    actor User
    participant K8s as Kubernetes API
    participant CloudCore
    participant EdgeCore
    participant Edged
    participant Runtime as Inference Runtime
    participant Client as Benchmark Client

    User->>K8s: Apply runtime Deployment and Service
    K8s->>CloudCore: Watch workload update
    CloudCore->>EdgeCore: Sync pod and service metadata
    EdgeCore->>Edged: Start inference pod
    Edged->>Runtime: Pull image, mount model cache, start server
    Runtime-->>Edged: Readiness endpoint healthy
    Client->>Runtime: POST /v1/chat/completions
    Runtime-->>Client: Generated response
    Client->>Client: Record latency, memory, tokens/sec
```

The same workflow is used for both runtime profiles. Runtime-specific differences are limited to image, command, model artifact, port, and resource requests.

## Model Packaging and Caching

Model artifacts are often larger than ordinary application assets. The proposal validates three packaging strategies:

### Option 1: Runtime Image Plus External Model Volume

The runtime image contains only the server. The model is mounted from a local edge path, PVC, or hostPath volume.

This is the preferred baseline because it separates runtime upgrades from model changes.

### Option 2: Init Container Model Download

An init container downloads the model into a shared volume before the inference server starts.

This is useful for repeatable demos, but it depends on network availability and should be paired with local caching.

### Option 3: Image-Bundled Model

The model is built into the container image.

This is useful for fully offline deployment, but image size grows quickly and image updates become expensive.

## KubeEdge Deployment Design

The reference deployment should use existing Kubernetes fields and KubeEdge behavior:

- label edge nodes with runtime capabilities, such as:
  - `node-role.kubernetes.io/edge`
  - `kubeedge.io/inference-runtime=llamacpp`
  - `kubeedge.io/inference-runtime=vllm`
  - `kubeedge.io/accelerator=nvidia`
- schedule inference pods using `nodeSelector` or node affinity.
- use resource requests and limits to avoid overcommitting constrained edge nodes.
- use `ImagePrePullJob` to pre-pull runtime images before starting the workload.
- use readiness probes to avoid routing traffic before model load completes.
- use restart policy and pod events to validate lifecycle behavior.
- use local model cache volumes to reduce cold-start overhead after restart.

Example llama.cpp deployment shape:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: qwen-llamacpp
  namespace: edge-ai
spec:
  replicas: 1
  selector:
    matchLabels:
      app: qwen-llamacpp
  template:
    metadata:
      labels:
        app: qwen-llamacpp
    spec:
      nodeSelector:
        node-role.kubernetes.io/edge: ""
        kubeedge.io/inference-runtime: llamacpp
      containers:
        - name: llama-server
          image: ghcr.io/ggml-org/llama.cpp:server
          args:
            - "-m"
            - "/models/qwen3-0.6b.gguf"
            - "-c"
            - "2048"
            - "--host"
            - "0.0.0.0"
            - "--port"
            - "8080"
            - "--metrics"
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "2"
              memory: "2Gi"
            limits:
              cpu: "4"
              memory: "4Gi"
          volumeMounts:
            - name: model-cache
              mountPath: /models
      volumes:
        - name: model-cache
          hostPath:
            path: /var/lib/kubeedge/models/qwen
            type: DirectoryOrCreate
```

Example vLLM deployment shape:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: qwen-vllm
  namespace: edge-ai
spec:
  replicas: 1
  selector:
    matchLabels:
      app: qwen-vllm
  template:
    metadata:
      labels:
        app: qwen-vllm
    spec:
      nodeSelector:
        node-role.kubernetes.io/edge: ""
        kubeedge.io/inference-runtime: vllm
        kubeedge.io/accelerator: nvidia
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest
          args:
            - "--model"
            - "Qwen/Qwen3-0.6B"
            - "--host"
            - "0.0.0.0"
            - "--port"
            - "8000"
          ports:
            - containerPort: 8000
          resources:
            limits:
              nvidia.com/gpu: "1"
              memory: "8Gi"
            requests:
              cpu: "4"
              memory: "8Gi"
          volumeMounts:
            - name: hf-cache
              mountPath: /root/.cache/huggingface
      volumes:
        - name: hf-cache
          hostPath:
            path: /var/lib/kubeedge/models/huggingface
            type: DirectoryOrCreate
```

The exact resource values must be adjusted during validation based on the edge hardware.

## Service Exposure

Both runtime profiles expose the same logical service contract:

```http
POST /v1/chat/completions
Content-Type: application/json
```

Example request:

```json
{
  "model": "qwen-edge",
  "messages": [
    {
      "role": "user",
      "content": "Summarize why edge inference is useful for industrial IoT."
    }
  ],
  "temperature": 0.2,
  "max_tokens": 128
}
```

Service exposure paths to validate:

1. **Local edge access**: a workload or benchmark client on the same edge node calls the service endpoint.
2. **Cluster service access**: a Kubernetes Service exposes the inference pod to other workloads.
3. **Cloud-to-edge access**: validate the available KubeEdge path for cloud-side clients, depending on cluster networking setup.
4. **Optional EdgeMesh access**: if EdgeMesh is enabled, validate service discovery and edge-aware communication.

## Lifecycle Management

```mermaid
stateDiagram-v2
    [*] --> Scheduled
    Scheduled --> PullingImage
    PullingImage --> LoadingModel
    LoadingModel --> Ready
    Ready --> Serving
    Serving --> Restarting: container restart or node pressure
    Restarting --> LoadingModel
    Serving --> Degraded: high latency or resource pressure
    Degraded --> Serving: recovers
    Serving --> Terminating: delete or update
    Terminating --> [*]
```

Lifecycle validation must capture:

- image pull and pre-pull behavior.
- model load time.
- readiness before accepting traffic.
- restart recovery time.
- behavior when model files are missing or corrupted.
- behavior when memory limits are too low.
- behavior when cloud-edge connectivity is temporarily unavailable.
- cleanup of pods, services, and local cache artifacts.

## Performance Measurement

The benchmark client should run the same prompt set against both runtime profiles and collect comparable results.

### Metrics

| Metric | Description |
| --- | --- |
| Startup time | Time from pod creation to container running |
| Model load time | Time from container start to readiness |
| First-token latency | Time from request start to first generated token, where available |
| End-to-end latency | Time from request start to full response |
| Tokens per second | Generated tokens divided by generation time |
| Memory usage | Container memory at idle and under load |
| CPU usage | CPU utilization during prompt processing |
| GPU usage | GPU memory and utilization for vLLM or GPU-offloaded llama.cpp |
| Stability | Error rate and restarts over a sustained run |

### Prompt Scenarios

1. **Local Q&A**
   - Short factual prompt.
   - Validates basic chat completion.

2. **Document summarization**
   - Medium context prompt.
   - Validates context handling and latency.

3. **Edge operations assistant**
   - Prompt asks the model to explain a local device or service alert.
   - Validates a realistic edge operations use case.

4. **Concurrency smoke test**
   - Send multiple requests concurrently.
   - Compare llama.cpp and vLLM behavior under light concurrency.

### Result Format

The RFC deliverable should include a result table like:

| Runtime | Model | Hardware | Startup | Memory idle | p50 latency | p95 latency | Tokens/sec | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| llama.cpp | Qwen3-0.6B GGUF | CPU edge node | TBD | TBD | TBD | TBD | TBD | Baseline |
| vLLM | Qwen3-0.6B | GPU edge node | TBD | TBD | TBD | TBD | TBD | Accelerator profile |

## Validation Environments

The project should define at least two validation environments:

### Minimal Edge Environment

- One Kubernetes control-plane node.
- One KubeEdge edge node.
- CPU-only inference.
- llama.cpp profile required.
- vLLM optional only if feasible.

### Accelerator Edge Environment

- One Kubernetes control-plane node.
- One KubeEdge edge node with GPU.
- llama.cpp profile for baseline.
- vLLM profile required.
- GPU metrics collection enabled where available.

## Failure Modes and Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Model download is slow or fails | Long startup or failed pod | Use local cache, init-container retry, or image-bundled model |
| Edge memory is insufficient | OOMKilled runtime | Use smaller quantized model and lower context size |
| vLLM image is too heavy for edge | Slow deployment | Use image pre-pull and GPU-only validation profile |
| GPU device plugin is missing | vLLM cannot schedule | Document prerequisite and fallback to llama.cpp |
| Service exposure differs by network setup | Inconsistent access path | Validate local, cluster, and optional EdgeMesh paths separately |
| Cloud-edge network disconnects | Control-plane operations fail | Validate already-running local inference continues |
| Runtime APIs differ subtly | Benchmark inconsistency | Use the OpenAI-compatible chat endpoint and a thin adapter if needed |

## Expected Deliverables

- A runnable reference architecture for lightweight LLM inference on KubeEdge.
- Example manifests for llama.cpp and vLLM runtime profiles.
- Model packaging and local caching guidance.
- Image pre-pull guidance for inference images.
- Benchmark scripts and prompt set.
- Performance report covering startup time, memory, latency, throughput, and stability.
- Issue list for gaps found during validation.
- PRs to KubeEdge or related example repositories when fixes are needed.
- Blog or documentation draft for `kubeedge/website`.

## Milestones

### Milestone 1: Environment and Baseline

- Set up KubeEdge cluster with at least one edge node.
- Label edge nodes by runtime capability.
- Deploy llama.cpp with a lightweight GGUF model.
- Confirm `/v1/chat/completions` works from a benchmark client.

### Milestone 2: Model Packaging and Lifecycle

- Validate model cache options.
- Add readiness and resource settings.
- Validate restart recovery.
- Validate image pre-pull workflow.

### Milestone 3: vLLM Accelerator Profile

- Prepare GPU-capable edge node if available.
- Deploy vLLM with `Qwen/Qwen3-0.6B`.
- Validate OpenAI-compatible inference.
- Compare latency, throughput, memory, and operational complexity against llama.cpp.

### Milestone 4: Service Exposure and Edge Autonomy

- Validate local edge access.
- Validate cluster service access.
- Validate optional EdgeMesh or cloud-to-edge access path.
- Test temporary cloud-edge disconnection while inference pod continues serving locally.

### Milestone 5: Documentation and Upstream Contributions

- Write final reference guide.
- Publish benchmark results.
- Open PRs for fixes or examples.
- Prepare a blog post for KubeEdge website.

## Acceptance Criteria

- At least one lightweight model runs successfully on a KubeEdge edge node.
- llama.cpp profile is validated on constrained or CPU-first hardware.
- vLLM profile is validated on GPU-capable edge hardware, if such hardware is available.
- Both profiles expose an OpenAI-compatible chat API.
- Benchmark results include startup, memory, latency, throughput, and stability.
- The proposal documents deployment, scheduling, service exposure, lifecycle, and troubleshooting.
- Any KubeEdge issues discovered during validation are captured with reproducible details.

## Open Questions

- Which exact edge hardware profiles will be available for validation?
- Should the published examples live in `kubeedge/examples`, `kubeedge/website`, or a separate demo repository?
- Should a future KubeEdge proposal introduce a first-class AI workload CRD after validation?
- Should EdgeMesh be treated as a required service exposure path or an optional advanced path?

## References

- KubeEdge README and architecture: https://github.com/kubeedge/kubeedge
- KubeEdge ImagePrePull proposal: `docs/proposals/sig-node/image-prepull.md`
- KubeEdge EdgeApplication API: `staging/src/github.com/kubeedge/api/apis/apps/v1alpha1/edgeapplication_types.go`
- KubeEdge EdgeMesh design: `docs/proposals/sig-networking/edgemesh-design.md`
- KubeEdge performance test proposal: `docs/proposals/sig-testing/perf.md`
- llama.cpp server documentation: https://www.mintlify.com/ggml-org/llama.cpp/inference/server
- Hugging Face GGUF with llama.cpp documentation: https://huggingface.co/docs/hub/main/gguf-llamacpp
- Qwen3-0.6B-GGUF model: https://huggingface.co/Qwen/Qwen3-0.6B-GGUF
- Qwen3 technical report: https://arxiv.org/abs/2505.09388
- vLLM Docker deployment documentation: https://docs.vllm.ai/en/latest/deployment/docker/
- vLLM quantization documentation: https://docs.vllm.ai/en/latest/features/quantization/
- vLLM project site: https://vllm.ai/
