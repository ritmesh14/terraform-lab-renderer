# Lab 69 — App Service Autoscale

## S001 — TITLE

Welcome back. Your app just got popular. The B one plan has one instance — always exactly one, no matter the load. This is Lab sixty nine: a Premium plan, a monitor autoscale setting, and rules that read the load and answer it — scale out past seventy percent C P U, scale in under thirty.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: the same autoscale resource drives VMSS too. Two: a profile is a policy set: 'default' applies always. Three: capacity: default 1, minimum 1, maximum 3. Four: ISO 8601 durations: PT1M = 1 minute, PT5M = 5.

## S003 — CONCEPTWhere this lab fits

The operations story starts here: the app you built becomes the app you run — at any load. Autoscale is the first self-managing behavior you give it.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 69-app-service-autoscale under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/69-app-service-autoscale-resource-flow.svg]
Here's how the pieces connect. The Premium V three plan — the thing that gets scaled. The monitor autoscale setting points at the plan — target resource I D — and carries two rules. The app rides the plan; every app on the plan scales with it. One setting, two rules, three-instance ceiling. Now the code.

## S006 — CODE
[main.tf lines 6-26]
Tooling pins — inline this time: azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 28-35]
The stateful suffix — app names are globally unique.

## S008 — CODE
[main.tf lines 37-41]
The resource group.

## S009 — CODE
[main.tf lines 43-51]
And the tier lesson: Premium V three — P one v three. The Basic and Standard tiers don't support autoscale; you've reached the tier floor for the feature.

## S010 — CODE
[main.tf lines 53-62]
The web app on the Premium plan — same shape as always.

## S011 — CODE
[main.tf lines 64-118]
The autoscale setting. It lives in the resource group, has a location like every resource, and points at the plan — target resource I D. That's what it scales. A profile is a policy set. 'Default' has no recurrence — it applies at all times. Its capacity block says: start at one instance, never fewer than one, never more than three. Rule one — scale OUT. The trigger: average C P U percentage, sampled every minute over a five-minute window. If it's greater than seventy, the action adds one instance, then waits a minute before acting again. Rule two — scale IN: under thirty percent, remove one. The P-T-one-M and P-T-five-M strings are I S O eight six zero one durations — one minute and five minutes. The same resource drives virtual machine scale sets.

## S012 — CODE
[main.tf lines 120-122]
One output — the app's live URL. Load it, watch the monitor, and the rules answer.

## S013 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S014 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Premium V three is the floor. Basic and Standard don't autoscale — the feature has a tier price. Two: Cooldowns prevent flapping. The P-T-one-M cooldown is the pause between actions — without it, one busy minute would bounce the count. Three: Autoscale changes the plan. Every app on the plan scales together — your neighbors come along. Four: Set a maximum you can pay for. Three instances of P one v three is real money — the ceiling is a budget line.

## S015 — RECAP

Quick recap — One: azurerm_monitor_autoscale_setting targets the plan. Two: the 'default' profile applies at all times. Three: capacity: default 1, min 1, max 3. Four: CPU > 70% → add 1; CPU < 30% → remove 1. Five: PT1M / PT5M are ISO 8601 durations.

## S016 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S017 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
