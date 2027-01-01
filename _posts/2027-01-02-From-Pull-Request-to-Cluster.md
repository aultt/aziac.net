---
title: "From Pull Request to Cluster: My Homelab GitOps Pipeline"
date: 2027-01-02T00:00:20-05:00
excerpt: "How a change gets into my homelab cluster: bots and AI open pull requests, checks run side by side, a person merges, and ArgoCD does the rest."
header:
  og_image: /assets/images/pipeline-banner.png
  og_image_alt: "Pull requests from a person, an AI and a bot go through checks to one merge button"
categories:
  - blog
tags:
  - GitOps
  - ArgoCD
  - CI/CD
  - Kubernetes
  - Homelab
  - AI
---

![Pull requests from a person, an AI and a bot go through checks to one merge button](/assets/images/pipeline-banner.png)

1/2/2027

Do you know what changed in your cluster last week, and who changed it? Mine has an easy answer, because every planned change starts as a pull request.

In the last 30 days I merged 926 of them, and not one came from a branch of my own. My AI assistant, my AI agents and a few bots opened them all. That is exactly why I care so much about what happens between "opened" and "running in the cluster".

In my last post I said I let [AI prepare, not merge](/blog/Claude-Skills-and-a-Guard-Hook-for-GitOps/). This post is about the part in between.

![A change goes from a pull request through the checks to a person who merges it, and ArgoCD syncs it to the cluster](/assets/images/pipeline-architecture.png){: width="560"}

## Who opens the pull requests
There are four sources, and they all take the same road:

- **Me**, when I feel like typing. As you can see, that was not last month.
- **Claude**, with its own account that can push a branch but cannot merge.
- **My AI agents**, which look for problems on a schedule and propose a fix.
- **Update bots**, which notice a new image or Helm chart and propose the new version.

No bot can push to `main`. That includes the one that updates images. Mine used to write straight to the main branch, which is convenient until you think about the image of the Git server itself. If that one is bad, ArgoCD can't pull the fix, because the fix is in Git.

**Watch out for:** ArgoCD Image Updater can open pull requests by itself on GitHub and GitLab, but the version I run can't do it on Gitea. I let it push to a side branch, and a small workflow opens the pull request from there.

## What gets checked
I use Gitea, and its Actions work a lot like GitHub Actions. The checks are split into six groups that run at the same time. In my last 50 runs, a documentation change took about a minute and a half, and the slowest run took just under five minutes.

Here are the ones I would set up first:

| Check | What it catches |
|---|---|
| Render the charts that changed with `helm template`, then run `kubeconform` | A typo that Kubernetes would refuse |
| Look up every changed image in its registry | A tag that does not exist |
| Require a digest on the images I build myself | Someone swapping an image behind the same tag |
| Require a full commit SHA on every workflow action | The same trick with an action |
| Refuse two Ingresses with the same host and path | One app quietly taking over another |
| Refuse an update that goes backwards | A bot that sorts versions differently than you do |

None of these need access to the cluster.

**Watch out for:** how you tell Git which checks are required. If you split one job into six, it's easy to forget to require the new ones. I have one last job that waits for the other six and only passes if all of them did. That is the only one Git has to know about:

```yaml
validate:
  needs: [lint, helm, tests]
  if: always()
  runs-on: ubuntu-latest
  steps:
    - name: Every job must have succeeded
      env:
        RESULTS: ${{ join(needs.*.result, ' ') }}
      run: |
        for r in $RESULTS; do
          [ "$r" = success ] || { echo "Results: $RESULTS"; exit 1; }
        done
```

The `if: always()` matters. Without it the last job is skipped when another one fails, and depending on your Git host a skipped check may not block anything.

## A second opinion that can't click anything
When a pull request is ready, an AI reviewer can read it and leave a comment. That is all it can do. It can't approve and it can't merge, and the pipeline does not wait for it.

I like having it. But it is a second opinion, not a control. If it has nothing to say, that does not mean the change is good.

## One merge button
I am the only one who can merge, and only when the checks are green. That goes for me too. There is no exception for admins, because the night I would want one is the night I should not have it.

After the merge, ArgoCD sees the new commit and makes the cluster match it. There is no deploy step, and the checks do not have credentials for the cluster.

To undo something, I open a pull request that reverts it. It takes the same road back.

## What I learned
- **Gitea does not read the word "not".** This is the one that got me. I had pull requests that said "this does not close" followed by an issue number. Gitea saw "close" and the number, and as far as I can tell that is why the issue was closed after I merged. I found out the next day, when I went looking for it.
- **Don't let every change edit the same file.** All my pull requests used to add a line to the top of one changelog, so any two that were open at the same time got in each other's way. Now each change adds its own small file.
- **Green means it can work, not that it does.** The checks never see your network, your storage or your data. After a merge I still look for proof that the change is live.
- **The pipeline lives on the thing it changes.** My Git server runs in the same cluster. Write down how you would make a change when it is down, before you need it.

## What this does not do
There is no test cluster in the middle. A change goes from green checks to my real cluster, and some problems only show up there. For a homelab I can live with that, as long as I can go back quickly. At work I would want another environment first.

It also does not stop me from using `kubectl` in an emergency. ArgoCD puts most things back to what Git says, which is a good reminder to open that pull request.

## Getting started
You don't need all of this to begin. I would do it in this order:

1. Protect your main branch, and turn on the option that makes it count for admins too.
2. Add one check that renders what you changed and runs `kubeconform` on it.
3. Make that check required.
4. Give every bot its own account, without the right to merge.
5. Each time something breaks that a check could have caught, add that check.

Number five is how I ended up with many of mine.

## Conclusion
The pipeline is not there because I don't trust the AI or the bots. It is there because I don't trust anyone at 11 PM, and that includes me.

Hopefully this will save you some time and frustration. If you do this differently, I would like to hear how.

**Coming next:** the platform behind all of this. One settings file and one script give you ArgoCD, Vault, HTTPS, backups and monitoring on your own cluster, along with what I do differently at home.

Thanks for reading and happy automating.
