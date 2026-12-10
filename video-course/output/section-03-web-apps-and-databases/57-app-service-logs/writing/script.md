# Lab 57 — App Service Logs

## S001 — TITLE

Welcome back. Your app is live — but where do its requests go when something breaks at two in the morning? The answer is logs, and App Service can stream them straight into blob storage. This is Lab fifty seven: the same web app you know, plus a logs block that sends http logs to Azure Storage and app logs to the file system.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: http logs stream to blob storage; app logs go to the file system. Two: the logs block lives inside the web app, not beside it. Three: http_logs takes blob OR filesystem — never both. Four: retention in days controls how long blobs survive.

## S003 — CONCEPTWhere this lab fits

The app-service story continues. Lab fifty one built the app, fifty five gave it a staging slot — this lab makes the app observable. A production app without logs is a black box, and this is the block that opens it.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 57-app-service-logs under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/57-app-service-logs-resource-flow.svg]
Here's how the pieces connect. One resource group holds a storage account and a service plan — the sink and the engine. The web app runs on the plan, as always. And the new edge in this lab: the app's logs block points at the storage account through a connection string stored as a SAS U R L — every http request lands in a blob. Two destinations, one app. Now the code.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins, same as the section: azurerm and random, pinned, and the empty features block.

## S007 — CODE
[main.tf lines 5-7]
One locals line lowercases the storage account name — Azure allows only lowercase letters and digits in account names.

## S008 — CODE
[main.tf lines 9-16]
The stateful random suffix — saved in state, stable across applies.

## S009 — CODE
[main.tf lines 18-22]
The resource group that holds the whole observability stack.

## S010 — CODE
[main.tf lines 24-31]
A plain Standard L R S storage account — this is where the http logs will land, so nothing else touches it.

## S011 — CODE
[main.tf lines 33-40]
The usual B one Linux service plan for the app to run on.

## S012 — CODE
[main.tf lines 42-68]
The web app — same shape as lab fifty one, with the suffix in the name and the plan attached. Now the logs block. Inside it, http_logs chooses azure blob storage, points at the log account's primary blob connection string through the SAS U R L field, and keeps seven days of retention. And application_logs — for a Linux app, a file system level of information. Notice http_logs took blob and app logs took the file system: http logs can take one destination or the other, never both.

## S013 — CODE
[main.tf lines 70-71]
One output: the app's live hostname. Hit it a few times after apply, and http requests start appearing in the storage account.

## S014 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S015 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: The field is sas_url, the value is a connection string. The azurerm provider accepts the account's primary blob connection string in that field — the naming is historical. Don't hand-craft a SAS token. Two: http_logs: one destination only. Blob or file system — configuring both fails at apply, so pick the durable one. Three: Logs cost storage. Retention days keeps it bounded — seven days of request logs is small, but a busy app at thirty days adds up. Four: File-system app logs are ephemeral. They live on the app's instances — restart the app and they're gone. Blob is the durable choice.

## S016 — RECAP

Quick recap — One: http logs stream to blob storage via the logs block. Two: application logs go to the file system at information level. Three: http_logs takes blob OR file system, never both. Four: the SAS U R L field takes the blob connection string. Five: seven days retention keeps the log cost bounded.

## S017 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S018 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
