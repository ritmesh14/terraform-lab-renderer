# The Landing Zone Foundation

## S001 — TITLE

Lab one hundred three draws a line: from here, resources stop landing in whatever group is handy. Three resource groups — network, data, security — one name, one tag set: the landing zone foundation.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A landing zone starts with groups by concern. Two: One variable drives every name. Three: Common tags ride on everything. Four: Locals are the single source of naming.

## S003 — CONCEPTWhere this lab fits

Every lab so far picked a resource group at the moment it needed one. Section five flips that: a landing zone is the standardized skeleton you build FIRST, then fill. This episode is layer one — pure foundation. Three groups, split by concern, so the network layer in the next episode has a reserved slot to land in — and so do the logging, data and security layers after it.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 103-landing-zone-rg under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/103-landing-zone-rg-resource-flow.svg]
One variable names the landing zone — app1 here — and that single value drives everything downstream. Locals turn it into the naming convention — rg dash app1 dash net, data, sec — plus the common tags every group will carry. Three resource groups appear, one per concern, all sharing the same tags. This skeleton is what every later layer in the arc builds on.

## S006 — CODE
[main.tf lines 4-14]
One variable labels the whole landing zone — app1 here, app2 or shared elsewhere — and everything downstream derives from it. The location variable is the other knob — one region for every group this lab creates.

## S007 — CODE
[main.tf lines 16-30]
Locals hold computed values used more than once. The naming convention lives here: rg dash landing-zone dash function — network, data, security. And the common tags — landing_zone and managedby terraform — ride on every group, powering cost reports and governance.

## S008 — CODE
[main.tf lines 32-54]
Three resource groups, one per concern — same shape, different local name. Network first. The data group, then the security group — identical blocks, driven entirely by the locals map. And the whole names map comes back as one output — the foundation every later layer references.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 3 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Renaming the landing zone for free landing_zone_name feeds every group's name — changing app1 to app2 does not rename anything, it DESTROYS and recreates all three resource groups. Two: Assuming tags apply themselves the tags ride only because each block says tags equals local.common_tags — add a group without that line and it ships untagged. Three: Expecting groups to control access a resource group organizes — it does not secure. Who may touch what is IAM, a separate operations concern, not the group boundary.

## S011 — RECAP

Quick recap — One: A landing zone starts with resource groups split by concern. Two: One landing_zone_name variable drives every group's name. Three: Locals hold the naming map and the common tags. Four: Changing the zone name replaces every group. Five: Groups organize; they don't secure — IAM does.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
