# Lab 53 — The Lifecycle Meta-Argument

## S001 — TITLE

Welcome back. So far Terraform has decided one thing for you every single time: how a resource changes over time. The lifecycle block takes that control back. This is Lab fifty three — ignore changes you don't own, replace without a gap, and put a seatbelt on the things you can never afford to destroy.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: ignore_changes lets chosen attributes drift without plan noise. Two: create_before_destroy replaces without a service gap. Three: prevent_destroy refuses destroy plans — the production seatbelt. Four: each one has a specific job — pick deliberately, not all three.

## S003 — CONCEPTWhere this lab fits

Section three keeps us in managed-platform territory, and this lab is pure Terraform skill — it works the same on any provider. It answers the question every team hits eventually: another tool is changing my resources — how do I stop Terraform from fighting it?

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 53-lifecycle under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/53-lifecycle-resource-flow.svg]
Here's how the pieces connect. A random suffix feeds the locals block, which lowercases the storage account name — Azure only allows lowercase letters and digits. The resource group is the container, and the storage account lands inside it. The blob container hangs off the account — this is the resource that gets the create-before-destroy treatment. The storage account carries the other block: ignore changes on one tag. Keep the picture — the code walk is next.

## S006 — CODE
[terraform.tf lines 1-23]
Same tooling pins as every lab in this section: azurerm around three seventy, random around three six, and the empty features block that the provider requires.

## S007 — CODE
[main.tf lines 7-9]
One locals line builds the account name: lower, so it passes Azure's naming rule — lowercase letters and digits only — with the random suffix baked in.

## S008 — CODE
[main.tf lines 11-18]
The stateful random suffix again — saved in state, so the name survives every apply.

## S009 — CODE
[main.tf lines 20-24]
The resource group — Azure's folder for everything this lab creates.

## S010 — CODE
[main.tf lines 26-40]
The storage account, with a tags map carrying an owner tag. And here's the first lifecycle tool: ignore changes, scoped to the owner tag key. Azure Policy retags this account in the real world — this line tells Terraform to stop reporting that drift as a change. Everything else still gets managed.

## S011 — CODE
[main.tf lines 42-52]
A private blob container inside the account — like a folder for blobs. And the second tool: create before destroy. If anything forces this container to be replaced, Terraform builds the new one first, then removes the old — no moment where the container doesn't exist.

## S012 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 3 to add: every resource in this lab is a create, nothing changes, nothing destroys.

## S013 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Don't ignore a whole resource. Ignoring the entire block hides real drift — scope ignore changes to the exact attribute another tool owns, like one tag key. Two: create before destroy needs headroom. The old and new resource exist at the same time — if names must be unique, the replacement needs a different name, or it collides. Three: prevent destroy is forever, deliberately. While it's in the config, destroy and replace both fail — removing the line is the intentional human act. Four: The lifecycle block lives inside the resource. It's not a top-level block — nest it inside the resource whose behavior you want to change.

## S014 — RECAP

Quick recap — One: the lifecycle block changes how Terraform treats a resource. Two: ignore_changes hides drift on attributes you don't own. Three: create_before_destroy builds the replacement first. Four: prevent_destroy refuses destroy plans until you edit it. Five: one block, one job — choose deliberately.

## S015 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S016 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
