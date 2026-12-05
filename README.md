# Amazon EKS best practices

A plain-words summary of the [AWS Amazon EKS Best Practices Guide](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html), one page per chapter. Each page of the guide becomes one branch of a tree that you open line by line, and every branch links back to the AWS page it came from.

**Read it as a website:** https://mortezakiadi.github.io/EKS-Best-Practice/

**More of my work:** [About me](https://mortezakiadi.github.io/aboutme/)

## Chapters

| Chapter | Guide pages | What it covers |
|---|---|---|
| [Security](security/index.html) | 16 | Pod security first, then IAM, tenants, logs, networks, data, runtime, infrastructure, compliance, incidents, images, accounts, access and SCPs |
| [Cluster autoscaling](cluster-autoscaling/index.html) | 4 | How nodes are added and removed: EKS Auto Mode, Karpenter and Cluster Autoscaler |
| [Reliability](reliability/index.html) | 4 | Reliable applications, the control plane and the data plane |
| [Networking](networking/index.html) | 12 | VPC and subnets, the VPC CNI, IP exhaustion, IPv6, custom networking, prefix mode, security groups per pod, load balancing, monitoring and nftables |
| [Scalability](scalability/index.html) | 10 | Scaling the control plane, data plane, cluster services and workloads, scaling theory, control plane monitoring, node efficiency, upstream SLOs and known limits |
| [Cluster upgrades](cluster-upgrades/index.html) | 2 | Upgrading a cluster and rolling a version back |
| [Cost optimization](cost-optimization/index.html) | 7 | The cost framework, knowing what you spend, and compute, network, storage and observability cost |
| [Windows](windows/index.html) | 15 | Windows AMIs, gMSA, node hardening, image scanning, licensing, logging, monitoring, networking, memory, patching, scheduling, pod security, storage and image hardening |
| [Hybrid nodes](hybrid/index.html) | 6 | Hybrid nodes through network disconnections: staying stable, pod failover, application traffic and host credentials |
| [AI and ML](aiml/index.html) | 8 | Compute and autoscaling, CPU inference, networking, security, storage, observability and performance for AI and ML |

## How it is built

Plain HTML with no build step. `assets/site.css` and `assets/road.js` are copies from my about-me site, so this site stands alone. To read it locally, run `python3 -m http.server` in this folder and open http://localhost:8000/.
