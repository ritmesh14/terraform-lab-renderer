# Lab 54 — Resource Tags

## S001 — TITLE

Welcome back. Here's a question your finance team will ask before your first bill arrives: which of these resources belongs to which team, and what are they costing us? The answer is tags — and Terraform makes them scale. This is Lab fifty four: standardize tags in locals, spread them with merge, and change one variable to retag an entire lab.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: tags drive cost reporting, billing, and automation in Azure. Two: locals centralize common tags in one editable place. Three: merge() composes common tags with per-resource tags. Four: changing one variable retags every resource on the next apply.

## S003 — CONCEPTWhere this lab fits

Still in Section three's world of managed services, but this lab is pure Terraform-plus-Azure hygiene — the pattern you'll carry into every real subscription. Tags are how Terraform-built infrastructure becomes accountable infrastructure.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 54-resource-tags under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/54-resource-tags-resource-flow.svg]
Here's how the pieces connect. One variable — environment — feeds the locals block where the common tags live. The resource group carries those tags directly. The storage account carries them too — but merged with its own tier tag, and the suffix baked into its name. Change the environment variable and every tag in the picture follows. Now the code.

## S006 — CODE
[terraform.tf lines 1-23]
The same pins as the rest of the section — azurerm, random, and the empty features block.

## S007 — CODE
[main.tf lines 5-10]
One input variable: environment, defaulting to dev. Flip it to prod and you'll watch the retag ripple through the whole lab.

## S008 — CODE
[main.tf lines 11-18]
The locals block is where tags get standardized: environment from the variable, managed by terraform, and a cost center. Three keys, written once, reused everywhere.

## S009 — CODE
[main.tf lines 20-34]
The random suffix keeps the storage account name unique — same stateful pattern as always. The resource group takes the common tags directly — one reference, no repetition — and its name carries the environment too.

## S010 — CODE
[main.tf lines 36-44]
The storage account: name, group, region, tier, replication — and then the tag line that matters. merge takes the common tags and adds one resource-specific tag — tier equals storage. Later maps win in merge, so the specific tag lands on top of the common set.

## S011 — CODE
[main.tf lines 46-48]
Two outputs print the tags that actually landed — your proof after apply that both resources were tagged.

## S012 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 3 to add: every resource in this lab is a create, nothing changes, nothing destroys.

## S013 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Tags on only some resources break the report. Cost reporting only works when everything carries the same keys — a resource without tags is invisible money. Two: merge order matters. In merge, later arguments win — if a common key and a specific key clash, the specific one must come last. Three: Keep tag keys boring and consistent. environment, managed by, cost center — pick the spelling once, in locals, and never improvise variants. Four: Tags describe, they don't enforce. A tag saying production stops nothing — enforcement is policy, which is a later lab in this course.

## S014 — RECAP

Quick recap — One: tags turn resources into accountable, billable units. Two: locals centralize the common set. Three: merge() adds resource-specific tags on top. Four: one variable — environment — retags everything. Five: outputs verify the tags that landed.

## S015 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S016 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
