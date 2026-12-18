# Awesome AI Model Gateway & Observability 🛰️

![Animated banner: Awesome AI Model Gateway & Observability — AI gateways, LLM proxies, OpenTelemetry tracing and FinOps](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-AI-Model-Gateway-Observability/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-AI-Model-Gateway-Observability?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-AI-Model-Gateway-Observability/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-AI-Model-Gateway-Observability/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-AI-Model-Gateway-Observability?style=flat-square" alt="GitHub_Stars" /></a>
</p>
<p align="right">
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**The curated list of AI gateways, LLM proxies, model routers and OpenTelemetry-native LLM observability platforms — open-source and commercial, with real pricing and free-tier limits.**

If you are searching for an **AI gateway**, an **LLM proxy**, a **unified LLM API**, **LLM observability**, **LLM tracing with OpenTelemetry**, **LLM cost tracking / FinOps**, **semantic caching**, **token rate limiting**, or a **model router** that balances cost, latency and quality across OpenAI, Anthropic, Gemini, Bedrock, Azure and self-hosted models, this list is for you.

Every project below is maintained, production-used and ranked by GitHub_Stars. The commercial section is a side-by-side comparison of entry-tier prices, free-forever quotas and company size, so you can shortlist an AI gateway or LLM observability vendor in minutes instead of reading twelve pricing pages.

## 🎯 What you will find in this list

- 🚪 **AI gateways and LLM proxies** — OpenAI-compatible endpoints with retries, fallbacks, virtual keys, budgets and built-in telemetry.
- 📈 **OpenTelemetry-native LLM tracing** — span-level traces, prompt/response logging and evaluation for LLM and agent workloads.
- 💸 **LLM FinOps and cost observability** — token spend attribution, per-user and per-key cost dashboards, budget alerts.
- 🧠 **Model routers, load balancers and semantic caches** — route each prompt to the cheapest model that still meets your quality bar.
- ☁️ **Cloud-native and Envoy-based AI API gateways** — token-aware rate limiting for Kong, APISIX, Higress, kgateway and Envoy.
- 🖥️ **Self-hosted inference telemetry** — vLLM and GPU monitoring with Prometheus, Grafana and DCGM.
- 🏢 **SaaS AI gateway and observability platforms** — pricing, free tiers and vendor size in one table.

## 👥 Who this list is for

Platform engineers and SREs running LLM traffic in production, AI engineers choosing a gateway or tracing backend, and FinOps teams who need per-team token cost attribution. Whether you self-host LiteLLM, Langfuse or Envoy AI Gateway, or buy Datadog, Databricks or Cloudflare, the goal is the same: **observe every model call, control spend, and keep latency predictable**.

## 📚 Contents

- [Open-Source Software](#-open-source-software)
  - [Unified LLM Proxies & Gateways with Built-In Observability](#-unified-llm-proxies--gateways-with-built-in-observability)
  - [OpenTelemetry-Native LLM Tracing, Analytics & FinOps Observability](#-opentelemetry-native-llm-tracing-analytics--finops-observability)
  - [Cloud-Native & Envoy-Based AI API Gateways](#-cloud-native--envoy-based-ai-api-gateways)
  - [Intelligent Model Routers, Load Balancers & Semantic Caching](#-intelligent-model-routers-load-balancers--semantic-caching)
  - [Self-Hosted Inference Telemetry & GPU Monitoring](#-self-hosted-inference-telemetry--gpu-monitoring)
- [Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [Contributing](#-contributing)
- [Support](#-support)
- [License](#-license)
- [Star History](#star-history)

---

## 🧩 Open-Source Software

Each category is sorted by GitHub Stars_Count (descending, December 2026); the Stars_Badge links to that repository's stargazers page.

### 🔀 Unified LLM Proxies & Gateways with Built-In Observability

* **[LiteLLM Proxy](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers) - Leading open-source AI gateway and proxy server providing a unified OpenAI-compatible API across 100+ LLMs with spend tracking, virtual keys, latency logs, and OpenTelemetry exports.
* **[New API](https://github.com/Calcium-Ion/new-api)** [![GitHub_Stars](https://img.shields.io/github/stars/Calcium-Ion/new-api?style=social&color=white)](https://github.com/Calcium-Ion/new-api/stargazers) - Feature-rich open-source AI model gateway and observability portal supporting real-time TPM/RPM monitoring, cost analytics, and multi-channel load balancing.
* **[One API](https://github.com/songquanpeng/one-api)** [![GitHub_Stars](https://img.shields.io/github/stars/songquanpeng/one-api?style=social&color=white)](https://github.com/songquanpeng/one-api/stargazers) - Open-source LLM API management and distribution gateway unifying multiple providers with detailed token usage logs, quota dashboards, and channel health checks.
* **[Portkey AI Gateway](https://github.com/Portkey-AI/gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers) - Blazing-fast open-source AI gateway written in TypeScript supporting 250+ models, automatic retries, fallbacks, semantic caching, and real-time request tracing.
* **[TensorZero](https://github.com/tensorzero/tensorzero)** [![GitHub_Stars](https://img.shields.io/github/stars/tensorzero/tensorzero?style=social&color=white)](https://github.com/tensorzero/tensorzero/stargazers) - Open-source industrial-grade LLM gateway, observability, and optimization engine written in Rust with ClickHouse telemetry storage and feedback loops.
* **[Bifrost (Maxim AI)](https://github.com/maximhq/bifrost)** [![GitHub_Stars](https://img.shields.io/github/stars/maximhq/bifrost?style=social&color=white)](https://github.com/maximhq/bifrost/stargazers) - Ultra-low-latency open-source AI gateway written in Go featuring drop-in OpenAI/Anthropic compatibility, OpenTelemetry metrics, and semantic caching.
* **[Helicone](https://github.com/Helicone/helicone)** [![GitHub_Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers) - Open-source LLM observability gateway logging requests, latency, token spend, user rate limits, caching, and custom metadata via a single proxy URL change.
* **[ai-panel](https://github.com/ai-dashboad/ai-panel)** [![GitHub_Stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers) - MIT-licensed, self-hosted AI API gateway and token relay written in Go (Kratos) and React. Provides OpenAI and Anthropic compatibility with cross-protocol conversion, multi-upstream key pools with automatic failover, RPM/TPM rate limits, and prepaid usage billing. Deployable with Docker.

### 📈 OpenTelemetry-Native LLM Tracing, Analytics & FinOps Observability

* **[Langfuse](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers) - Open-source LLM engineering and observability platform integrating seamlessly with LiteLLM, OpenAI, and LangChain for nested trace inspection, token cost analytics, and evals.
* **[MLflow](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers) - Open-source AI platform with native GenAI tracing (OpenTelemetry-compatible spans), evaluation harnesses, prompt versioning, and a model gateway for 100+ providers.
* **[Comet Opik](https://github.com/comet-ml/opik)** [![GitHub_Stars](https://img.shields.io/github/stars/comet-ml/opik?style=social&color=white)](https://github.com/comet-ml/opik/stargazers) - Open-source LLM tracing and evaluation platform enabling nested span visualization, cost tracking, and production monitoring.
* **[Arize Phoenix](https://github.com/Arize-ai/phoenix)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers) - Open-source AI observability and evaluation platform built on OpenTelemetry for tracing LLM gateway calls, spans, latency bottlenecks, and drift.
* **[Traceloop OpenLLMetry](https://github.com/traceloop/openllmetry)** [![GitHub_Stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers) - Set of open-source OpenTelemetry extensions providing instant end-to-end tracing across LLM providers, gateways, vector databases, and agent frameworks.
* **[AgentOps](https://github.com/AgentOps-AI/agentops)** [![GitHub_Stars](https://img.shields.io/github/stars/AgentOps-AI/agentops?style=social&color=white)](https://github.com/AgentOps-AI/agentops/stargazers) - Open-source agent observability with session replay, cost and latency analytics, tool-call tracing, and evals for production AI agents.
* **[Laminar](https://github.com/lmnr-ai/lmnr)** [![GitHub_Stars](https://img.shields.io/github/stars/lmnr-ai/lmnr?style=social&color=white)](https://github.com/lmnr-ai/lmnr/stargazers) - Open-source observability platform for AI agents (Rust + Postgres) with high-throughput tracing, SQL dashboards, and built-in evaluations.
* **[OpenLIT](https://github.com/openlit/openlit)** [![GitHub_Stars](https://img.shields.io/github/stars/openlit/openlit?style=social&color=white)](https://github.com/openlit/openlit/stargazers) - OpenTelemetry-native AI observability and FinOps platform capturing LLM gateway traces, token costs, GPU utilization metrics, and guardrail violations.
* **[OpenInference](https://github.com/Arize-ai/openinference)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/openinference?style=social&color=white)](https://github.com/Arize-ai/openinference/stargazers) - Open-source OpenTelemetry instrumentation spec and SDKs for LLM applications, the convention behind Phoenix and many tracing backends.
* **[Langtrace](https://github.com/Scale3-Labs/langtrace)** [![GitHub_Stars](https://img.shields.io/github/stars/Scale3-Labs/langtrace?style=social&color=white)](https://github.com/Scale3-Labs/langtrace/stargazers) - OpenTelemetry-based open-source tracing and evaluation SDK for LLM apps, agents, and gateways with self-hostable dashboards.

### ☁️ Cloud-Native & Envoy-Based AI API Gateways

* **[Kong Gateway (OSS) with AI Plugins](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) - Cloud-native API gateway featuring open-source AI Proxy, AI Prompt Guard, AI Rate Limiting, and Prometheus/OpenTelemetry logging plugins.
* **[Apache APISIX](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers) - High-performance open-source API gateway built on NGINX and LuaJIT with native `ai-proxy`, token rate-limiting, and observability plugins.
* **[Higress (Alibaba)](https://github.com/alibaba/higress)** [![GitHub_Stars](https://img.shields.io/github/stars/alibaba/higress?style=social&color=white)](https://github.com/alibaba/higress/stargazers) - Cloud-native open-source API gateway powered by Istio and Envoy offering AI proxy, token observability, and multi-model fallback capabilities.
* **[kgateway (formerly Gloo Gateway)](https://github.com/kgateway-dev/kgateway)** [![GitHub_Stars](https://img.shields.io/github/stars/kgateway-dev/kgateway?style=social&color=white)](https://github.com/kgateway-dev/kgateway/stargazers) - CNCF open-source Kubernetes-native API and AI gateway supporting token telemetry, prompt enrichment, guardrail webhooks, and MCP routing.
* **[Envoy AI Gateway](https://github.com/envoyproxy/ai-gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=social&color=white)](https://github.com/envoyproxy/ai-gateway/stargazers) - Official open-source AI gateway built on Envoy Proxy providing token-based rate limiting, Prometheus/OTel metrics, and multi-provider routing.

### 🧠 Intelligent Model Routers, Load Balancers & Semantic Caching

* **[GPTCache (Zilliz)](https://github.com/zilliztech/GPTCache)** [![GitHub_Stars](https://img.shields.io/github/stars/zilliztech/GPTCache?style=social&color=white)](https://github.com/zilliztech/GPTCache/stargazers) - Open-source semantic cache library for storing and retrieving LLM responses based on vector similarity to reduce gateway latency and API spend.
* **[Arch Gateway (Katanemo)](https://github.com/katanemo/archgw)** [![GitHub_Stars](https://img.shields.io/github/stars/katanemo/archgw?style=social&color=white)](https://github.com/katanemo/archgw/stargazers) - Intelligent open-source prompt and edge gateway built on Envoy for intent-based routing, resilience, and observability across agentic workloads.
* **[RouteLLM (LMSYS)](https://github.com/lm-sys/RouteLLM)** [![GitHub_Stars](https://img.shields.io/github/stars/lm-sys/RouteLLM?style=social&color=white)](https://github.com/lm-sys/RouteLLM/stargazers) - Open-source framework for serving and evaluating ML-driven LLM routers that dynamically balance cost and quality across models.

### 🖥️ Self-Hosted Inference Telemetry & GPU Monitoring

* **[Grafana + Prometheus LLM Dashboards](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) - Open-source observability stack widely paired with LiteLLM, vLLM, and OpenLLMetry to visualize TTFT (Time to First Token), TPOT, and token spend.
* **[vLLM Production Stack / AIBrix](https://github.com/vllm-project/production-stack)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/production-stack?style=social&color=white)](https://github.com/vllm-project/production-stack/stargazers) - Cloud-native open-source control plane for vLLM offering KV-cache-aware routing, Prometheus metrics, and distributed inference load balancing.
* **[NVIDIA DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/dcgm-exporter?style=social&color=white)](https://github.com/NVIDIA/dcgm-exporter/stargazers) - Official open-source Prometheus exporter for monitoring GPU health, memory, power, and inference utilization behind self-hosted AI gateways.


---



## 🧭 Sector Overview & Market Dynamics

**📏 Market size.** AI gateways and LLM observability sit on top of the inference layer, which third-party analysts size at roughly **$80–110B in 2026** (AI API + AI inference spend combined). The gateway/observability software slice is much smaller — commonly estimated at **$3–6B today** and growing around **30% a year** toward **$15–20B by 2030**, as token spend, multi-model routing and FinOps tooling move from experiments into production budgets.

**🕸️ Structure.** The market is **moderately fragmented and consolidating quickly**. On the supply side the model layer is winner-take-all-ish (a handful of frontier labs capture most spend), but the control layer is crowded: dozens of focused startups, open-source gateways with tens of thousands of GitHub_Stars, and every incumbent observability vendor (Datadog, New Relic, Databricks, Kong, Palo Alto Networks, Cloudflare) shipping its own gateway. No single vendor holds a dominant share, yet the last 18 months of M&A — Palo Alto buying Portkey, Stripe buying OpenRouter, Datadog and New Relic bundling AI tracing into existing APM contracts — point to a **platform land-grab** rather than a pure winner-take-all outcome. Differentiation is shifting from "can you proxy a model" to governance, guardrails, cost attribution and compliance, which favours vendors with distribution.

## 🏢 SaaS / Hosted Platforms

Prices are list prices in USD from each vendor's own pricing page (checked December 2026) and cover only the gateway/observability layer — model tokens, cloud egress and any underlying platform usage are billed separately. Rows are sorted **by company size, largest first**: disclosed annual revenue where available, otherwise valuation or acquisition price, otherwise total capital raised.

| 🔌 Platform | 📊 Company size (revenue / valuation) | 🛠️ What it does | 💵 Pricing (entry paid tier) | 🆓 Free tier / free trial |
| --- | --- | --- | --- | --- |
| [Databricks Mosaic AI Gateway](https://www.databricks.com/product/ai-gateway) (Unity AI Gateway) | **$190B** valuation; **$7B+** revenue run-rate (Aug 2026) | Enterprise model governance, rate limits, fallbacks and payload logging inside Databricks. | No gateway subscription — billed in **DBUs per second**; AI/ML pay-as-you-go from **≈$0.07/DBU**, payload logging and usage tracking metered on top. | **Free Edition** (no card) plus a **14-day trial with credits**; query permissions, rate limits, fallbacks and traffic splitting are free of charge. |
| [Datadog LLM Observability](https://www.datadoghq.com/product/llm-observability/) (Agent Observability) | **~$59B** market cap; **$4.28B** LTM revenue (Sep 2026) | End-to-end LLM/agent tracing, cost attribution and quality monitoring. | **$160/month** billed annually (100,000 LLM spans, 15-day retention), then **$3.50 per extra 10,000 spans** ($200/month month-to-month, $240 on-demand); 30/60/90-day retention $6.50/$8/$9 per 10K spans. | **Free forever** tier: **40,000 LLM spans/month**, 15-day trace retention, unlimited context and evals, 1 seat, no credit card. |
| [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) | **~$3.1B** annualized revenue (Q3 2026); NYSE: NET | Edge AI proxy with analytics, caching, rate limiting, logging and DLP guardrails. | Core features $0 on every plan; Workers Paid **$5/month** (10M requests, 10M logs per gateway); Unified Billing adds a 5% fee on purchased credits. | **Free forever** on Workers Free: core gateway, 10 gateways, 100,000 stored logs total across all gateways. |
| [New Relic AI Monitoring](https://newrelic.com/platform/ai-monitoring) | **~$0.9B** ARR; private (TPG / Francisco Partners) | APM-grade AI observability for response quality, tokens, latency and cost. | **Pro $349 per full-platform user/month** (annual) plus **$0.40/GB** data ingest; Advanced Compute metered per CCU. | **Free forever**: **100 GB data ingest/month + 1 full platform user**, unlimited basic users, 500 synthetic checks, no credit card. |
| [OpenRouter](https://openrouter.ai) | **~$7.5B** acquisition by Stripe (Aug 2026); **~$160M** ARR | Unified router/marketplace for 700+ models with spend and latency tracking. | **No subscription** — inference at provider list price plus **5.5% fee on credit purchases** (8% Business, $0.80 minimum top-up fee); BYOK free up to $25,000/month of list-price usage. | **Free forever** plan: 25+ `:free` models from 4 providers, **20 requests/min and 50 requests/day**, raised to **1,000/day** after a one-time $10 credit purchase. |
| [Kong Konnect AI Gateway](https://konghq.com/products/kong-ai-gateway) | **$2B** valuation (Series E); **~$150M** ARR | Enterprise API + AI governance with token analytics and multi-LLM routing. | **Plus from $25/month** (serverless control plane) + **$200 per additional 1M requests**; hybrid AI control plane **$200/month**, Dedicated Cloud **$500/month**; **$100/month per AI model** beyond 5 models. | **No free forever tier** — **30-day free trial** of Konnect Plus (no card) with 1M requests/month included and no gateway limits during the trial. |
| [LangSmith](https://www.langchain.com/langsmith) | **$1.25B** valuation (Oct 2025); est. **$29–108M** ARR | Tracing, evals and prompt management for LLM and agent applications. | **$39/seat/month** Plus (10,000 base traces included, unlimited seats), then pay-as-you-go at **$1.00 per LSU** (≈$0.005 per extra trace); Enterprise quoted. | **Free forever** Developer: **1 seat, 5,000 base traces/month**, 14-day trace retention, unlimited evaluations on self-hosted graders, community support. |
| [Portkey Cloud](https://portkey.ai) (now Prisma AIRS AI Gateway) | **$117M** acquisition by Palo Alto Networks (May 2026) | Managed AI gateway with virtual keys, guardrails, semantic caching and traces. | **$49/month** Production tier (100,000 recorded logs), then **$9 per extra 100,000** up to 3M; Enterprise quoted (10M+ logs). | **Free forever** Developer tier: **10,000 recorded logs/month**, 3-day log retention, 1 guardrail config; requests beyond the cap still run but are not logged. |
| [Unify](https://unify.ai) | **~$59M** raised (Series B, May 2025) | Benchmark-driven router that sends each request to the best model/provider. | **Team $75/month** including **30,000 workspace credits** (about 100–300 credits per quick task, 2,000–5,000 per project); Enterprise quoted. | **Starter credits free on signup** (no credit card); they expire after the introductory period and no free-forever monthly quota is published. |
| [Martian](https://withmartian.com) | **~$32M** raised (PitchBook) | Learned model router picking the best LLM per prompt on cost, latency and quality. | No published platform fee; routed requests are billed at **pass-through model prices** listed in `/v1/models` (e.g. GPT-4.1 **$2/$8 per 1M** input/output tokens, Claude Sonnet 4.5 **$3/$15 per 1M**); Enterprise routers quoted. | **Free developer signup** with a limited allotment of routed requests before pay-as-you-go billing starts; no card required to start. |
| [Helicone Cloud](https://helicone.ai) | **~$5.5M** raised; acquired in 2026 | Hosted LLM observability plus gateway with cost tracking, caching and request replay. | **$79/month** Pro (unlimited seats, 1-month retention, HQL), **$799/month** Team (5 orgs, SOC 2 + HIPAA, 3-month retention); usage-based above 10K requests. | **Free forever** Hobby: **10,000 requests/month, 1 GB storage**, 1 seat, 7-day retention, 10 logs/min ingestion. Pro/Team include a **7-day free trial**. |
| [Respan](https://www.respan.ai) (formerly Keywords AI) | **~$5.5M** raised (seed, Mar 2026) | Gateway + observability with 250+ models, traces, spend tracking and evals. | **$199/month** Team plan (billed yearly), with Enterprise quoted. | **Free forever** plan: **100,000 logs, 1,000 scores, 5 datasets, 2 evaluators, 10 prompts**; no credit card required. |


## 🤝 Contributing

Found a project that belongs here, or a price that has gone stale? Contributions are welcome:

1. Open an issue describing the addition or correction, or
2. Fork the repo, add your entry in the matching section (keep each category sorted by stars), and open a pull request.

Please keep entries to a single line: **name → link → one-sentence description**, and cite the vendor's own pricing page for pricing changes.

## 💖 Support

Thank you for reading this far — this list only gets better because people like you star it, share it and send pull requests. 🙏

If it saved you a few hours of vendor research, here is how you can say thanks:

- ⭐ **Star** this repository so more engineers can find it.
- 🍴 **Fork** it and keep your own shortlist, or improve the list with a PR.
- 📣 **Share** it on X, LinkedIn, Reddit or with your team.
- ☕ **Buy me a coffee** — sponsorships keep the list curated and current.

<p align="center">
  <a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-%E2%98%95%20Sponsor-ffdd00?style=for-the-badge&logo=githubsponsors&logoColor=black" alt="Buy me a coffee — sponsor this project" /></a>
</p>

## 📄 License

Released under the [MIT License](LICENSE). Each listed project keeps its own license — check it before shipping.

## Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Model-Gateway-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Model-Gateway-Observability&type=date&legend=top-left)
