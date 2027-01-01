# COST.md: what Lab 5 would cost on Azure

Deployment: 2 replicas of churn-api (100m CPU / 256Mi memory each), Gateway, Prometheus + Grafana.
Region: West Europe, Pay as you go, 730 hours per month. Azure Pricing Calculator, 1/1/2027.

## Option A: AKS (always on)

| Item | Choice | Per month |
|---|---|---:|
| AKS control plane | Free (no SLA) | $0.00 |
| Worker nodes | 2 x B2ls v2 | $70.08 |
| Node OS disks | 2 x E4 32 GB Standard SSD | $4.80 |
| Load balancer | Standard, 1 rule, 5 GB | $18.28 |
| Public IP | 1 static | $3.65 |
| Monitoring | about 5 GB logs | $0.30 |
| **Total** | | **$97.11** |

## Option B: Azure Container Apps (scale to zero)

| Item | Assumption (0.25 vCPU, 1 GiB, 100 ms, 20 concurrent) | Per month |
|---|---|---:|
| vCPU-seconds | about 1,250 (free: 180,000) | $0.00 |
| GiB-seconds | about 5,000 (free: 360,000) | $0.00 |
| Requests | 1 million (free: 2 million) | $0.00 |
| Log Analytics | within the first 5 GB | $0.00 |
| **Total** | | **$0.00** |

## When each one wins

- Container Apps wins when: TODO
- AKS wins when: TODO
- Trade-off: TODO

# Lab 6: serving your own LLM

Measured with `python -m llm.benchmark` on GitHub Codespaces (my laptop has only 3.8 GB RAM).
Hardware: AMD EPYC 7763, 4 vCPUs (2 cores, 2 threads each), no GPU. Cloud-size run: 2 vCPU, 4 GiB (Option B).

| Where | Concurrency | TTFT median (s) | TTFT worst (s) | Tokens/s | $ per 1M tokens |
|---|---:|---:|---:|---:|---:|
| Codespace, qwen2.5:3b, CPU | 1 | 0.08 | 0.09 | 12.8 | n/a |
| Codespace, qwen2.5:3b, CPU | 4 | 13.54 | 13.66 | 14.9 | n/a |
| Cloud size, qwen2.5:3b, CPU | 1 | 0.08 | 0.10 | 13.0 | 4.63 |
| Cloud size, qwen2.5:3b, CPU | 4 | 13.49 | 13.60 | 15.0 | 4.00 |

Cost per 1M tokens = price per hour / (tokens per second x 3600) x 1,000,000. Price per hour used: $0.216 (Azure Container Apps, 2 vCPU + 4 GiB, price given in the lab sheet).

- **Effect of concurrency:** at 4 requests, total tokens/s rises only a little, but TTFT jumps to about 13.5 s because requests wait in a queue.
- **Similar speed in both runs:** probably because the Codespace has only 2 physical cores, so the 2 vCPU limit removed little.
- **Cold start:** 5.7 s until the API answered, with the image already downloaded. The model loads on the first request, and a real cloud cold start would also include pulling the image.
- **When a hosted API is cheaper:** when traffic is low (an always-running server is paid for while idle), or when its price per 1M tokens is below about $4.
