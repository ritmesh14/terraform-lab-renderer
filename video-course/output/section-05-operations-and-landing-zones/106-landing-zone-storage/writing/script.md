# Hardened Storage for App Data

## S001 — TITLE

Lab one hundred six adds the first workload layer: one general-purpose v2 storage account, two private containers, and a switch that makes a public blob impossible — even if a container asks for one.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: v2 accounts with private containers. Two: The account-level public switch. Three: TLS one point two minimum. Four: Storage names are global and lowercase.

## S003 — CONCEPTWhere this lab fits

The zone has its skeleton, a network, and a place to send logs. Now the first workload data lands — in the data group, naturally. This is a landing-zone storage layer, not just a bucket: the account refuses public blobs at the account level, enforces modern TLS, and names itself deterministically. The next layer adds the stateful core of the data tier: a SQL server and database.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 106-landing-zone-storage under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/106-landing-zone-storage-resource-flow.svg]
App data lands in the data group — the slot the foundation reserved for exactly this. One general-purpose v2 account, hardened: minimum TLS one point two, and the account-level switch that makes a public blob impossible. Two private containers — uploads for incoming data, archive for cold — both locked, both ready for the application.

## S006 — CODE
[main.tf lines 5-17]
The same stateful random string as the rest of the arc — stable names, no surprise replacements. The data resource group — the landing-zone home for application data.

## S007 — CODE
[main.tf lines 19-31]
One general-purpose v2 storage account for the app's blobs — named lowercase with the stable suffix, because storage names are global, lowercase, three to twenty-four characters. The landing-zone hardening: minimum TLS one point two, and — the real lock — no blob inside this account may ever be made public, regardless of what a container's own setting says.

## S008 — CODE
[main.tf lines 33-47]
Two containers — blob folders. Uploads is for incoming data. Archive holds the cold data. Both private — and with the account-level switch off, public is not even possible. The account name comes back out — it's what CLI commands and connection strings need.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Trusting container_access_type alone private containers are necessary but NOT sufficient — a nested blob can still flip public unless allow_nested_items_to_be_public is false. That account-level switch is the real lock. Two: Renaming the account by hand the random suffix lives in state — leave it alone and the name survives every plan; force a new suffix and every reference to the account follows it. Three: Old clients versus TLS 1.2 minimum TLS one point two refuses legacy clients outright — that's the point of a landing-zone default, but expect old tooling to fail loudly.

## S011 — RECAP

Quick recap — One: A v2 account with two private containers: uploads, archive. Two: allow_nested_items_to_be_public = false is the real lock. Three: Minimum TLS one point two is enforced at the account level. Four: Storage names: lowercase, global, suffix-stabilized. Five: App data lives in the data group of the zone.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
