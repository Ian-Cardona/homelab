# 1. Use kubeadm over k3s

Date: 2026-09-14

## Status

Accepted

## Context

I'm building a Kubernetes homelab on a ThinkCentre M710q (2C/4T, 8 GB RAM),
with a second node planned. It's also my CKA prep, so learning the setup
matters more than getting it running fast.

## Decision

I will use kubeadm.

## Consequences

- I install and configure the container runtime and CNI myself.
- Upgrades are manual on each node.
- It uses more memory than k3s, on nodes with only 8 GB.
