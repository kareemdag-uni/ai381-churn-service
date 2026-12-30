# COST.md: what Lab 5 would cost on Azure

> Sample template. Fill in your own region, prices and assumptions.

Deployment: ___ replicas of churn-api (___ CPU / ___ memory requested each), Gateway, Prometheus + Grafana.
Region: ___, pricing plan: ___, hours per month: ___. Prices taken from ___ on ___.

## Option A: AKS (always on)

| Item | Choice | Unit price | Per month |
|---|---|---|---:|
| AKS control plane | | | |
| Worker nodes | | | |
| Node OS disks | | | |
| Load balancer | | | |
| Public IP | | | |
| Monitoring | | | |
| **Total** | | | **___** |

## Option B: Azure Container Apps (consumption plan, scale to zero)

| Item | Assumption | Per month |
|---|---|---:|
| vCPU-seconds | | |
| GiB-seconds | | |
| Requests | | |
| Log Analytics | | |
| **Total** | | **___** |

## When each one wins

- Container Apps wins when: ___
- AKS wins when: ___
- Trade-off (for example cold start against idle cost): ___
