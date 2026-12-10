# Lab 58 — Azure SQL Database

## S001 — TITLE

Welcome back. Web apps are only half of Section three — the other half is data. And when you think database in Azure, you start here: Azure SQL. This is Lab fifty eight: a logical SQL server, one database on it, and a password that Terraform refuses to let you forget — because it won't even plan without it.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: the logical server and the database are two separate resources. Two: a sensitive variable with no default forces you to supply the password safely. Three: the Basic DTU tier: five DTUs, two gigabytes, cheapest SQL. Four: the server FQDN output is what client tools connect to.

## S003 — CONCEPTWhere this lab fits

Lab fifty two connected apps to each other. This lab opens the database chapters of Section three — the next several labs all build on this exact server-plus-database shape, from firewall rules to scaling to connecting a web app.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 58-sql-database under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/58-sql-database-resource-flow.svg]
Here's how the pieces connect. Three inputs feed the logical server: the sensitive admin password, the random suffix for its globally unique name, and the resource group's region. And the database hangs off the server through server I D — a child resource, like the storage container of an account. Server first, database second — the dependency writes itself. Now the code.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins — azurerm and random, pinned versions, empty features block.

## S007 — CODE
[main.tf lines 5-11]
The admin password variable: no default, and sensitive equals true. No default means Terraform refuses to plan until you supply it — with dash var, t f vars, or an environment variable. Sensitive means it's hidden from plan and apply output. One honest warning: state still stores it, so protect the state file like the secret it is.

## S008 — CODE
[main.tf lines 12-19]
The stateful random suffix — server names are globally unique because they're D N S names.

## S009 — CODE
[main.tf lines 21-25]
The resource group — Azure's folder.

## S010 — CODE
[main.tf lines 27-36]
The logical SQL server. Version twelve, an administrator login, the password from the variable, and a minimum T L S version of one point two — the server refuses older connections. The name carries the suffix because the full domain, sqlserver-dot-something-dot-database-dot-windows-dot-net, must be unique across all of Azure.

## S011 — CODE
[main.tf lines 38-44]
The database itself, on the server through server I D. S K U name Basic means the cheapest D T U tier — five D T Us and two gigabytes. For a lab, that's plenty; for production, you'd scale it, which is a later lab.

## S012 — CODE
[main.tf lines 46-49]
Two outputs: the server's fully qualified domain name — what you paste into S S M S or Azure Data Studio — and the database's name.

## S013 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 4 to add.

## S014 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Sensitive is not encrypted. It's hidden from output — but the password sits in the state file in plain text. Guard the state file, and later labs show the ephemeral road. Two: Server names are DNS. The suffix exists because sqlserver-dot-database-dot-windows-dot-net is one global namespace. Three: Basic is 5 DTUs. It's the cheapest tier, and it behaves like it — fine for labs, slow under load. Four: Supply the password every run. No default means no accidental default password in a file — the error at plan time is the feature working.

## S015 — RECAP

Quick recap — One: the logical server and database are two resources. Two: server_id binds the database to the server. Three: sensitive + no default keeps the password out of files. Four: Basic tier: five DTUs, two gigabytes. Five: the FQDN output is the client connection endpoint.

## S016 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S017 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
