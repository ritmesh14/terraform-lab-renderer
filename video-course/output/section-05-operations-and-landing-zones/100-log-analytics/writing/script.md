# The Log Analytics Workspace

## S001 — TITLE

Metrics tell you a number is wrong. Logs tell you WHY. Lab one hundred builds the landing spot where Azure's logs collect — a Log Analytics workspace that stays empty until something points at it.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A workspace is a landing spot. Two: Stateful randomness. Three: PerGB2018 means pay per gigabyte. Four: Two IDs that aren't the same.

## S003 — CONCEPTWhere this lab fits

Operating a system means more than watching metrics — lab ninety-nine alerted on a number; logs are the story behind the number. This lab builds where that story lands. The workspace is deliberately empty on day one: nothing feeds it until a diagnostic setting points a resource here, which is lab one-eleven's job. First, the bucket; then, the pipes. And one naming decision up front: workspace names are global, like storage accounts, so the random-suffix pattern you know from earlier sections returns here.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 100-log-analytics under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/100-log-analytics-resource-flow.svg]
Every resource in the subscription COULD send its logs here — but none do until you wire them. The workspace: a globally unique name from a random suffix, pay-per-gigabyte ingestion, thirty days of retention. Once data arrives, KQL queries run against it in the portal's Logs blade — the tables sit empty until lab one-eleven connects a source.

## S006 — CODE
[main.tf lines 4-17]
A stateful random string: six characters, lowercase, no specials. Unlike an md5-of-timestamp hack, random_string is SAVED in state — plans stay stable and nothing gets replaced on a whim. The resource group — rg-loganalytics, eastus.

## S007 — CODE
[main.tf lines 19-30]
The workspace itself, with the random suffix interpolated into the name — workspace names are globally unique, so the suffix prevents collisions between runs and people. The settings that cost money: sku PerGB2018 — you pay per gigabyte ingested, and the twenty-eighteen in the name is the pricing generation, literally — and retention thirty days. Older data is deleted, and longer retention costs extra.

## S008 — CODE
[main.tf lines 32-35]
Output one: workspace_id — the FULL Azure resource path. That's the one a diagnostic setting points at — lab one-eleven's blocks take exactly this ID in their workspace_id field. Output two: customer_id — the workspace's GUID, what agents and the KQL API use. Two different identifiers with confusingly similar names.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 3 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Expecting logs to appear an empty workspace collects nothing — a diagnostic setting must point each resource here, and that's lab one-eleven's job. Two: Reaching for the timestamp hack md5 of timestamp changes on EVERY plan and forces the workspace to be replaced — random_string is stateful, so it changes only on destroy. Three: Mixing up the two IDs workspace_id is the resource path; customer_id is the GUID. Diagnostic settings want the first; agents want the second.

## S011 — RECAP

Quick recap — One: A workspace is the landing spot for logs and metrics. Two: random_string is stateful — stable across every plan. Three: The suffix makes the globally unique name collision-free. Four: PerGB2018 bills per gigabyte ingested; retention is thirty days. Five: workspace_id is the resource path; customer_id is the GUID.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
