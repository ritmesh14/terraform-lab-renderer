# Lab 62 — Two Databases, One Server

## S001 — TITLE

Welcome back. Last time, one server, one database. But a real SQL server is a shared engine — like a service plan for data. This is Lab sixty two: two databases on one logical server, and a connection string output that carries a secret inside it.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: one logical server can host many databases. Two: billing and SKU are per database, not per server. Three: string interpolation builds a full ADO connection string. Four: a sensitive output masks the secret in every log.

## S003 — CONCEPTWhere this lab fits

The SQL chapters continue. Lab fifty eight gave you the server-plus-database shape; this lab multiplies the database and hands your app a ready-to-paste connection string — the exact pattern every real application uses to reach its data.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 62-another-sql-deploy under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/62-another-sql-deploy-resource-flow.svg]
Here's how the pieces connect. One logical server in one resource group. And here's the point: the server fans out to two databases, each a separate resource with its own name — and its own bill. Same admin, same server, two purposes: app data and reports. Now the code.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins — azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 5-10]
The sensitive admin password — no default, hidden from output, same rule as the last two labs.

## S008 — CODE
[main.tf lines 11-18]
The stateful random suffix — server names are global D N S names.

## S009 — CODE
[main.tf lines 20-24]
The resource group.

## S010 — CODE
[main.tf lines 26-35]
The logical server — the instance that will host both databases. Same shape as lab fifty eight: version twelve, admin login, password from the variable.

## S011 — CODE
[main.tf lines 37-49]
Database one: sqldb-app, on the server, Basic tier. Database two: sqldb-reports — same server, same admin, its own name and its own S K U. Billing is per database, so the reports database could be a different tier without touching the app's.

## S012 — CODE
[main.tf lines 51-57]
Two outputs. The server FQDN, as before. And the interesting one: a full A D O connection string, built with string interpolation — the server's domain, the database name, the login, and the password variable inside the braces. Sensitive equals true, so logs and terminals mask it. Your app receives exactly this shape in real projects.

## S013 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S014 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: The connection string contains the password. Treat the output like the secret it is — and remember it sits in state, masked everywhere else. Two: Sensitive masks, it doesn't encrypt. Same honest rule as the variable: state stores the real value. Three: Each database bills separately. Two Basic databases cost twice one — scale them independently when usage differs. Four: One admin across databases is a lab choice. Production apps get their own contained-database users — least privilege, per app.

## S015 — RECAP

Quick recap — One: one logical server hosts many databases. Two: each database is its own resource and its own bill. Three: interpolation builds the A D O connection string. Four: sensitive output masks it in logs. Five: state still holds the real value — guard it.

## S016 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S017 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
