---
title: "Let AI Look, Not Touch: 17 Read-Only MCP Servers"
date: 2026-12-31T00:00:20-05:00
excerpt: "Seventeen open source MCP servers that give an AI assistant read-only access to a homelab, including where read-only stops protecting you and what I have not tested."
header:
  og_image: /assets/images/mcpservers-banner.png
  og_image_alt: "Robot looking through a magnifying glass at six systems behind read-only glass"
categories:
  - blog
tags:
  - MCP
  - AI
  - Kubernetes
  - Homelab
  - Python
  - Security
---

![Robot looking through a magnifying glass at six systems behind read-only glass](/assets/images/mcpservers-banner.png)

12/31/2026

An AI assistant is much more useful when it can see the system you are asking about. Without that, you spend your time pasting logs and command output into a chat window. But giving it your own `kubectl` access means trusting it never to run the wrong command.

I wanted something in between: let the assistant look at everything it needs and change nothing. The result is 17 small Model Context Protocol (MCP) servers, now [on GitHub](https://github.com/aultt/homelab-mcp-servers) under the MIT license. Together they have 138 tools, and every one of them only reads.

In my last post I listed the Kubernetes platform first. I am starting with the MCP servers instead, because you can try one on a laptop without building a cluster. For context, my lab is an eight-node k3s cluster managed through Git, plus the storage, virtual machines and network around it. The platform gets its own post later.

| If you want to ask about... | Start with |
|---|---|
| Pods, events and logs in a cluster | [k8s](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/k8s), [loki](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/loki) |
| Metrics and alerts | [prometheus](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/prometheus) |
| Deployments and pull requests | [argocd](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/argocd), [gitea](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/gitea) |
| Backups and databases | [velero](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/velero), [cnpg](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/cnpg) |
| Storage, virtual machines and network | [truenas](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/truenas), [proxmox](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/proxmox), [unifi](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/unifi) |
| Vulnerabilities and secrets management | [trivy](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/trivy), [vault](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/vault) |
| Workflows and model spend | [temporal](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/temporal), [litellm](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/litellm) |
| Cloud architecture patterns and Terraform docs | [aws](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/aws), [azure](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/azure), [gcp](https://github.com/aultt/homelab-mcp-servers/tree/main/servers/gcp) |

## How it works
Each server talks to one system and holds at most one credential. The assistant calls a tool, the server checks the arguments, reads from that one system, and returns trimmed JSON.

![An assistant calls MCP servers, and each server uses its own credential to read one system](/assets/images/mcpservers-architecture.png)

**Watch out for:** the servers do not check who is calling. Anyone who can reach the port can use the credential behind it. They listen on `127.0.0.1` by default. Do not expose one without something in front that signs callers in.

## Read-only should hold twice
The first layer is the code: no server has a tool that writes, and a test checks that. The second layer is the credential, which should not be able to write either. If the code has a bug, the credential still says no.

For Kubernetes that means a role with only `get` and `list`, and no access to Secrets. For Vault it is a policy that denies reading secret values, so the assistant can see that a path exists but not what is in it. Each README describes the smallest credential I know of for that system.

**Watch out for:** not every system gives you the second layer. A UniFi API key can do whatever its owner can, so there the code is the only thing keeping it read-only. And if you run the Kubernetes server on your workstation, it uses your own kubeconfig with all of your rights.

## Read-only does not mean harmless
Whatever a tool returns goes to your model provider. That includes logs, manifests and a map of your network. Known kinds of secrets are redacted, but that is pattern matching, not a guarantee, and pod logs from the Kubernetes server are not redacted at all.

**Watch out for:** text written to steer the model. A log line or an issue can contain instructions. If the assistant also has a tool that can write, someone else's text may end up using it, so leave out any write tool it does not need.

## What I learned
- **An empty answer misleads a model.** A selector that matched nothing looked like "there are no pods". The tool now says that an empty result does not prove that.
- **Errors need to look like errors.** A failed call returns an error, never an empty list that reads as "all is well".
- **Descriptions drift from the code.** One server still said it could start virtual machines long after I had removed those tools, and the model planned around them. A test now compares the two.
- **Reads have a cost too.** My TrueNAS server logged in for every call, and each login made a service on the NAS grow by about 0.13 MiB. It now logs in once and reuses the connection.

## What has been tested
Earlier private versions of all 17 run in my lab. For the public copies:

- The unit tests pass, and all 17 images build and list the right tools with no network.
- Eight have answered real calls: `k8s`, `trivy`, `velero`, `prometheus`, `loki`, `aws`, `azure` and `gcp`.
- The other nine have not run against a real system since I edited them for release.
- I have checked the syntax of the Docker Compose and Kubernetes examples, but not run them.

This is a proof of concept from a homelab, not a production baseline.

## Getting started
The AWS reference server needs no credential and no AWS account. You need Python 3.12:

```sh
git clone https://github.com/aultt/homelab-mcp-servers.git
cd homelab-mcp-servers
python3.12 -m venv .venv
.venv/bin/pip install --require-hashes -r servers/aws/requirements.lock
.venv/bin/python servers/aws/server.py
```

It listens on `http://127.0.0.1:8080/mcp`. Leave it running, and add it to your client from a second terminal. For Claude Code:

```sh
claude mcp add --transport http aws-reference http://127.0.0.1:8080/mcp
```

Then ask it which AWS architecture patterns it knows. When you are ready to connect a real system, read that server's README and create the read-only credential first.

## Conclusion
You do not have to choose between an assistant that knows nothing about your systems and one that can break them. Start with one server and one read-only credential, and see which questions it can answer.

If you find a problem or have an idea for improvement, please open an issue in the GitHub repo.

**Coming next:** the skills, which are the repeatable instructions that teach an agent how to do a job the same way every time, and the guard that keeps it from merging its own work.

Thanks for reading and happy automating.
