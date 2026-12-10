# Lab 66 — Configuring MySQL

## S001 — TITLE

Welcome back. Your MySQL server is running from lab sixty five — but it's an empty engine: no database, no door for your machine. This is Lab sixty six: look up the existing server with a data block, then add the database and the client rule on top of it. Read, don't recreate — the lesson lab fifty two taught you, now on MySQL.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: a data block reads the existing MySQL server without managing it. Two: a database with utf8mb4 supports emoji and full Unicode. Three: the client firewall rule uses start and end of your IP. Four: this lab creates only two resources — everything else is read.

## S003 — CONCEPTWhere this lab fits

The MySQL chapters finish the same way the SQL chapters began: data sources looking up what exists, child resources adding what's missing. The pattern is the course's real curriculum — engines change, the pattern doesn't.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 66-mysql-configure under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/66-mysql-configure-resource-flow.svg]
Here's how the pieces connect. The existing server, read through a data block — lab sixty five's resource, unmanaged here. Two children fan out from it: a database with the utf8mb4 charset, and a firewall rule admitting exactly your I P. Look up, then add. Two resources created, nothing recreated. Now the code.

## S006 — CODE
[terraform.tf lines 1-19]
Tooling pins — and notice what's absent: no random provider. This lab creates no random string, because it reads an existing server instead of naming a new one. Just azurerm, pinned, plus the empty features block.

## S007 — CODE
[main.tf lines 5-15]
Four variables: the sensitive password again, then three pointers — the existing server's name, its resource group from lab sixty five, and your client I P. All three are yours to supply; none has a default, because they name things only you know.

## S008 — CODE
[main.tf lines 17-21]
The data block reads the existing flexible server by name and group — bringing its attributes, like the FQDN, into this configuration without managing a single attribute of it.

## S009 — CODE
[main.tf lines 23-30]
The new database: dbapp, on the existing server. And the line that matters: charset utf8mb4 with a matching unicode collation. That's the charset that stores emoji and the full Unicode range — the one you pick when you don't want a production migration at two a m. It's a create-time decision, not an edit.

## S010 — CODE
[main.tf lines 32-39]
And the client rule — same shape as every client rule in the course: start and end both set to your address, a range of one, with the flexible rule's names-not-I Ds arguments.

## S011 — CODE
[main.tf lines 41-43]
Two outputs: the database's name and the server's FQDN — the two halves of your connection string for Workbench or the mysql command line.

## S012 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 2 to add.

## S013 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: The server must already exist. The data block fails at plan if lab sixty five isn't applied — create order is real. Two: utf8mb4 is a create-time choice. Changing a database's charset later is a migration, not a plan line — pick it before the first table. Three: Your I P moves. Same rule as the SQL labs — the rule stops matching when your address changes. Four: Names, not I Ds — again. The flexible firewall family takes resource group plus server name; muscle memory from mssql will fail here.

## S014 — RECAP

Quick recap — One: the data block reads the lab sixty five server. Two: dbapp is created with utf8mb4 and a unicode collation. Three: the client rule admits exactly your I P. Four: the whole lab creates just two resources. Five: the pattern — read, then add — transfers across engines.

## S015 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S016 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
