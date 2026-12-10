# Lab 60 — Scaling a SQL Database

## S001 — TITLE

Welcome back. Your database is live, and it's slow. What now? Here's the beautiful part of infrastructure as code: scaling is just changing a word. This is Lab sixty: one variable, Basic to S0 to S1, and a plan that updates the database in place — no destroy, no recreate, no data loss.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: the database SKU comes from a variable with a default. Two: changing the SKU is an in-place update — plan says update. Three: DTU tiers: Basic, S0, S1... vCore tiers look different. Four: plan first: the diff tells you what the scale costs you.

## S003 — CONCEPTWhere this lab fits

Lab fifty eight built the server and database; this lab shows the shape that makes Terraform worth using for databases: the same configuration, one changed value, a reviewed plan, an in-place update.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 60-change-sql-dtu under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/60-change-sql-dtu-resource-flow.svg]
Here's how the pieces connect. The server holds the database, same shape as lab fifty eight. But the database's S K U no longer sits in the code — a variable feeds it. Change the variable's value in t f vars, and the database scales in place. The picture doesn't move — the value does.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins — azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 5-16]
Two variables. The sensitive password — no default, same rule as the last two labs. And the star: sku_name, defaulting to Basic — the cheapest D T U tier. The D T U ladder runs Basic, S zero, S one, up to P one; vCore tiers look completely different, like G P underscore Gen five underscore two. Change this value in t f vars to scale.

## S008 — CODE
[main.tf lines 17-24]
The stateful suffix for the server's global name.

## S009 — CODE
[main.tf lines 26-30]
The resource group.

## S010 — CODE
[main.tf lines 32-40]
The logical server — version twelve, admin login, password variable. Same shape as lab fifty eight, fresh copy so this lab is self-contained.

## S011 — CODE
[main.tf lines 42-46]
And the database — with one difference from lab fifty eight: sku_name takes the variable, not a literal. Scaling this database is exactly one line of t f vars away.

## S012 — CODE
[main.tf lines 48-49]
One output confirms which S K U is live — your proof after scaling.

## S013 — TERMINAL

Here's the illustrative terraform plan (after tfvars: Basic → S0) output — the shape you'll see when you run it yourself. The line to notice is sku_name.

## S014 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: In-place, but check the plan. Most D T U moves are pure updates — but the plan is the contract; read it before every apply. Two: Tiers cost differently. S zero is roughly triple Basic's price; P one is a different universe. The tier ladder is a bill. Three: Don't confuse the SKU languages. D T U names are words — Basic, S one; vCore names are codes like G P underscore Gen five underscore two. Mixing them fails. Four: Change tfvars, not the default. The default is the lab's baseline — your change belongs in t f vars, where it's reviewable in source control.

## S015 — RECAP

Quick recap — One: scaling is a variable value, not a rebuild. Two: the plan shows update-in-place, not destroy. Three: D T U ladder: Basic, S zero, S one, P one. Four: vCore S K Us use a different naming scheme. Five: tfvars holds the override — reviewable and repeatable.

## S016 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S017 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
