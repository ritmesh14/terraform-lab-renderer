# Lab 67 — Deploying a Web App with MySQL

## S001 — TITLE

Welcome back. Last time you managed a MySQL server. Now the reason it exists: an app that needs it. This is Lab sixty seven — a Linux web app, a MySQL database, and the connection string that ties them together. Everything you know from the SQL chapters, wearing a MySQL shirt.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: the same app + database pattern now on MySQL Flexible Server. Two: DATABASE_URL is built entirely by interpolation. Three: utf8mb4 is the emoji-safe charset — choose it at create. Four: B1ms is the smallest real Flexible Server SKU.

## S003 — CONCEPTWhere this lab fits

The capstone of the app chapters: your app, your data, your connection string. If lab sixty four was the SQL version of this pattern, this is the MySQL version — proof that the pattern is the skill, not the engine.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 67-web-app-deploy under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/67-web-app-deploy-resource-flow.svg]
Here's how the pieces connect. One resource group, two engines: a MySQL flexible server and a B one app service plan. The database lands on the server, with the utf8mb4 charset chosen at create time. And the app rides the plan, holding a DATABASE_URL that interpolates the server's FQDN and the database's name. One string, two references, one system. Now the code.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins — azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 5-10]
The sensitive MySQL admin password — no default, hidden from output, supplied by you.

## S008 — CODE
[main.tf lines 11-18]
The stateful suffix — server and app both need global names.

## S009 — CODE
[main.tf lines 20-24]
The resource group.

## S010 — CODE
[main.tf lines 26-39]
The flexible server — same shape as lab sixty five: name with suffix, group, region, mysqladmin login, password variable, burstable B one m s SKU, version eight.

## S011 — CODE
[main.tf lines 41-48]
The database — dbapp, on the server, with the utf8mb4 charset and a matching unicode collation. Emoji-safe from the first row.

## S012 — CODE
[main.tf lines 50-57]
The B one Linux service plan — the app's compute.

## S013 — CODE
[main.tf lines 59-73]
The Linux web app — name, region, group, plan. Site config pins the node runtime. And the payoff: DATABASE_URL — mysql slash slash — built entirely by interpolation: the login, the password, the server's FQDN, port three three zero six, and the database's name. Your app reads this at runtime and connects.

## S014 — CODE
[main.tf lines 75-77]
Two outputs — the app's URL and the MySQL address.

## S015 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 6 to add.

## S016 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: The URL contains the password. It's a secret in app settings and in state — the same honest rule, now in MySQL colors. Two: Choose the charset before the first table. utf8mb4 is a create-time decision — changing it later is a migration. Three: B one m s bursts, then throttles. Fine for a lab; felt immediately under real load. Four: Three three zero six is MySQL's port. Not the app's choice — it's the engine's. You rarely change it; you quote it.

## S017 — RECAP

Quick recap — One: the app + database pattern transfers to MySQL. Two: DATABASE_URL interpolates the FQDN and the database name. Three: utf8mb4 is emoji-safe and chosen at create. Four: B one m s is the smallest flexible SKU. Five: the pattern is the skill — engines change.

## S018 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S019 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
