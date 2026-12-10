# Lab 64 — Connecting an App to SQL

## S001 — TITLE

Welcome back. Everything in this section has been leading here: a web app, a SQL database, and the connection string that makes them one system. This is Lab sixty four — the capstone: app settings carrying a secret, a firewall opening for Azure itself, and the moment your infrastructure becomes an application platform.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: app_settings are environment variables for your running app. Two: the connection string is interpolated and injected as a secret. Three: the 0.0.0.0 rule is what lets App Service reach SQL. Four: Encrypt=true belongs in every ADO connection string.

## S003 — CONCEPTWhere this lab fits

Lab fifty one built apps, fifty eight built SQL, fifty nine opened the firewall — this lab wires them together. If you deploy one lab from Section three to production, it's this shape: app, plan, SQL server, database, connection string.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 64-web-app-to-sql under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/64-web-app-to-sql-resource-flow.svg]
Here's how the pieces connect — the whole section in one picture. The resource group holds a SQL server and a service plan — data and compute side by side. The firewall rule opens the server's Azure door — zero zero zero zero — and the database sits on the server. The web app runs on the plan, and its app settings carry the connection string built from the server's address, the database's name, and the password. That's the edge that makes them one system. Now the code — all seven resources.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins — azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 5-11]
The sensitive admin password — no default, hidden from output.

## S008 — CODE
[main.tf lines 12-19]
The stateful suffix — both the server and the app need globally unique names, and one string serves both.

## S009 — CODE
[main.tf lines 21-25]
The resource group holding the whole system.

## S010 — CODE
[main.tf lines 27-36]
The logical SQL server — version twelve, admin, password variable. By now you can read this block in your sleep — that's the point of a consistent pattern.

## S011 — CODE
[main.tf lines 38-44]
The Azure door: a firewall rule with start and end of zero zero zero zero on the server — allowing Azure-internal services. This is what lets the App Service app reach SQL. Without it, the connection string points at a server that refuses your app.

## S012 — CODE
[main.tf lines 46-52]
The database on the server — its name gets interpolated into the connection string in a moment.

## S013 — CODE
[main.tf lines 54-61]
The B one Linux service plan — the app's compute.

## S014 — CODE
[main.tf lines 63-78]
The web app — name, region, group, plan. Site config pins the node runtime, like every app this section. And the line this lab exists for. App settings are environment variables delivered to your running code — and here, DATABASE URL is built entirely by interpolation: the server's domain, the database's name, the login, and the sensitive password. Encrypt equals true, because unencrypted database traffic is a finding, not a choice. Your app reads this string and connects — no secrets in code, no secrets in a config file.

## S015 — CODE
[main.tf lines 80-82]
Two outputs: the app's hostname and the SQL address — the two ends of the system you just wired.

## S016 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 7 to add.

## S017 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: The secret lives in app settings — and in state. The connection string is real in both. Masked in logs, plain in state — the same honest rule, third time this section. Two: Without the 0.0.0.0 rule the app is locked out. The conn string is perfect and useless — Azure-internal access is a firewall decision, remember it's a range you chose to open. Three: Encrypt equals true, always. Modern clients default toward it, but say it explicitly — unencrypted SQL traffic fails audits. Four: DATABASE_URL is your app's contract. The name is convention, not Azure's — your code reads whatever key you set here.

## S018 — RECAP

Quick recap — One: app settings are environment variables for the app. Two: the connection string is interpolated with the secret inside. Three: the zero zero zero zero rule opens the Azure door. Four: encrypt equals true in every A D O string. Five: app plus plan plus SQL plus firewall equals a platform.

## S019 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S020 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
