# Lab 71 — Entra ID Admin for SQL

## S001 — TITLE

Welcome back. Shared passwords are the weakest thing in your database story — everyone types the same secret, forever. Microsoft's answer is Entra ID: sign in with an identity, not a string. This is Lab seventy one — an Entra admin on your SQL server, and a managed identity so the server itself can authenticate without secrets.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: an Entra ID admin signs in with an identity, no shared password. Two: azurerm_client_config returns the identity running Terraform. Three: a SystemAssigned managed identity authenticates without secrets. Four: the object_id and tenant_id come from the data source.

## S003 — CONCEPTWhere this lab fits

The security thread of the section: first you handled the password carefully; now you can start removing it. This lab is the door to the identity chapters of section five.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 71-sql-entra-admin under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/71-sql-entra-admin-resource-flow.svg]
Here's how the pieces connect. A data source reads the identity running Terraform — you, after az login. Its object I D and tenant I D come from Azure, not from a file. The SQL server takes those as its Entra admin — sign in with your identity, no shared password. And the database, on the server, as always. Now the code.

## S006 — CODE
[main.tf lines 6-26]
Tooling pins — inline this time: azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 28-30]
The data source: azurerm client config. It reads the identity running Terraform — you, after az login — and returns its object I D and tenant I D. Your identity becomes configuration.

## S008 — CODE
[main.tf lines 32-39]
The stateful suffix — server names are global D N S names.

## S009 — CODE
[main.tf lines 41-45]
The resource group.

## S010 — CODE
[main.tf lines 47-68]
The logical server, version twelve. The azuread administrator block: login username Entra admin, and the object I D and tenant I D straight from the data source. This is the identity that signs in — no shared secret to rotate, no password to leak. And identity type SystemAssigned — the server itself gets a managed identity, so it can authenticate to other Azure resources later without storing a single secret.

## S011 — CODE
[main.tf lines 70-75]
The database on the server, Basic tier — the same shape you know.

## S012 — CODE
[main.tf lines 77-79]
One output — the server address to connect to with Entra auth.

## S013 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 4 to add.

## S014 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: The shared password still exists. The SQL login is still there — this lab adds the identity path; removing the shared secret is a later, deliberate step. Two: client config is about you. The data source reads whoever runs terraform — in a pipeline that's a service principal, and the admin follows. Three: Managed identity comes free. One line — and the server can later authenticate anywhere Entra is accepted. Four: Sign in with the right tool. Azure Data Studio and SSMS support Entra auth — pick it in the connection dialog.

## S015 — RECAP

Quick recap — One: azurerm_client_config reads your identity. Two: azuread administrator sets the Entra admin. Three: object_id and tenant_id from the data source. Four: SystemAssigned managed identity — no secrets. Five: identity is the door out of shared passwords.

## S016 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S017 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
