# Diagnostic Settings: Wiring the Logs

## S001 — TITLE

A Log Analytics workspace with nothing flowing into it is an empty box. Lab one hundred eleven wires the pipe: one diagnostic setting turns a storage account's reads, writes, and metrics into a stream Azure can query.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A diagnostic setting is the pipe. Two: Destinations are optional fields. Three: Categories are chosen explicitly. Four: Metrics ride the same pipe.

## S003 — CONCEPTWhere this lab fits

Earlier in this section you saw the idea of central logging — a Log Analytics workspace where an organization's activity lands. A workspace alone collects nothing. The diagnostic setting is the wiring the whole story was missing: it names a resource, names a destination, and Azure streams the logs between them. Lab one hundred eleven builds that pipe for a storage account.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 111-diagnostic-settings under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/111-diagnostic-settings-resource-flow.svg]
The watched resource: a storage account whose access activity we want to capture. The diagnostic setting — ONE resource between them, pointing at the account with target_resource_id. The enabled categories stream into the Log Analytics workspace — the destination that makes the logs queryable. A second storage account COULD be an archive destination via storage_account_id — in this lab it stands by, unwired.

## S006 — CODE
[main.tf lines 23-45]
A stateful random suffix — saved in state, so every plan is stable and nothing gets silently replaced. The resource group holding every logging piece. The destination: a Log Analytics workspace — Pay-As-You-Go pricing, thirty days of retention.

## S007 — CODE
[main.tf lines 47-63]
A second storage account standing in for the archive destination — lower() because storage names are lowercase and globally unique. And a private container inside it — created now, but nothing streams here until the setting names this account.

## S008 — CODE
[main.tf lines 65-83]
The account we're actually watching — same lower-plus-suffix naming, same Standard LRS shape. Blob logging is configured on the account itself: versioning on, and a seven-day soft-delete window. Classic blob logging was deprecated — the diagnostic setting below is the replacement.

## S009 — CODE
[main.tf lines 85-106]
THE wiring: one resource with two coordinates — target_resource_id says WHAT to watch, log_analytics_workspace_id says WHERE it goes. Which logs: one enabled_log block per category — StorageRead and StorageWrite cover the blob service's access activity. And the Transaction metric category rides the same pipe — platform metrics like requests, latency, and egress.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 7 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Expecting the archive account to fill up a storage account next door receives nothing — only a storage_account_id field on the diagnostic setting makes it a destination. Here the container stands by, unwired. Two: Guessing category names categories come from the resource's own diagnostic menu — StorageRead and StorageWrite are the blob service's access logs. An invented category streams nothing. Three: Assuming logs flow backwards a diagnostic setting captures activity from the moment it exists — nothing earlier is retrieved. Wire the pipe BEFORE the incident you care about.

## S012 — RECAP

Quick recap — One: A diagnostic setting is one resource: target plus destination. Two: target_resource_id names the watched storage account. Three: log_analytics_workspace_id names where the stream lands. Four: enabled_log blocks pick the categories — StorageRead, StorageWrite. Five: metric blocks ride platform metrics along the same pipe.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
