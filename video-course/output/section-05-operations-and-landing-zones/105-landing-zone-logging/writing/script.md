# Central Logging: The Zone's Memory

## S001 — TITLE

Lab one hundred five gives the landing zone a memory: a Log Analytics workspace to query, a storage account to archive — the two destinations every later layer reports to.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: The workspace is the query store. Two: The storage account is the archive. Three: random_string is stateful. Four: Logging lives in the security group.

## S003 — CONCEPTWhere this lab fits

Groups exist and packets can move — but nothing records what happens inside the zone yet. This layer adds central observability: one workspace everything will query, one archive for what ages out. Note where it lands: the security group. In a landing zone, logging is a security concern. The next layer adds the first real workload storage, and later the arc's database will stream its telemetry straight into the workspace built here.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 105-landing-zone-logging under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/105-landing-zone-logging-resource-flow.svg]
Logging lands in the security group — the zone's home for audit and telemetry. The Log Analytics workspace is the query-everything store: KQL runs here, retention is thirty days, and every diagnostic setting in the zone will point at this one id. The storage account beside it is the long-term archive — cheap retention for logs that age out of the workspace window, TLS one point two minimum.

## S006 — CODE
[main.tf lines 5-18]
A stateful random string — saved in state, so it only changes on destroy. Globally unique names that stay stable across every plan. The security resource group — the natural home for logging in a landing zone.

## S007 — CODE
[main.tf lines 20-29]
The Log Analytics workspace — the landing zone's query-everything store. Diagnostic settings from later layers point at it; KQL queries run here. PerGB2018 pricing, thirty-day retention — the workspace holds the hot window you actually query.

## S008 — CODE
[main.tf lines 31-46]
The archive storage account: cheap long-term retention for logs that exceed the workspace's thirty-day window. Standard tier, LRS replication, and minimum TLS version one point two — a landing zone doesn't ship with downgrade attacks enabled. Two outputs: the workspace resource id — the destination diagnostic settings need — and the storage account name for the archive path.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 4 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Expecting logs to appear by themselves a workspace collects NOTHING on its own — resources only land in it once a diagnostic setting wires them in, a later layer of this arc. Two: Globally unique names without a stateful suffix workspace and storage names are global in Azure — the stateful random_string keeps them collision-free AND stable; a timestamp-based suffix would replace them every plan. Three: Storage account name rules lowercase, three to twenty-four characters — that's why the name is lower()ed and suffix-trimmed before it ships.

## S011 — RECAP

Quick recap — One: The workspace is the zone's query store — KQL runs there. Two: Thirty-day retention covers the hot window. Three: The storage account archives what ages out. Four: random_string is stateful — stable unique names. Five: Logging lives in the security resource group.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
