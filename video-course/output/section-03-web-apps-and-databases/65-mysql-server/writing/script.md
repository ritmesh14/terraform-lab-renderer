# Lab 65 — Azure Database for MySQL

## S001 — TITLE

Welcome back. Azure SQL is Microsoft's database — but most of the world runs open-source engines too. Azure's managed offering for that is the Flexible Server. This is Lab sixty five: a MySQL eight instance, fully managed, with the same Terraform patterns you've been using all course.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: the Flexible Server is Azure's managed MySQL 8. Two: burstable B1ms is the smallest real SKU — 1 vCPU, 2 GB. Three: the nested storage block sizes the data disk. Four: the flexible firewall takes names, not server_id.

## S003 — CONCEPTWhere this lab fits

The SQL chapters close and the MySQL chapters open. Same skills, different engine: managed server, firewall rules, client access — the pattern transfers, and that's the real lesson.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 65-mysql-server under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/65-mysql-server-resource-flow.svg]
Here's how the pieces connect. The managed MySQL server in its resource group — the engine itself, version eight point zero point two one, on the smallest burstable S K U. And one firewall rule for Azure services — but notice how it attaches: by resource group name and server name, not a server I D. The flexible resources speak their own argument language. Server, then rule. Now the code.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins — azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 5-10]
The sensitive admin password — no default, hidden from output. The MySQL labs keep the same rule as the SQL labs.

## S008 — CODE
[main.tf lines 11-18]
The stateful suffix — server names are global D N S names here too.

## S009 — CODE
[main.tf lines 20-24]
The resource group.

## S010 — CODE
[main.tf lines 26-40]
The flexible server: name with suffix, group, region, the mysqladmin login, the password variable — and two settings worth your attention: the S K U, B underscore Standard underscore B one m s — burstable, one virtual C P U, two gigabytes, the smallest real tier — and version eight point zero point two one. The nested storage block sizes the data disk — twenty gigabytes, the minimum. Nested blocks like this one are how flexible server settings arrive.

## S011 — CODE
[main.tf lines 42-51]
The Azure door again — zero zero zero zero — but look closely at the arguments: resource group name and server name. The mssql rule took server I D; the flexible MySQL rule takes names. Provider A P Is differ, and reading the reference is the skill.

## S012 — CODE
[main.tf lines 53-55]
One output: the FQDN — what MySQL Workbench or the mysql command line connects to.

## S013 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 4 to add.

## S014 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: The SKU name is not a typo. B underscore Standard underscore B one m s — the burstable family names read like codes; copy them, don't type them from memory. Two: Names, not I Ds, for flexible firewall rules. Different resource family, different A P I shape — the reference docs, not habit, decide the arguments. Three: B1ms bursts, then throttles. The credits run out under load — fine for labs, felt immediately in production. Four: Public access is a choice. This lab's shape allows public network access with a firewall — private networking is the production alternative.

## S015 — RECAP

Quick recap — One: flexible server is Azure's managed MySQL eight. Two: B one m s burstable: one v C P U, two gigabytes. Three: the storage block sizes the data disk. Four: flexible firewall rules take names, not I Ds. Five: the FQDN output feeds your client tools.

## S016 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S017 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
