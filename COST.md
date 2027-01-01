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
