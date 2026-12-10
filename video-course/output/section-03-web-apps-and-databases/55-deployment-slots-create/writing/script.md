# Lab 55 — Deployment Slots (Create)

## S001 — TITLE

Welcome back. Here's how professional teams ship to production: they don't redeploy over a live app — they warm a private copy, then flip it into place. That private copy is a deployment slot. This is Lab fifty five: a web app plus a staging slot, built entirely in Terraform.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: a slot is a live clone of your app with its own hostname. Two: slots need a Basic-or-higher plan — B1 is the entry ticket. Three: the slot hangs off the app via app_service_id and inherits it. Four: each slot has its own hostname — staging gets its own URL.

## S003 — CONCEPTWhere this lab fits

Section three's app-service story continues. Lab fifty one gave you the app, fifty two put a second app on the plan — this lab gives the same app a staging environment for zero-downtime deploys. The swap itself is the next lab.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 55-deployment-slots-create under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/55-deployment-slots-create-resource-flow.svg]
Here's how the pieces connect. The resource group contains everything, as always. The service plan — B one, Linux — because slots simply don't exist on the Free tier. The production web app runs on that plan. And the staging slot hangs off the app itself — not the plan — through app service I D. It inherits region and plan from its parent. Two hostnames, one plan, one app — that's the slot pattern.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins, same as the section: azurerm and random, pinned versions, empty features block.

## S007 — CODE
[main.tf lines 5-18]
The stateful suffix for the app's global name. And the resource group everything lands in.

## S008 — CODE
[main.tf lines 20-27]
The service plan: Linux, B one. That B is not decoration — Free and Shared plans cannot host slots at all, so this is the entry ticket.

## S009 — CODE
[main.tf lines 29-38]
The production app on the plan — the same shape as lab fifty one: name with suffix, region, resource group, service plan I D. And the node runtime in site config, same as before.

## S010 — CODE
[main.tf lines 40-49]
Now the new shape: a linux web app slot, named staging. Its parent is the app — app service I D — not the plan. No location, no resource group, no service plan: it inherits all three from the app. The slot gets its own site config — you can even run a different stack in staging if your pipeline wants it.

## S011 — CODE
[main.tf lines 51-54]
Two outputs: production's hostname and staging's. The slot's URL carries the slot name as a subdomain — staging dot, then the app name, then azurewebsites dot net.

## S012 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add: every resource in this lab is a create, nothing changes, nothing destroys.

## S013 — CONCEPTWhy a staging slot

Here's the payoff. Deploy your new build to the staging slot and let it warm up — real instances, real startup cost, paid before any user sees it. Then swap the two slots: the warm build becomes production instantly, with no redeploy and typically no restart. And if it goes wrong, the old build is still sitting in staging — swap back. That swap is a runtime action, and it's exactly what the next lab covers.

## S014 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Free tier can't do slots. The plan must be Basic or higher — if you try this on F one, the slot resource fails at apply. Two: The slot's parent is the app, not the plan. app service I D points at the web app — the slot inherits region and plan through that link. Three: Settings can be sticky. Connection strings and app settings flagged as slot settings stay with the slot through a swap — staging keeps pointing at the test database. Four: Two hostnames, one bill. The slot runs on the same plan's compute — a second app would need plan capacity too.

## S015 — RECAP

Quick recap — One: a deployment slot is a live clone of the app. Two: B one or higher — Free plans can't host slots. Three: the slot attaches via app service I D and inherits. Four: staging gets its own hostname subdomain. Five: swap it warm — zero-downtime deploys, next lab.

## S016 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S017 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
