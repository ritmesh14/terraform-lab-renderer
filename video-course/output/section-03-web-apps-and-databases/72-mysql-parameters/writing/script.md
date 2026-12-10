# Lab 72 — MySQL HA and Parameters

## S001 — TITLE

Welcome back. Everything so far ran on one instance of everything. One zone, one copy, one bad night. This is Lab seventy two, the last lab of Section three: zone-redundant MySQL — a standby in another availability zone — plus server parameter tuning and a maintenance window you choose.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: zone-redundant HA: a standby in another availability zone. Two: the maintenance window is when Azure may patch. Three: max_connections is a server parameter, tuned as a resource. Four: a pinned zone (zone = "1") is a deliberate placement choice.

## S003 — CONCEPTWhere this lab fits

The section closes where production begins: the database you can explain to your on-call engineer. HA, patching windows, and tuning — the operational finishing touches.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 72-mysql-parameters under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/72-mysql-parameters-resource-flow.svg]
Here's how the pieces connect. The MySQL server — this time with a standby in another availability zone. And a server parameter, applied to the server by name. Two resources, one production-grade database. Now the code.

## S006 — CODE
[main.tf lines 6-26]
Tooling pins — inline this time: azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 27-32]
The sensitive MySQL admin password — no default, hidden from output.

## S008 — CODE
[main.tf lines 33-40]
The stateful suffix — server names are global D N S names.

## S009 — CODE
[main.tf lines 42-46]
The resource group.

## S010 — CODE
[main.tf lines 48-74]
The flexible server — group, region, login, password, SKU, version. The familiar block, ready for the upgrades. Zone one — the primary instance pinned to a specific availability zone. Deliberate placement, not the default spread. High availability: mode ZoneRedundant. Azure keeps a standby copy in a DIFFERENT zone, replicating continuously — failover is automatic when the primary's zone has a bad night. And the maintenance window: Sunday, two in the morning — Azure may only patch during times you chose. Your users never meet your patch.

## S011 — CODE
[main.tf lines 76-82]
And a server parameter as its own resource: max connections, set to two hundred, applied to the server by resource group and server name. Every tunable is a resource — reviewed, versioned, applied by plan.

## S012 — CODE
[main.tf lines 84-86]
One output — the address your tools connect to.

## S013 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 4 to add.

## S014 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: HA costs double. A standby is a second instance — the B one m s bill is twice the single-server lab. Two: The window is yours to lose. Pick the time your users are absent — Azure WILL patch, you only choose when. Three: Parameters are create-or-apply. max connections changes apply live, but verify per parameter — some require a restart. Four: A pinned zone is a choice. zone equals one keeps the primary predictable — but check your region has multiple zones before relying on them.

## S015 — RECAP

Quick recap — One: zone-redundant HA: a standby in another zone. Two: failover is automatic. Three: the maintenance window is yours to pick. Four: max_connections = 200, applied as a resource. Five: every tunable is infrastructure.

## S016 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S017 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
