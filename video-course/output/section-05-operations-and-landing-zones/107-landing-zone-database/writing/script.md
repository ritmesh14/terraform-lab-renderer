# A SQL Database That Reports In

## S001 — TITLE

Lab one hundred seven gives the data tier its stateful core: a SQL logical server, one S0 database, the firewall marker that means Azure-internal only — and a diagnostic setting that wires SQL telemetry into the zone's central logging.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Server versus database. Two: 0.0.0.0 means Azure-internal. Three: Sensitive passwords stay out of logs. Four: Diagnostic settings are the wire.

## S003 — CONCEPTWhere this lab fits

The zone now has hardened blob storage. This layer adds the database — and it's the first resource in the arc that actively reports into the central logging built earlier: the diagnostic setting streams security audit events and metrics to a workspace id handed in as a variable. The database also has an admin password, and right now it travels as a plain variable. Where should secrets live? That's the next layer: Key Vault.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 107-landing-zone-database under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/107-landing-zone-database-resource-flow.svg]
Two inputs: the sensitive admin password, and the central workspace id handed in from the logging layer. The SQL logical server — the management endpoint that hosts databases. Version twelve, minimum TLS one point two. The AllowAzure rule — zero zero zero zero, Azure-internal only — and sqldb-lz, the S0 database on the server. And the diagnostic setting targets the database, streaming security audit events and metrics into central logging — the zone now sees its own database.

## S006 — CODE
[main.tf lines 6-13]
The SQL admin password — sensitive, supplied via tfvars or dash-var, so it never prints in plan output. And the resource id of the central logging workspace — the destination this lab streams SQL telemetry to.

## S007 — CODE
[main.tf lines 15-41]
The stateful suffix again — globally unique server names, stable across plans. A data resource group for the database tier. The SQL logical server — the management endpoint that HOSTS databases, not a database itself. Version twelve, admin login sqladmin, password from the sensitive variable, minimum TLS one point two.

## S008 — CODE
[main.tf lines 43-57]
The firewall rule: start and end zero zero zero zero is Azure's special marker — connections from inside Azure, like your app server or Power BI, never the public internet. The database itself: sqldb-lz on the server, S0 — the smallest paid SKU, enough for a demo.

## S009 — CODE
[main.tf lines 59-80]
The diagnostic setting is the wire into central logging: target is the database's resource id, destination is the workspace id passed in as a variable. Which log categories: SQLSecurityAuditEvents — the audit trail of access and queries. Plus the database's platform metrics — and the server's DNS name comes back out for SSMS or az sql.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 6 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Reading 0.0.0.0 as the internet it's Azure's marker for connections from inside Azure — your app server, Power BI, other Azure services. It is NOT an open door to the world, and removing it cuts off Azure services. Two: Sensitive is not encrypted sensitive keeps the password out of plan output and terraform show — but it sits in state in plain text, exactly like every version before it. Three: Pointing the diagnostic setting at the server target_resource_id is the DATABASE's id here — the setting watches the resource you point it at, and these categories belong to the database. Four: S0 costs from day one it's the smallest PAID SKU — a demo database on S0 bills hourly. Free-tier alternatives exist for throwaway work.

## S012 — RECAP

Quick recap — One: The logical server hosts; the database holds the data. Two: 0.0.0.0 is Azure's Azure-internal marker. Three: The admin password is sensitive — and still plain in state. Four: diag-sql streams audit events and metrics to the central workspace. Five: S0 is the smallest paid database SKU.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
