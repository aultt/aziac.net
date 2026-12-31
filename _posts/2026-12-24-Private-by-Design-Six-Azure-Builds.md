---
title: "Private by Design: Six Azure Builds You Can Automate Today"
date: 2026-12-24T00:00:20-05:00
excerpt: "Six open source Terraform proof of concepts for private networking in Azure, including what each one does not protect and what I have not tested."
header:
  og_image: /assets/images/privateazurepocs-banner.png
  og_image_alt: "Robot arm placing private Azure builds on a conveyor belt"
categories:
  - blog
tags:
  - Azure
  - Terraform
  - OpenTofu
  - AKS
  - API Management
  - Private Link
---

![Robot arm placing six private Azure builds on a conveyor belt](/assets/images/privateazurepocs-banner.png)

12/24/2026

It has been a while since my last post! I have been building proof of concepts in Azure, mostly around one question: how do you use Azure services without leaving them open to the internet? Six of them are now on GitHub under the MIT license. Five are new today. The sixth, API Management Standard v2, went up in November.

All six work with Terraform or OpenTofu, and each includes an architecture diagram and tests you can run without an Azure subscription.

| If you want to... | Start with |
|---|---|
| Run a private Kubernetes cluster with your own encryption keys | [Private AKS](https://github.com/aultt/Azure-Private-AKS-POC) |
| Control who can reach the public endpoints of storage, Event Hub and Key Vault | [Network Security Perimeter](https://github.com/aultt/Azure-Network-Security-Perimeter-POC) |
| Publish events to a private topic | [Private Event Grid](https://github.com/aultt/Azure-Private-Event-Grid-POC) |
| Call Azure OpenAI from on-premises through a private gateway | [API Management Standard v2](https://github.com/aultt/Azure-APIM-Standard-V2-Private-POC) |
| Put a gateway in front of an on-premises MCP server | [API Management self-hosted gateway](https://github.com/aultt/Azure-APIM-Self-Hosted-Gateway-POC) |
| Let Copilot Studio call an on-premises MCP server with no inbound ports | [Copilot Studio to MCP over Relay](https://github.com/aultt/Azure-Copilot-Studio-MCP-Relay-POC) |

## Private AKS
[This one](https://github.com/aultt/Azure-Private-AKS-POC) deploys an AKS cluster as a spoke of a hub network you already have. The API server, container registry and Key Vault have no public endpoint, and your own keys encrypt the node disks, etcd and the registry.

**Watch out for:** etcd needs a versioned key ID. Disks and the registry follow key rotation on their own, but etcd needs another apply for each new key version. Also, this stack uses the etcd encryption method Microsoft now calls legacy, so it does not support new clusters on Kubernetes 1.37 or later.

## Network Security Perimeter
Private endpoints are not the only option. [This POC](https://github.com/aultt/Azure-Network-Security-Perimeter-POC) places a storage account, an Event Hub namespace and a Key Vault inside a perimeter that decides who may use their public endpoints. An Azure Function sends and receives events over a private endpoint using a managed identity. The diagram below shows how it fits together: the Function and its private endpoints are in the VNet, and the three services the perimeter protects are in the green box.

![Network Security Perimeter architecture](/assets/images/privateazurepocs-nsp.png)

**Watch out for:** events flowing does not prove the perimeter works. Private endpoint traffic needs no perimeter rule, so test the public endpoints separately. The default `Learning` mode only logs. You need `Enforced` to block, and that can lock out Terraform when your public IP changes.

## Private Event Grid
[This is the smallest of the six](https://github.com/aultt/Azure-Private-Event-Grid-POC): an Event Grid custom topic and a Key Vault with no public access, plus an optional customer-managed key for the topic.

**Watch out for:** the private endpoint only covers publishing. Event Grid cannot push events to a handler over a private endpoint. I have also never tested the customer-managed key on Azure, because the subscription feature it needs was still pending.

## API Management Standard v2
[Here](https://github.com/aultt/Azure-APIM-Standard-V2-Private-POC) an on-premises caller reaches an Azure OpenAI deployment through a private gateway. The gateway checks the caller's Entra ID token and role, then calls the model with its own managed identity, so there is no OpenAI API key to protect.

**Watch out for:** in this design the gateway starts with public access enabled, and you turn it off once the private endpoint is approved. The rollout is staged so no callable API exists during that window. Also, a private gateway does not make itself the only way in. Anyone who already has access to the model account can still call it directly.

## API Management self-hosted gateway
The last two solve the same problem in different ways: an MCP server runs on your own network, and something in the cloud needs to call it.

[The first](https://github.com/aultt/Azure-APIM-Self-Hosted-Gateway-POC) runs the API Management gateway in your Kubernetes cluster. Clients in Azure reach it over a site-to-site VPN, with an API key and a rate limit. API Management in Azure holds the configuration, but requests never pass through it.

**Watch out for:** a gateway that reports `Ready` may not be up to date. It needs two role assignments, and without both it gets a 403 while still reporting `Ready`. Check the sync messages in its log.

## Copilot Studio to MCP over Relay
[The second](https://github.com/aultt/Azure-Copilot-Studio-MCP-Relay-POC) needs no VPN and no inbound ports. A small listener in your cluster opens an outbound connection to Azure Relay. Copilot Studio calls a web application firewall, which passes the request to API Management, then Relay, and down the connection the listener already opened.

![Copilot Studio to MCP architecture](/assets/images/privateazurepocs-relay.png){: width="420"}

**Watch out for:** no inbound port does not mean no inbound access. The firewall admits Microsoft service ranges shared by every Power Platform customer, so treat the API key as a password and rotate it. Those ranges must also include `AzureConnectors`. If you allow only `PowerPlatformPlex`, Copilot Studio times out while your own `curl` works.

## What has been tested
Earlier versions of all six ran in Azure, though not every feature did. The new public copies have only been through offline validation and mocked tests, so I have not deployed them from GitHub myself. Each README lists what ran live, what was only tested offline and what was never tested. Each one also covers where the design stops protecting you, because "private" is easy to assume and harder to prove.

These are proof of concepts, not production baselines.

## Getting started
Pick a repo and run the tests first. No Azure credentials needed:

```sh
git clone https://github.com/aultt/Azure-Private-Event-Grid-POC.git
cd Azure-Private-Event-Grid-POC
tofu init -backend=false
tofu test
```

When you are ready to deploy, read the prerequisites and check the cost. Several of these bill by the hour even when idle. In the AKS POC, Azure Firewall alone is roughly 900 USD a month, so tear it down when you are done.

## Conclusion
Hopefully my work will save you some time and frustration. If you find a problem or have an idea for improvement, please open an issue in the GitHub repo.

### Coming next: the lab behind the builds
These six builds are the output. Next I will be publishing what produced them: my on-premises lab. Here is what to look for:

- **Kubernetes:** the cluster everything runs on, managed through GitOps so every change starts in Git.
- **MCP servers:** how I give AI tools safe, read-only access to the lab, along with cloud architecture patterns and Terraform documentation.
- **Agent platform:** what runs the agents, keeps track of their work and recovers when something fails.
- **Skills:** the repeatable instructions that teach an agent how to do a job the same way every time, including how I prepared these repos for release.
- **Agents:** the ones that review changes, investigate alerts and propose fixes, with a person approving what gets merged.

Together, these are what allowed me to generate the architectures in this post. The approach is not tied to Azure either. The same lab can design for AWS and Google Cloud, so expect to see more than one cloud here.

Thanks for reading and happy automating.
