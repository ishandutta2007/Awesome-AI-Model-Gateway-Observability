# Awesome-AI-Model-Gateway-Observability

# Awesome AI Model Gateway & Observability [![Awesome](https://awesome.re)](https://awesome.re)

Top AI Model Gateway Observability (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source AI model gateways & observability software, unified LLM proxies & routers with real-time telemetry, OpenTelemetry-native LLM tracing & FinOps cost-tracking platforms, cloud-native API gateways with AI observability plugins, semantic caching & rate-limiting engines, and commercial SaaS AI gateway & observability platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Unified LLM Proxies & Gateways with Built-In Observability](#unified-llm-proxies--gateways-with-built-in-observability)
  - [OpenTelemetry-Native LLM Tracing, Analytics & FinOps Observability](#opentelemetry-native-llm-tracing-analytics--finops-observability)
  - [Cloud-Native & Envoy-Based AI API Gateways](#cloud-native--envoy-based-ai-api-gateways)
  - [Intelligent Model Routers, Load Balancers & Semantic Caching](#intelligent-model-routers-load-balancers--semantic-caching)
  - [Self-Hosted Inference Telemetry & GPU Monitoring](#self-hosted-inference-telemetry--gpu-monitoring)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Unified LLM Proxies & Gateways with Built-In Observability

* [LiteLLM Proxy](https://litellm.ai) - Leading open-source AI gateway and proxy server providing a unified OpenAI-compatible API across 100+ LLMs with spend tracking, virtual keys, latency logs, and OpenTelemetry exports. ([Source Code](https://github.com))
* [Helicone](https://helicone.ai) - Open-source LLM observability gateway logging requests, latency, token spend, user rate limits, caching, and custom metadata via a single proxy URL change. ([Source Code](https://github.com))
* [Portkey AI Gateway](https://portkey.ai) - Blazing-fast open-source AI gateway written in TypeScript supporting 250+ models, automatic retries, fallbacks, semantic caching, and real-time request tracing. ([Source Code](https://github.com))
* [TensorZero](https://tensorzero.com) - Open-source industrial-grade LLM gateway, observability, and optimization engine written in Rust with ClickHouse telemetry storage and feedback loops. ([Source Code](https://github.com))
* [Bifrost (Maxim AI)](https://github.com) - Ultra-low-latency open-source AI gateway written in Go featuring drop-in OpenAI/Anthropic compatibility, OpenTelemetry metrics, and semantic caching.
* [One API](https://github.com) - Open-source LLM API management and distribution gateway unifying multiple providers with detailed token usage logs, quota dashboards, and channel health checks.
* [New API](https://github.com) - Feature-rich open-source AI model gateway and observability portal supporting real-time TPM/RPM monitoring, cost analytics, and multi-channel load balancing.

### OpenTelemetry-Native LLM Tracing, Analytics & FinOps Observability

* [Langfuse](https://langfuse.com) - Open-source LLM engineering and observability platform integrating seamlessly with LiteLLM, OpenAI, and LangChain for nested trace inspection, token cost analytics, and evals. ([Source Code](https://github.com))
* [Arize Phoenix](https://arize.com) - Open-source AI observability and evaluation platform built on OpenTelemetry for tracing LLM gateway calls, spans, latency bottlenecks, and drift. ([Source Code](https://github.com))
* [OpenLIT](https://openlit.io) - OpenTelemetry-native AI observability and FinOps platform capturing LLM gateway traces, token costs, GPU utilization metrics, and guardrail violations. ([Source Code](https://github.com))
* [Traceloop OpenLLMetry](https://traceloop.com) - Set of open-source OpenTelemetry extensions providing instant end-to-end tracing across LLM providers, gateways, vector databases, and agent frameworks. ([Source Code](https://github.com))
* [Comet Opik](https://comet.com) - Open-source LLM tracing and evaluation platform enabling nested span visualization, cost tracking, and production monitoring. ([Source Code](https://github.com))
* [Lunary](https://lunary.ai) - Open-source observability, prompt management, and analytics toolkit for tracking production LLM costs, latency, and user feedback. ([Source Code](https://github.com))

### Cloud-Native & Envoy-Based AI API Gateways

* [Envoy AI Gateway](https://envoyproxy.io) - Official open-source AI gateway built on Envoy Proxy providing token-based rate limiting, Prometheus/OTel metrics, and multi-provider routing. ([Source Code](https://github.com))
* [Kong Gateway (OSS) with AI Plugins](https://konghq.com) - Cloud-native API gateway featuring open-source AI Proxy, AI Prompt Guard, AI Rate Limiting, and Prometheus/OpenTelemetry logging plugins. ([Source Code](https://github.com))
* [Apache APISIX](https://apache.org) - High-performance open-source API gateway built on NGINX and LuaJIT with native `ai-proxy`, token rate-limiting, and observability plugins. ([Source Code](https://github.com))
* [kgateway (formerly Gloo Gateway)](https://kgateway.dev) - CNCF open-source Kubernetes-native API and AI gateway supporting token telemetry, prompt enrichment, guardrail webhooks, and MCP routing. ([Source Code](https://github.com))
* [Higress (Alibaba)](https://higress.cn) - Cloud-native open-source API gateway powered by Istio and Envoy offering AI proxy, token observability, and multi-model fallback capabilities. ([Source Code](https://github.com))

### Intelligent Model Routers, Load Balancers & Semantic Caching

* [RouteLLM (LMSYS)](https://github.com) - Open-source framework for serving and evaluating ML-driven LLM routers that dynamically balance cost and quality across models.
* [Arch Gateway (Katanemo)](https://github.com) - Intelligent open-source prompt and edge gateway built on Envoy for intent-based routing, resilience, and observability across agentic workloads.
* [GPTCache (Zilliz)](https://github.com) - Open-source semantic cache library for storing and retrieving LLM responses based on vector similarity to reduce gateway latency and API spend.

### Self-Hosted Inference Telemetry & GPU Monitoring

* [vLLM Production Stack / AIBrix](https://github.com) - Cloud-native open-source control plane for vLLM offering KV-cache-aware routing, Prometheus metrics, and distributed inference load balancing.
* [NVIDIA DCGM Exporter](https://github.com) - Official open-source Prometheus exporter for monitoring GPU health, memory, power, and inference utilization behind self-hosted AI gateways.
* [Grafana + Prometheus LLM Dashboards](https://grafana.com) - Open-source observability stack widely paired with LiteLLM, vLLM, and OpenLLMetry to visualize TTFT (Time to First Token), TPOT, and token spend. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Cloudflare AI Gateway](https://cloudflare.com) - Global edge AI proxy providing real-time analytics, caching, rate limiting, request logging, dynamic model routing, and DLP guardrails across AI providers.
* [Portkey Cloud](https://portkey.ai) - Managed enterprise AI gateway and observability platform offering SOC2/HIPAA compliance, deep request traces, virtual keys, semantic caching, and automated fallbacks.
* [Helicone Cloud](https://helicone.ai) - Hosted AI gateway and LLM observability suite delivering real-time cost tracking, user analytics, semantic caching, rate limiting, and request replay.
* [Databricks Mosaic AI Gateway](https://databricks.com) - Enterprise governance and observability service inside Databricks providing centralized credential management, rate limiting, usage tracking, and payload logging.
* [Kong Konnect AI Gateway](https://konghq.com) - Enterprise SaaS API and AI governance platform offering multi-LLM routing, token usage analytics, rate limiting, and centralized telemetry.
* [OpenRouter](https://openrouter.ai) - Unified cloud model router and marketplace giving developers access to hundreds of commercial and open-weights LLMs through a single API with spend and latency tracking.
* [Martian](https://withmartian.com) - Intelligent cloud model router dynamically selecting the optimal LLM for every prompt in real time based on cost, latency, and quality benchmarks.
* [Unify](https://unify.ai) - Managed LLM routing and live benchmarking platform that automatically directs requests to the best model and provider for your quality, cost, and speed targets.
* [Keywords AI](https://keywordsai.co) - Unified LLM gateway and observability platform enabling teams to route across 250+ models, inspect traces, track token spend, and run production evals.
* [LangSmith](https://langchain.com) - Unified DevOps and observability platform for LLM applications featuring trace debugging, latency/cost dashboards, prompt management, and online evaluations.
* [Datadog LLM Observability](https://datadoghq.com) - Enterprise cloud monitoring solution providing end-to-end tracing, token cost attribution, drift detection, and performance insights across AI gateways and models.
* [New Relic AI Monitoring (AIM)](https://newrelic.com) - Full-stack APM and AI observability suite offering visibility into LLM response quality, token consumption, latency, and model performance.
