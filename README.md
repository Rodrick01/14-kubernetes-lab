# 14-kubernetes-lab

A Kubernetes cluster built by hand on my own virtual machines, to learn how it
works from the ground up.

I install and operate it myself, command by command. Every manifest in this
repository is written by hand.

## Status

Work in progress. What exists today:

- 3 nodes: 1 control plane and 2 workers, on Ubuntu 26.04
- Kubernetes 1.36, installed with kubeadm
- containerd 2.2 with the systemd cgroup driver
- Cilium 1.20 as the pod network, installed with Helm
- etcd backup and restore, tested
- A first application (`apps/web`): Deployment, ConfigMap, Service and a
  readiness probe

## Layout

```
apps/<app>/   one folder per application, one file per object
cluster/      objects that belong to the whole cluster
```

## Roadmap

- [x] 0. Cluster by hand: kubeadm, containerd, Cilium, etcd backup and restore
- [ ] 1. Fundamentals: probes, namespaces, Secrets, volumes, RBAC, Jobs
- [ ] 2. Networking: Cilium without kube-proxy, Ingress and Gateway API,
      network policies, BGP against an FRR router
- [ ] 3. Platform: GitOps with Argo CD, HA control plane, version upgrade,
      storage
- [ ] 4. The same application on Nomad and on Kubernetes, with a written
      comparison
- [ ] 5. Go: a tool built with client-go, then an operator
- [ ] 6. Cloud: a short-lived EKS cluster created with Terraform
- [ ] 7. Everything reproducible from scratch

Each step ends with a test I have to pass on my own before moving on.

## Rules

- No secrets in this repository.
- Every decision is written down with its reason in [DECISIONS.md](DECISIONS.md).
