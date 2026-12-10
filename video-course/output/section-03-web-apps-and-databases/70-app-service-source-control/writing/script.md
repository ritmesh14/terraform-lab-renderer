# Lab 70 — Deploying from Git

## S001 — TITLE

Welcome back. You've been building apps by hand. Now the question every team asks: what if every push just... deployed? This is Lab seventy — App Service wired to a Git repository. Push code, Azure builds it, your site updates. Infrastructure by Terraform, application by Git.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: the web app pulls from a Git repository. Two: a public repo needs no token — private needs a PAT. Three: use_manual_integration = false → Azure builds the CI. Four: git revert is your rollback — the old commit still exists.

## S003 — CONCEPTWhere this lab fits

The final app lab closes the loop: Terraform builds the platform, Git delivers the product. The repo here is a public sample by default — swap in your own when you're ready.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 70-app-service-source-control under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/70-app-service-source-control-resource-flow.svg]
Here's how the pieces connect. The Git repository — the sample Node app by default, your repo when you're ready. The app service, on its B one plan, waiting for code. And the wiring — Azure pulls from the repo on every push. Now the code.

## S006 — CODE
[main.tf lines 6-26]
Tooling pins — inline this time: azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 27-35]
Two variables with defaults: the repo — Azure's public hello world sample — and the branch to track, main. Swap the URL to your own repository when you're ready.

## S008 — CODE
[main.tf lines 36-43]
The stateful suffix — app names are globally unique.

## S009 — CODE
[main.tf lines 45-49]
The resource group.

## S010 — CODE
[main.tf lines 51-58]
The B one Linux plan — no tier floor this time; Git deploys work on Basic.

## S011 — CODE
[main.tf lines 60-69]
The web app — name, region, group, plan. Site config pins the node runtime, matching the sample's stack.

## S012 — CODE
[main.tf lines 71-79]
And the resource this lab exists for: app service source control. App I D targets the web app, repo URL and branch come from the variables — and use manual integration is false, meaning Azure handles the webhook and build. Push to the branch; the site follows.

## S013 — CODE
[main.tf lines 81-83]
One output — the app's URL. Push to the repo and watch it update.

## S014 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S015 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Public repo now, private later. A private repo needs a personal access token in the credentials block — never committed. Two: The branch matters. Azure watches one branch — pushes to other branches deploy nothing. Three: Rollback is a git revert. The old commit still exists; reverting and pushing restores the old build. Four: Secrets never go in the repo. The connection strings you built in earlier labs arrive via app settings — Git carries code, not keys.

## S016 — RECAP

Quick recap — One: Azure deploys the app from Git on every push. Two: public repos need no token. Three: use_manual_integration = false → Azure builds it. Four: git revert is the rollback. Five: infrastructure by Terraform, product by Git.

## S017 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S018 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
