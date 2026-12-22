# k8s-gitops-apps

[![Kubernetes](https://img.shields.io/badge/Kubernetes-cyan?logo=kubernetes)](https://kubernetes.io)
[![ArgoCD](https://img.shields.io/badge/argo-white?logo=argo)](https://argoproj.github.io/)
[![Cilium](https://img.shields.io/badge/cilium-white?logo=cilium)](https://cilium.io)
[![MetalLB](https://img.shields.io/badge/metallb-green?logo=metallb)](https://metallb.io)
[![RHEL 9](https://img.shields.io/badge/redhat-red?logo=redhat)](https://redhat.com)
Declarative Kubernetes GitOps repository managed by **ArgoCD** on a Sovereign RHEL 9 Kubernetes (`kubeadm`) cluster.

## Repository Structure

```text
k8s-gitops-apps/
├── infrastructure/
│   ├── metallb/        # MetalLB v0.16.2 L2 LoadBalancer & VLAN 10/99 IP Pools
│   └── storage/        # Rancher Local Path Provisioner v0.0.39 (Default StorageClass on dedicated XFS disk)
└── apps/               # Business & Platform Workloads (Monitoring, Portfolio, AWX)
```

## Core Architecture

* **GitOps Engine:** ArgoCD (Pull-based continuous delivery)
* **Networking & Ingress:** Cilium eBPF + MetalLB L2 (`VLAN 10 Prod` & `VLAN 99 Mgmt`)
* **Persistent Storage:** Dedicated 30 GB XFS volumes on Worker nodes (`/opt/local-path-provisioner`, SELinux `Enforcing`)
