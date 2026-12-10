# Lab 61 — Preparing Data (T-SQL)

## S001 — TITLE

Welcome back. Terraform just built you a database — now here's the boundary it politely refuses to cross: tables, rows, seed data. That's not infrastructure; that's data. This is Lab sixty one: you write a schema file by hand, in T-SQL, and learn exactly where infrastructure as code ends.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Terraform provisions infrastructure, not table data. Two: a schema.sql file in source control is a migration you can review. Three: IDENTITY(1,1) makes Id auto-increment — apps never supply it. Four: SYSUTCDATETIME() defaults CreatedAt to UTC now.

## S003 — CONCEPTWhere this lab fits

This is the prepare half of a two-part story: lab sixty three will run this exact file against a database with sqlcmd. Together they show the professional split — Terraform for the server, migrations for the schema.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 61-another-sql-prepare under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/61-another-sql-prepare-resource-flow.svg]
Here's how the pieces connect — and how few there are. One file: schema dot sql, written by hand, kept in source control. It reaches the database only in lab sixty three, executed by sqlcmd — not by any Terraform resource. No terraform runs in this lab at all. Let's read the file.

## S006 — CODE
[schema.sql lines 1-9]
The schema file starts with a note about where it runs, then the create table statement: dbo dot Products, with an Id column — identity one comma one, primary key, so every insert gets the next number automatically. The rest of the table: Name and Price, both required — not null — and CreatedAt, a datetime two that defaults to the current U T C timestamp, so app code never supplies it.

## S007 — CODE
[schema.sql lines 10-14]
And the seed data: one insert statement, three rows — Widget, Gadget, Gizmo. Note the column list: Id and CreatedAt are deliberately absent, because identity and default fill them.

## S008 — CONCEPTWhy this isn't in Terraform

You could force it — a null resource with a local-exec provisioner running sqlcmd. People do. But you'd be using a deployment tool to do a migration's job: Terraform has no idea of table state, no transaction, no way to roll back a bad insert. Schema files run once, deliberately, against a known database — that's a migration, and migrations deserve first-class review in source control, exactly like this one.

## S009 — CONCEPTOne honest caveat

This script is not idempotent. Run it twice and the three rows insert again; run the create table twice and it errors. Real migration frameworks add if-not-exists guards and version tracking — for this course, the rule is simpler: run it once, against a fresh database, and read it before you run it.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Terraform has no table state. It tracks the database exists — not its contents. Schema drift is invisible to plan. Two: IDENTITY means no manual keys. Inserting an explicit Id fights the identity counter — let the table number its rows. Three: The script isn't idempotent. Re-running duplicates the rows and errors on create table — run once, on a fresh database. Four: Keep it in source control. The same file can run from your machine today and a release pipeline later — that's the point of keeping it in the repo.

## S011 — RECAP

Quick recap — One: Terraform provisions infrastructure, not data. Two: schema dot sql is a reviewable migration file. Three: identity one comma one auto-numbers the key. Four: SYSUTCDATETIME defaults CreatedAt to U T C. Five: lab sixty three runs this file with sqlcmd.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
