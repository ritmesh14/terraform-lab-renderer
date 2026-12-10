# Lab 63 — Loading Data with sqlcmd

## S001 — TITLE

Welcome back. You authored a schema file in lab sixty one. Your database is waiting from lab fifty eight. This lab is the handshake between them — and it happens outside Terraform, on purpose. This is Lab sixty three: loading data with sqlcmd.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Terraform never runs T-SQL — sqlcmd is the recommended path. Two: terraform output hands sqlcmd the server address. Three: the firewall must allow your machine BEFORE sqlcmd connects. Four: the same sqlcmd call becomes a pipeline step in C I C D.

## S003 — CONCEPTWhere this lab fits

This is the second half of the prepare-and-load story: lab sixty one wrote the T-SQL, this lab runs it. Together they close the loop — server by Terraform, schema by migration, each tool doing its own job.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 63-sql-add-data under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/63-sql-add-data-resource-flow.svg]
Here's how the pieces connect. The schema file from lab sixty one, written by hand, kept in source control. sqlcmd — the command-line client from Microsoft — reads that file and executes it against the database. And the target is the database Terraform built in lab fifty eight. Three labs, three jobs, one clean boundary.

## S006 — CONCEPTWhy not a Terraform resource?

Because Terraform tracks infrastructure — it has no idea whether dbo dot Products exists inside your database. You could hack it with a null resource and a local-exec provisioner, but that's a migration pretending to be infrastructure: no transaction, no rollback, and a noisy plan every time a row changes. The professional split is what these three labs show — Terraform for the server, a migration step for the schema, and each one reviewable in its own language.

## S007 — CONCEPTThe two inputs you need

First, the server address: run terraform output server_fqdn in the lab fifty eight folder — that's the value with the dash P flag needs. Second, the schema file path: schema dot sql from lab sixty one. And a warning you already know: your machine must be allowed by the client firewall rule from lab fifty nine, or sqlcmd never reaches the server.

## S008 — TERMINAL

Here's the illustrative terraform output + sqlcmd output — the shape you'll see when you run it yourself. The line to notice is 3 rows affected.

## S009 — CONCEPTWhat you'll see

After the command, open the database in the portal — Query editor — and run select star from dbo dot Products. Three rows: Widget, Gadget, Gizmo. And notice CreatedAt is already filled — the SYSUTCDATETIME default did its job without the insert supplying it. In a real project, this exact sqlcmd call lives in a release pipeline, so staging and production always receive the same schema the same way.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Firewall first. sqlcmd from your machine needs the lab fifty nine client rule — without it, the connection times out before any authentication happens. Two: Dash d targets the database. The server hosts several — dash d sqldb-app aims the script at the right one. Three: Don't hardcode the password in the command. Use an environment variable or a prompt — the command line keeps history. Four: Run it once. The script isn't idempotent — lab sixty one explained why. Against a fresh database, once.

## S011 — RECAP

Quick recap — One: Terraform never runs T-SQL — sqlcmd does. Two: terraform output supplies the server address. Three: the firewall must allow your machine first. Four: dash d targets one database on the server. Five: the same call belongs in the release pipeline.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
