# Decisions

One entry per decision: what was chosen and why. Newest at the bottom.

## 2026-12-01: install with kubeadm, by hand

Three nodes, one control plane and two workers. Installing by hand, node by
node, is the point: a managed cluster or an installer hides the parts I want to
understand.

## 2026-12-01: containerd with the systemd cgroup driver

On a systemd host, systemd already manages the cgroup tree. If the runtime
writes cgroups on its own, there are two managers on the same tree and the node
becomes unstable under memory pressure.

## 2026-12-02: a name for the API endpoint

The cluster was created with `--control-plane-endpoint` set to a name, not to
the address of the first node. kubeadm cannot turn a cluster into a highly
available one later if it was created without it.

## 2026-12-02: Cilium as the pod network

Chosen for its eBPF datapath, network policies, and BGP support. Installed with
`ipam.mode=kubernetes`, so every node takes its pod range from the one
Kubernetes assigns (`10.244.0.0/16`). The default Cilium pool is `10.0.0.0/8`,
which overlaps with networks already in use.

## 2026-12-02: kube-proxy stays, for now

Cilium can replace kube-proxy, but I wanted to see the standard component
first. Replacing it is a later step.

## 2026-12-02: etcd restore with a revision bump

Restored with `--bump-revision` and `--mark-compacted`, as etcd recommends for
Kubernetes: revisions never go backwards, so every component reloads its state
instead of trusting its cache.
