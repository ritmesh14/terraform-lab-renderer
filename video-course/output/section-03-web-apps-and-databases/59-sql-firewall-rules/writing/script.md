# Lab 59 — SQL Firewall Rules

## S001 — TITLE

Welcome back. Here's a fact that surprises everyone the first time: by default, nothing on Earth can reach your Azure SQL server. Not your laptop, not other Azure services. The firewall starts closed. This is Lab fifty nine: opening it — carefully, one rule at a time.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: a fresh SQL server denies every connection by default. Two: a firewall rule for your client IP lets your tools connect. Three: 0.0.0.0 is the special rule meaning other Azure services. Four: start_ip and end_ip form the allowed range — one IP is both.

## S003 — CONCEPTWhere this lab fits

Lab fifty eight gave you a server you couldn't connect to — this lab fixes that, and it's the shape you'll repeat for every SQL server you ever manage: client rule plus Azure-services rule, nothing more.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 59-sql-firewall-rules under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/59-sql-firewall-rules-resource-flow.svg]
Here's how the pieces connect. The logical server sits in its resource group — closed by default, rejecting everything. Two child rules hang off it. AllowClient opens exactly your I P address — the one you're connecting from. And AllowAzureServices uses the special zero-zero-zero-zero address — meaning Azure-internal services, like a web app, may reach the server. Two rules, one server, and a firewall you opened on purpose. Now the code.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins — azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 6-13]
Two variables. The sensitive admin password, same rule as last lab. And client I P — no default, because your address is yours. Find it with a what's-my-I P service and pass it with dash var.

## S008 — CODE
[main.tf lines 15-22]
The stateful suffix — server names are global D N S names.

## S009 — CODE
[main.tf lines 24-28]
The resource group for this self-contained lab.

## S010 — CODE
[main.tf lines 30-39]
The logical server — same shape as lab fifty eight: version twelve, the sqladmin login, the password variable, T L S one point two. Fresh copy so this lab runs on its own.

## S011 — CODE
[main.tf lines 41-47]
AllowClient: a firewall rule on the server. Start I P and end I P are both your address — a range of exactly one. That's the smallest honest opening you can make.

## S012 — CODE
[main.tf lines 49-56]
And the AllowAzureServices rule: start and end of zero zero zero zero. That's not the internet — it's the documented special address meaning Azure-internal services. Your app in App Service reaches the server through this door.

## S013 — CODE
[main.tf lines 58-59]
The server FQDN output — paste it into your client tool, and this time the connection actually lands.

## S014 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S015 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: 0.0.0.0 is not the internet. It's the special allow-Azure-services range — but treat it as a decision, not a habit: it means any Azure resource can attempt a connection. Two: Your client IP moves. Home network, hotel, V P N — the rule stops matching and connections time out. Update the variable, re-apply. Three: Default deny is a feature. A server that rejects everything first is the right starting point — you open exactly what you can name. Four: One IP, two fields. Start and end form a range; setting both to your address makes a range of one — the tightest possible rule.

## S016 — RECAP

Quick recap — One: a fresh SQL server denies every connection. Two: AllowClient opens exactly your I P address. Three: 0.0.0.0 is the allow-Azure-services rule. Four: start and end I P form the allowed range. Five: the FQDN output is what your tools connect to.

## S017 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S018 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
