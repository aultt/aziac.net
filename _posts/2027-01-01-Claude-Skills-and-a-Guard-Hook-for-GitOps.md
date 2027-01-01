---
title: "Let AI Prepare, Not Merge: 11 Claude Skills and a Guard Hook"
date: 2027-01-01T00:00:20-05:00
excerpt: "Eleven open source Claude Code skills and a guard hook for running a cluster from Git, including what the hook cannot see and what I have not tested."
header:
  og_image: /assets/images/claudeskills-banner.png
  og_image_alt: "Robot handing a pull request to a person, who is the only one with a merge button"
categories:
  - blog
tags:
  - Claude Code
  - AI
  - GitOps
  - Kubernetes
  - Homelab
  - Security
---

![Robot handing a pull request to a person, who is the only one with a merge button](/assets/images/claudeskills-banner.png)

1/1/2027

Would you let an AI assistant work on your cluster? In my last post I gave mine [read-only access](/blog/Read-Only-MCP-Servers-for-AI-Agents/) so it could look at everything and change nothing. That works well for answering questions. But sooner or later you want help with the fix too, and this is where it gets uncomfortable.

My answer is to split the work. Claude investigates, prepares the change and opens a pull request. I review it and merge it, and I approve anything that touches the live cluster.

![Claude opens a pull request through the guard hook, a person merges it, and ArgoCD syncs the cluster](/assets/images/claudeskills-architecture.png){: width="560"}

Two things help me do that, and both are now [on GitHub](https://github.com/aultt/claude-gitops-skills) under the MIT license. The first is a set of 11 skills for Claude Code. The second is a hook that checks each shell command before Claude runs it. They come from my homelab, which runs k3s, ArgoCD, Vault and Gitea.

| If you want to ask... | Start with |
|---|---|
| What needs attention? | [gitops-health-triage](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/gitops-health-triage/SKILL.md) |
| I merged it, so why did nothing change? | [argocd-sync-trap-triage](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/argocd-sync-trap-triage/SKILL.md) |
| How do I get through this breaking chart upgrade? | [helm-chart-upgrade](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/helm-chart-upgrade/SKILL.md) |
| Is this volume really backed up? | [backup-protection-triage](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/backup-protection-triage/SKILL.md) |
| The pod is healthy, so why do the tools fail? | [mcp-connectivity-triage](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/mcp-connectivity-triage/SKILL.md) |
| Why is this pull request red? | [gitea-ci-diagnosis](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/gitea-ci-diagnosis/SKILL.md) |
| Is the image I built the one that is running? | [internal-image-pin](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/internal-image-pin/SKILL.md) |
| How do I replace a credential and prove the new one is in use? | [vault-approle-rotation](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/vault-approle-rotation/SKILL.md), [bot-token-rotation](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/bot-token-rotation/SKILL.md) |
| Where did I leave off on my other machine? | [session-handoff](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/session-handoff/SKILL.md) |
| Can I publish part of a private repo? | [public-release](https://github.com/aultt/claude-gitops-skills/blob/main/.claude/skills/public-release/SKILL.md) |

## What is a skill?
First let's start with what a skill is. It is a Markdown file with instructions for one job: when to use it, which tools to read from, which steps to follow, what to report and where to stop. Claude Code loads it when your question matches, or when you call it by name.

Why not just ask? Because you get a different approach each time. A skill is how I write down what I learned the hard way, so I don't have to explain it again next week.

Let's take one as an example. You merge a pull request, ArgoCD says `Synced`, and the old setting is still live. One way this happens is when the change only touches a hook. ArgoCD leaves hooks out of its comparison, so it sees nothing to do and the hook never runs. The `argocd-sync-trap-triage` skill checks for that and four other traps, asks for proof that the change is live, and prepares the command for you to run.

**Watch out for:** a skill is instructions, not a rule. Nothing forces the model to follow it. Only permissions, credentials and branch protection enforce anything.

## Start with the real controls
Before you copy anything from the repo, set up two things on your Git host:

- **Protect `main`.** No direct pushes, and only you can merge.
- **Give Claude its own account.** It can push branches, but it cannot merge.

If you only do these two things, you already have most of the protection.

**Watch out for:** which account is really pushing. If your own SSH key is on the same machine, a push with your key works just as well, so a successful push does not tell you who pushed. Give the bot its own key and a host entry that only uses that key. The hook also checks who the Git host says you are before it allows a push.

## What the hook does
The hook runs before every shell command Claude wants to run. It does one of three things:

| Command | What happens |
|---|---|
| A push to `main`, to the wrong remote or from the wrong account | Refused |
| `kubectl`, `helm`, `vault` or `argocd` changing something | Claude has to ask you first |
| Everything else | Your normal Claude Code permissions apply |

It also refuses every push until you have filled in its settings, so forgetting a step does not leave you open.

**Watch out for:** the hook catches mistakes, not intent. It reads the text of a command, so it cannot see what a script or `python3 -c` really does. It only covers the shell, not MCP tools or file edits. It does not judge `kubectl exec` either, because reads need that too.

## What I learned
- **Matching on text is harder than it looks.** An earlier version asked me about `kubectl delete` but had nothing to say about `timeout 60 kubectl delete`. It now reads a command the way the shell does, with tests for the cases I found.
- **"Synced" is not the same as "live".** The same goes for a merged pull request. The proof is the effect: the row in the database, the setting in the app, the digest that is running.
- **Keep the old credential until the new one is proven.** A green pipeline does not prove the new token is the one being used. Both rotation skills look for evidence of that before the old one goes.
- **Let it say "I don't know".** The health check reports what it could not read. Otherwise a failed read looks a lot like good news.

## What has been tested
Earlier private versions came out of real work on my cluster, but I did not keep track of which skills I followed from start to finish. For the public copies:

- All 47 tests pass with no network. They cover the hook, the scanner that looks for private details, and the format and links of the skills.
- I tried three skills once each against my cluster: `gitops-health-triage`, `argocd-sync-trap-triage` and `gitea-ci-diagnosis`.
- I have not run the other eight since I edited them for release.
- The hook refused a push in a live session because its settings were missing. I have not run its account check live from this copy.

Be extra careful with the two rotation skills. Read every command before you run it, because names and versions will be different in your environment.

This is a proof of concept from a homelab, not a production baseline.

## Getting started
You can try the hook without a cluster, and without Claude Code. You need Git and Python 3.9 or later:

```sh
git clone https://github.com/aultt/claude-gitops-skills.git
cd claude-gitops-skills
python3 -m unittest discover -s tests
```

Next, hand the hook a command as text. Nothing is deleted, because the hook only reads it:

```sh
echo '{"tool_name":"Bash","tool_input":{"command":"kubectl delete pod x"}}' | python3 .claude/hooks/guard_bash.py
```

You will see a decision of `ask`. Change `delete` to `get` and it prints nothing, because a read is fine.

When you are ready to use it in your own repo, follow the setup steps in the [README](https://github.com/aultt/claude-gitops-skills#set-it-up), then ask Claude what needs attention. The skills use the tool names from my [MCP servers](https://github.com/aultt/homelab-mcp-servers), but you can change those to your own.

## Conclusion
You do not have to choose between doing everything yourself and handing over the keys. Let the assistant do the digging and the typing, and keep the merge button for yourself.

Hopefully this will save you some time and frustration. If you find a problem or have an idea for improvement, please open an issue in the GitHub repo.

**Coming next:** the platform all of this runs on, a homelab Kubernetes cluster where every change starts in Git.

Thanks for reading and happy automating.
