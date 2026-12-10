# Lab 52 — A Second Web App

## S001 — TITLE

Welcome back. Last lab you built a service plan and put one web app on it. Here's the thing nobody tells you: that plan is not married to a single app. It's a shared engine. This is Lab fifty two — we look up the existing plan with a data block and put a second web app on it, without creating a single piece of compute twice.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: data blocks read Azure without managing what they find. Two: one service plan can host many web apps. Three: the second app needs its own globally unique name. Four: the default hostname output returns the new app's live URL.

## S003 — CONCEPTWhere this lab fits

Section three is about apps and data services on managed Azure platforms. Lab fifty one built the resource group, the service plan, and a first web app. This lab stays in that same world but adds the idea you'll use in every real project: looking up what already exists with a data block, instead of recreating it.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 52-another-web-app under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/52-another-web-app-resource-flow.svg]
Here's how the pieces connect. On the left, the service plan — but note the word existing. We don't manage it here; a data block looks it up. The second web app hangs off that plan through service plan I D — one engine, two apps. And a random string names the new app, because app names are globally unique across Azure. That's the whole shape: read the plan, name the app, attach it.

## S006 — CODE
[terraform.tf lines 1-23]
First, the tooling pins. The terraform block declares the providers this lab uses: azurerm to talk to Azure, and random for the suffix. The version ranges mean every machine that builds this lab resolves the same provider code. Below, the provider block turns on azurerm's default behaviour — the empty features block is required by the provider even when you customize nothing inside it.

## S007 — CODE
[main.tf lines 5-19]
Two input variables with defaults point at the plan and resource group from lab fifty one. Defaults keep the lab runnable as-is; override them with dash var, t f vars, or environment variables. Then the star of this lab: the data block. It reads the service plan by name and resource group — Terraform never creates, updates, or destroys it. It just brings the plan's attributes into this configuration.

## S008 — CODE
[main.tf lines 21-29]
The suffix works exactly like last lab: a stateful random string, saved in Terraform state, so the app's name stays stable across every apply. No timestamp tricks.

## S009 — CODE
[main.tf lines 31-40]
The second web app. Its name carries the suffix, its location comes from the data source — the plan's location, so the app lands in the same region — and service plan I D points at the looked-up plan, not a managed one. Inside site config, the application stack pins a node runtime, same as the first app. Each app can pick its own stack — sharing a plan doesn't mean sharing code settings.

## S010 — CODE
[main.tf lines 42-43]
And one output: default hostname hands you the new app's live U R L the moment apply finishes. Second app, second U R L, same plan.

## S011 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 2 to add: every resource in this lab is a create, nothing changes, nothing destroys.

## S012 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: A data block is not a resource. It never creates anything — if the plan doesn't exist yet, the plan fails. Create it first, then read it. Two: Run lab fifty one first. The lookup needs the plan and its resource group to already exist in your subscription. Three: App names are globally unique — again. The dot azurewebsites dot net domain is shared by every app on Azure, so the suffix keeps your name collision-free. Four: The runtime is a per-app choice. Sharing a plan shares compute, not settings — pick the node version for this app, not just the first one.

## S013 — RECAP

Quick recap — One: data blocks read existing Azure resources. Two: one service plan can host many web apps. Three: service_plan_id comes from the data source. Four: the random suffix names the second app. Five: default hostname output — the new live URL.

## S014 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S015 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
